# Installation and Environment Setup

## 1. System Dependencies

This tool relies on three components working together:

| Component | Role |
| :--- | :--- |
| **`yt-dlp`** | Extracts stream URLs and downloads video/audio tracks |
| **`FFmpeg`** | Merges separate high-resolution video (`.mp4`) and audio (`.m4a`) streams |
| **`Deno`** | Executes JavaScript challenges required by modern YouTube extractors |

## 2. Windows Installation (`winget`)

Run the following commands in Command Prompt or PowerShell:

```powershell
winget install --id yt-dlp.yt-dlp -e
winget install --id Gyan.FFmpeg -e
winget install --id DenoLand.Deno -e