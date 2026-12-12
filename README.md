# OpenShot Dual
Independent, MIT-licensed browser camera prototype. One camera feed, two center-cropped video files (9:16 and 16:9), with shared microphone audio. No backend, tracking, accounts, or dependencies.

## Deploy free
Create a public GitHub repository, upload these files at its root, then Settings > Pages > Deploy from a branch > main / (root) > Save. Open the resulting HTTPS Pages URL in Safari or Chrome. For local development use `python3 -m http.server 8000` and open http://localhost:8000 on the same computer.

## Usage
Enable camera, grant permissions, choose quality/FPS, press REC, press STOP, save both videos. Keep the tab visible. Choose Auto for browser-supported MP4 or WebM. On iOS use Share if available to save to Photos or Files.

## Limitations
This is a single-lens prototype, not a native multi-camera clone. Both outputs are center crops and may upscale. Independent browser encoders do not guarantee frame-exact synchronization, requested FPS, native quality, HEVC, MOV, or 4K performance. Torch only works if exposed by the device. Long recordings consume memory; start with 5–10 seconds at 720p. Camera permissions require HTTPS or localhost. Physical camera recording has not been tested on iPhone hardware. Video files remain in memory until saved, replaced by a subsequent recording, or the page closes.
