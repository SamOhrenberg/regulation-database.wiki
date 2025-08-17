# Project Overview and Architecture

The whole project follows a simple, robust, and automated flow that's designed to be low-cost and easy to maintain since it doesn't require a dedicated server.

It's pretty slick:

`[YouTube/RSS]` → `[Node.js Script]` → `[faster-whisper]` → `[Git Commit & Push]` → `[GitHub Action]` → `[GitHub Pages]`

Here's the step-by-step breakdown:

1.  **Fetch Content:** The Node.js script in the `/yt-transcriber` directory checks all the YouTube channels and RSS feeds listed in its config file to see if there's any new content. It's smart enough to de-duplicate items that appear in multiple sources.
2.  **Download Audio:** For each new item, it uses `yt-dlp` to download the audio file.
3.  **Transcribe:** The audio is then passed to a local instance of the `faster-whisper` model for transcription. This is done entirely offline on the machine running the script.
4.  **Save & Update:** The resulting `.txt` file is saved to the `/transcriptions` directory. The script also generates and updates the main `metadata.json` file with information about the new episode.
5.  **Commit to Git:** The script then automatically stages the new transcription, the updated metadata file, and commits them to the `main` branch with a descriptive message.
6.  **Trigger GitHub Action:** This push to `main` kicks off a GitHub Action workflow defined in `.github/workflows/`.
7.  **Build & Deploy Webapp:** The workflow builds the React webapp, which pulls in all the latest transcription data.
8.  **Go Live:** The newly built static site is deployed to the `gh-pages` branch, which is automatically published by GitHub Pages. This makes the latest transcriptions instantly available and searchable on the live website.