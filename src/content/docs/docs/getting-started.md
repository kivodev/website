---
title: Getting started
description: Install Kivo on Windows or with Docker on Linux and set it up in a browser.
---

Install Kivo on the computer or NAS that can read your media folders. Choose the Windows installer or run Docker on Linux.

## Windows

Download the **Windows x64 installer** from [the latest Kivo release](https://github.com/kivodev/kivo/releases/latest). Run the installer, then choose **Open Kivo** from the system tray. Kivo starts when you sign in to Windows.

To run without the installer, extract the Windows x64 ZIP and start `kivow.exe`. Both versions keep your library in `%ProgramData%\Kivo`. See the [Windows guide](https://github.com/kivodev/kivo/blob/main/docs/windows.md) for the server folders and command-line tools.

## Install with Docker

```sh
docker run -d --name kivo \
  --network host \
  -v /path/to/config:/config \
  -v /path/to/data:/data \
  -v /path/to/cache:/cache \
  -v /path/to/media:/media:ro \
  ghcr.io/kivodev/kivo:latest
```

Replace each `/path/to/...` with a folder on your server:

| Folder | What it holds |
| --- | --- |
| `/config` | Settings. |
| `/data` | Database and backups. Keep this folder on a local disk. |
| `/cache` | Artwork and transcoding files. Safe to lose. |
| `/media` | Your movies, shows and audiobooks. Kivo only reads it, so it can be mounted read-only. |

`--device /dev/dri` gives Kivo an Intel or AMD GPU for hardware transcoding. To use it, add the flag before the image name. The command above works without a GPU.

Host networking (`--network host`) lets the apps find the server on your network by themselves. If you'd rather publish only the port, use `-p 8484:8484` instead, and enter the server's address in each app.

## First run

Open `http://localhost:8484` on the server or `http://your-server:8484` from another device using the server’s name or IP address. The setup wizard walks you through creating an admin account and adding your libraries.

Kivo then scans your folders, identifies what's there and fetches artwork and details. Large libraries take a while the first time; you can start watching while it works.

## Next steps

- [Get the apps](/docs/apps/) for your phone, TV and other devices.
- [Set up remote access](/docs/remote-access/) to watch away from home.
