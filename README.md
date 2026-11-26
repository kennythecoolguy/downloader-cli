# Downloader

A simple interactive YouTube video and audio downloader built with Python.

## Features

- Download YouTube videos
- Download audio
- Choose download quality
- Interactive terminal interface
- Progress display
- Clean and simple CLI

## Requirements

- Python 3.9 or newer
- FFmpeg (handled through `imageio-ffmpeg`)

## Installation

1. Download or clone this repository
2. Open PowerShell inside the project folder (the folder containing `pyproject.toml`)
3. Run:

```powershell
py -m pip install .
```

Wait for the installation to finish.

## Usage

Once installed, open PowerShell anywhere and run:

```powershell
downloader start
```

That's it. The interactive downloader will launch.

## Help

To see available commands and options:

```powershell
downloader --help
```

## Updating

To install a newer version, open PowerShell inside the updated project folder and run:

```powershell
py -m pip install .
```

## Dependencies

- yt-dlp
- Rich
- Questionary
- imageio-ffmpeg
