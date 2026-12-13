
```markdown
# Architecture and How It Works

High-resolution videos on platforms like YouTube are served as separate adaptive video and audio streams rather than a single pre-muxed file. `downloader.py` automates the full pipeline locally:

1. **URL & Metadata Extraction (`yt-dlp`):**
   `yt-dlp` parses the target URL, queries platform player endpoints, and enumerates available video and audio formats.
2. **JavaScript Challenge Solving (`Deno`):**
   When YouTube requires dynamic signature or player challenge evaluation, `yt-dlp` invokes `Deno` (`[jsc:deno] Solving JS challenges using deno`) so high-bitrate formats remain accessible.
3. **Stream Download:**
   The best video stream (e.g., `f399.mp4`) and audio stream (e.g., `f140.m4a`) are downloaded concurrently to the target directory.
4. **Muxing & Cleanup (`FFmpeg`):**
   `FFmpeg` muxes the video and audio tracks into a single `.mp4` container without re-encoding quality loss, then deletes the temporary split files.