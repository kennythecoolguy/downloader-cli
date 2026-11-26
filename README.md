# Downloader CLI

A simple YouTube downloader that works directly from your terminal.

I made this project with Python to make downloading videos and audio easier. You just enter a link, choose your preferred quality and format, and let it do its thing.

## Features

- Download videos in MP4
- Extract audio in MP3
- Choose video resolution
- Choose audio quality
- View video information before downloading
- Pick your own download folder
- Live download progress
- Interactive terminal interface

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/downloader-cli.git
cd downloader-cli
```

Install the dependencies:

```bash
pip install -e .
```

## Usage

Start the downloader:

```bash
python -m downloader start
```

Once it starts, follow the instructions in the terminal to download your video or audio.

## Requirements

- Python 3.10 or newer
- FFmpeg (recommended)

## Built with

- Python
- yt-dlp
- Rich
- Questionary

## License

MIT License.

---

Made with Python.
