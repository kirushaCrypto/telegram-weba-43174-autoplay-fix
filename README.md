# Keep inline video paused when autoplay is off

**Complete source and test package:** [Autoplay-43174-WebA-source.zip](Autoplay-43174-WebA-source.zip). Download and extract before following the reproduction commands.

Proposed fix for [Telegram issue #43174](https://bugs.telegram.org/c/43174) · [Web A 13.0.9](https://github.com/Ajaxy/telegram-tt/tree/5ccf8da8192c3013ef64609d4624dc94b33a3c6a) · [Patch](43174.patch)

1. Open a chat containing an ordinary cached MP4 without a custom cover.
2. Under **Settings → Animations and Performance → Media Autoplay**, turn off **Autoplay Videos** while leaving **Autoplay GIFs** on.
3. Open the video, pause it in the viewer, close with × and watch the original message.
4. Open the video manually again. Then re-enable video autoplay.

**Observed on the pinned client.** The inline player advances after the viewer closes. A mounted inline player can also keep playing when the setting changes.

**Expected.** The inline video should stay paused with video autoplay off. Manual viewing and re-enabling autoplay should still work.

[Video.tsx](https://github.com/Ajaxy/telegram-tt/blob/5ccf8da8192c3013ef64609d4624dc94b33a3c6a/src/components/middle/message/Video.tsx#L124-L135) stored the initial playback permission. Opening the viewer could also grant permission to the inline player. The patch derives autoplay from the current setting and distinguishes opening the viewer from explicitly starting a standalone inline player.

Base commit `5ccf8da8192c3013ef64609d4624dc94b33a3c6a`  
Patch SHA-256 `8740a8360efe50689eef8f356b3cfc6742f66321464cc6b3e9a9bfb78a5c4579`

## Reproduce in an isolated browser

Start in the extracted package directory. Use a clean, disposable Web A checkout. Setup needs Git, Python 3.11 or later, Playwright for Python, Chromium with H.264 playback, FFmpeg with libx264 and the client’s [Node.js and npm versions](https://github.com/Ajaxy/telegram-tt/blob/5ccf8da8192c3013ef64609d4624dc94b33a3c6a/package.json). Upstream specifies Node 24.15+ in the 24.x series or Node 26, and npm 12. Set `CHROMIUM` to the browser executable if it is not on PATH. Fetching dependencies requires internet access. The test chat itself runs offline.

```sh
git init -q web-a
git -C web-a fetch --depth=1 https://github.com/Ajaxy/telegram-tt.git 5ccf8da8192c3013ef64609d4624dc94b33a3c6a
git -C web-a checkout --detach FETCH_HEAD
git -C web-a rev-parse HEAD
git -C web-a apply --check ../43174.patch
python3 -m venv .venv
. .venv/bin/activate
python -m pip install playwright==1.62.0
(cd web-a && npm install --no-audit --no-fund && node ../tests/build.mjs)
python tests/run.py web-a --before
```

The last command checks the original behavior. To see the new assertion fail on the unmodified client, run `python tests/run.py web-a --case initial` before applying the patch.

Apply the patch once and run the complete suite.

```sh
git -C web-a apply --index ../43174.patch
git -C web-a diff --cached --check
(cd web-a && node ../tests/build.mjs)
python tests/run.py web-a
```

`tests/build.mjs` uses the client’s Vite configuration to build `web-a/.offline`. It replaces the Telegram API with inert functions and loads synthetic messages at startup. Playwright opens the actual Web A interface in fresh contexts. It serves assets from disk and blocks outside requests, service workers and WebSockets. No API credentials, sessions, accounts or live messages are used. Keep the fixture separate from any deployed build.

## What the tests cover

The fixture generates a silent video with FFmpeg. Each measurement samples the same inline video element twice, checking both its paused flag and its playback position.

| Case | Steps and expected result with the patch |
|---|---|
| `initial` | At 390 px, start with videos off and GIFs on. Tap the message, pause in the viewer and tap ×. The original video stays paused. |
| `mounted` | On desktop, toggle video autoplay through Settings while the chat stays open. Check pause, close, manual replay and close without pausing. Re-enable autoplay and confirm the same inline element plays again. |

A local request for `/undefined` may fail on both builds. The runner reports it and checks that the video loads without a media error. Other missing local files and page errors fail the test.

These cases cover an ordinary local MP4 in Linux Chromium. Results do not establish behavior for streaming, custom covers, albums, Safari, physical phones or live Telegram accounts.

## License

The proposed changes and test code are distributed under GPL-3.0-or-later, dated 30 December 2026. See [LICENSE](LICENSE) for the complete GNU GPL version 3 text. The upstream client retains its original copyright notices.
