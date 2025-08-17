So, you want to run the transcriber script yourself? Awesome. This guide will walk you through setting up all the required tools. It might look like a lot, but you only have to do this setup once.

### 1. Prerequisites: The Tools You Need

The script relies on a few powerful command-line tools. You'll need to install them on your machine.

*   **Node.js**
    *   **What it is:** The runtime environment for the JavaScript-based transcriber script.
    *   **How to get it:** Download the "LTS" version from the official [Node.js website](https://nodejs.org/).

*   **yt-dlp**
    *   **What it is:** The workhorse for downloading all media from YouTube, RSS feeds, and basically anywhere else.
    *   **How to get it:** Follow the installation instructions on the [official yt-dlp GitHub page](https://github.com/yt-dlp/yt-dlp#installation).

*   **FFmpeg**
    *   **What it is:** A required dependency for `yt-dlp`. It handles all the audio and video processing, like extracting audio from a video file.
    *   **How to get it:** Download it from the [official FFmpeg website](https://ffmpeg.org/download.html). Installation can be a bit tricky; just make sure the `ffmpeg.exe` file is in a location your system can find (i.e., in your system's PATH).

*   **faster-whisper (Standalone)**
    *   **What it is:** A high-performance, local version of OpenAI's Whisper model for transcription.
    *   **How to get it:** Go to the [whisper-standalone-win releases page](https://github.com/Purfview/whisper-standalone-win/releases) and download a version. The `xxl-v3` or `large-v3` versions are recommended for the best accuracy. Unzip the file and place the `.exe` somewhere memorable.

### 2. Script Configuration

Once the tools are installed, you need to tell the script where to find them.

1.  Open the `/yt-transcriber/config.js` file.
2.  Update the `fasterWhisperPath`, `ytDlpPath`, and `ffmpegPath` variables to point to the exact locations of the executables on your machine.

### 3. Running the Script

You're all set. To run the script:

1.  Navigate to the transcriber directory in your terminal: `cd yt-transcriber`
2.  Install the Node.js dependencies: `npm install`
3.  Run the script: `node index.js`

The script will handle the rest and log its progress to your console.