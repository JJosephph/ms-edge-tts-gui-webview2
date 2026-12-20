# Edge TTS Voice Studio WebView2

WebView2 edition release downloads and feedback.

## Latest Release

- Version: `1.7.7`
- Windows: x64
- Installer: [EdgeTTSGui-WebView2-Setup.exe](https://github.com/JJosephph/ms-edge-tts-gui-webview2/releases/download/v1.7.7/EdgeTTSGui-WebView2-Setup.exe)
- Size: 162.2 MiB
- SHA-256: `f209724fe20be14a22b52465de01922f5baa417f2129667b68e2bad5484637c7`
- Synthesis engine: `edge-tts 7.4.2`

The independent installer can be installed alongside the classic edition.
Microsoft Edge online voices require an internet connection. Temporary service
rate limits or network failures can delay a request; the application reports
generation failures so affected items can be retried.

## Features

- Whole document, page, line, and file-batch synthesis
- Microsoft Edge online voices and bundled Kokoro Chinese voices
- MP3, SRT subtitle, timeline, and batch ZIP exports
- Local desktop bridge with per-launch loopback credentials

The immutable startup and restore-default voice is
`en-US-AndrewMultilingualNeural`. Voice favorites affect filtering only.

## Licensing

The WebView2 edition is free to use and distributed as a Windows installer.
This repository does not publish the WebView2 UI source code. See
`notices/DISTRIBUTION.txt` in the installation folder for licensing and
library replacement instructions. The corresponding third-party source
archives are in `notices/sources/`.

## Project and Feedback

The classic open-source application is maintained at
[ms-edge-tts-gui](https://github.com/JJosephph/ms-edge-tts-gui). Report WebView2
issues in [GitHub Issues](https://github.com/JJosephph/ms-edge-tts-gui-webview2/issues).
