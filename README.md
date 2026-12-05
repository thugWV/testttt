# testttt — Android TV emulator lab on GitHub Actions

One workflow spins up a fully instrumented **Android TV emulator** on a GitHub-hosted runner and exposes everything over public URLs:

| Feature | How |
| --- | --- |
| Android TV emulator (1080p, API 34 by default) | KVM-accelerated `ubuntu-latest` + `system-images;android-<api>;<tag>;x86` |
| TV screen in your **browser** (public URL) | Xvfb + x11vnc + noVNC, tunneled via a free Cloudflare quick tunnel (`*.trycloudflare.com`) |
| **ADB connect** from anywhere | emulator `adbd` (5555) tunneled via `bore.pub` TCP tunnel |
| **HTTP(S) capture** | mitmweb with its web UI on a public URL; mitmproxy CA installed as a *system* cert — on Android 14 the read-only conscrypt APEX store is overlaid with a merged tmpfs store via bind-mounts into every mount namespace (global + zygote + running apps, see [HTTPToolkit's method](https://httptoolkit.com/blog/android-14-install-system-ca-certificate/)); device-wide proxy `10.0.2.2:8080`; QUIC blocked |
| **Shell screen** (full bash on the runner VM) | `ttyd` web terminal on its own public URL (Cloudflare quick tunnel + `localhost.run` fallback), login `runner` + per-session password from the job summary; use it for `adb`, VM root (`sudo -i`), pulling files (`wget`) and serving files back (`python3 -m http.server` + `cloudflared`); auto-restarted by the health monitor |

## Run it

1. Open **Actions → "Android TV + public GUI + ADB + HTTP capture" → Run workflow**.
2. Inputs: `run_minutes` (default 120, max 300), `api_level` (default 34), `tv_tag` (`android-tv` AOSP/adb-rootable or `google-tv`).
3. After ~4-6 minutes open the job summary — it contains:

```
TV screen in your browser (noVNC) | https://<random>.trycloudflare.com/vnc.html?autoconnect=true
VNC password                      | <random>
Runner shell (ttyd)               | https://<random>.trycloudflare.com (login runner / <random>)
mitmweb capture UI                | https://<random>.trycloudflare.com (password: <random>)
ADB                               | adb connect bore.pub:<port>
Global HTTP(S) proxy              | bore.pub:<port>
```

You can also trigger it from the CLI:

```bash
curl -X POST \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/thugWV/testttt/actions/workflows/android-tv-mitm.yml/dispatches \
  -d '{"ref":"main","inputs":{"run_minutes":"120"}}'
```

## Using the session

- **Keyboard = TV remote**: arrow keys move the D-pad, `Enter` = select, `Esc` = Back, `Home` = Home.
- **Shell screen**: open the runner shell URL and log in with `runner` / the password from the summary. You get a full bash on the VM with a ready-made banner: `adb -s emulator-5554 shell` (device shell), `adb root`, `adb -s emulator-5554 install app.apk`, `sudo -i` (VM root), `wget <url>` to download files onto the VM, and `python3 -m http.server 8899` + `~/bin/cloudflared tunnel --url http://localhost:8899` to serve files from the VM back to your PC.
- **ADB**: `adb connect bore.pub:<port>`. If it says *unauthorized*, accept the debugging dialog on the TV screen (via the browser GUI) once.
- **Apps**: the AOSP `android-tv` image has no Play Store — sideload with `adb -s emulator-5554 install app.apk`. All app HTTP(S) traffic then shows up in the mitmweb UI (inspect, filter, export as HAR/flows).
- **Capture dump**: every flow is appended to `capture.flows`, uploaded as the `capture-flows` artifact when the job ends.
- **Your own physical device** can point its Wi-Fi proxy at `bore.pub:<port>` (the second bore tunnel) to get captured too — install the mitmproxy CA on it from the artifact/`~/.mitmproxy` first.

## Notes & limits

- **Boot speed**: every fixed wait is a condition poll (mitmweb CA, noVNC, viewer frames, first capture flow, qemu shutdown, adb-root, tunnel URLs — check-first, 2 s interval). The Android SDK, the pulled debug sepolicy and the tunnel binaries are cached (`actions/cache`): a repeat run with the same image skips the whole phase-1 stock boot (~3 min) and the cmdline-tools download, because the debug-policy ramdisk is re-patched directly from the cached policy. The stock ramdisk is always restored from a `.stock` backup first, so the cache can never feed a pre-patched image.
- Sessions die with the job (hard cap ~5 h, `timeout-minutes: 330`). Tunnels/URLs/passwords are random per run.
- The repo is **public**, so workflow logs and job summaries — including tunnel URLs and passwords — are visible to anyone. Use a private repo if the captured traffic is sensitive.
- One session at a time (`concurrency` cancels the previous run).
- Swapping the capture tool: mitmweb is used because it runs headless with a web UI. HTTP Toolkit / Reqble are desktop apps — if you prefer them, add an install step and launch them under `DISPLAY=:99` (you can then drive them by mouse through the noVNC GUI) and point the device proxy at their port instead of 8080.
- The `android-tv` tag is AOSP (`adb root` works — required for the system CA install; this is the tested path). `google-tv` ships Google apps; `adb root` may fail there, in which case the CA can only be installed as a user cert (manual, via GUI) and most apps will not trust it.

## Security

- Never commit tokens. Rotate any PAT you paste into chats or CLI history.
- The mitmproxy CA and passwords in this repo's runs are ephemeral (new VM each run), but treat all captured traffic as semi-public on a public repo.
