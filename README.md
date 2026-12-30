# Image + Audio to Video

Create an MP4 from one image and one audio file using GitHub Actions + FFmpeg.

## Before running

1. Upload an image file (for example, `1.png`) to the repository's **root folder**. You can use different filenames for future images; do not rename it to `image.jpg`.
2. Open **Actions** → **Build video from image + audio**.
3. Click **Run workflow**.
4. Fill in only these two fields:
   - **Audio URL**: a direct-download link or a complete file.io share link (including the part after `#`).
   - **Video resolution**: 360p, 480p, 720p, or 1080p.
5. Start the workflow. It automatically uses the most recently committed image in the repository root. When it finishes, download `output-video` from the run's **Artifacts** section.

Supported image formats include PNG, JPG/JPEG, WebP, BMP, GIF, and TIFF. Keep images in the repository root (not inside a folder). If there are several images, the workflow selects the one with the most recent commit.

## Resolution mapping

- 360p: 640×360
- 480p: 854×480
- 720p: 1280×720
- 1080p: 1920×1080

The video uses 24 FPS automatically. Only a 30-second static-image sample is encoded, then it is looped and muxed with the audio without re-encoding the video. Its duration follows the audio duration. The image is scaled to fit while preserving aspect ratio; any remaining space is black.

## Audio link requirements

Direct URLs must return the actual audio file without signing in, not an HTML preview page. Dropbox shared links may need `dl=1`.

For file.io, paste the entire share URL, including the `#` fragment. The workflow automatically installs Chromium/Playwright only for file.io and lets the browser download and decrypt the file. Share exactly one audio file (a ZIP containing one supported audio file is also accepted). Use a fresh, valid share link; don't reuse a single-download link for two runs. Avoid confidential audio links in public workflow inputs.

The workflow checks the downloaded audio's file size, duration, and decodability. It stops with an error instead of producing a misleading short video if the host returns an incomplete file.

## Note

The image is stored in the repository when you upload it, so only upload an image you're comfortable keeping there. GitHub Actions artifacts are retained for 7 days.
