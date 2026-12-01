# Snipou

Free, lightweight screenshot, whiteboard and screen recording app for Windows. One hotkey, a
precise capture, a clean annotation editor, and the result is already in your clipboard. Zoom
and draw on your screen while you present. When it has to move, record it and edit the video.

![Annotating a screenshot in Snipou: numbered steps, an arrow, a callout and blurred personal data](media/02-annotate.png)

## Download

[![Get it from Microsoft](media/microsoft-store-badge.svg)](https://apps.microsoft.com/detail/9MZSSPHWZ8BL)

- **[Microsoft Store](https://apps.microsoft.com/detail/9MZSSPHWZ8BL)**: the simplest way;
  Windows installs it and keeps it up to date.
- **[Installer](https://github.com/arnaudgastelblum/snipou-releases/releases/latest/download/snipou-setup.exe)**:
  installs for the current user, no administrator rights needed.
- **[Portable](https://github.com/arnaudgastelblum/snipou-releases/releases/latest/download/snipou-portable.zip)**:
  unzip it anywhere and run `snipou.exe`, no installation needed.

Every version, with its notes and checksums, is on the [Releases](https://github.com/arnaudgastelblum/snipou-releases/releases) page.

Requirements: Windows 10 or 11 (64-bit) with the Microsoft Edge WebView2 runtime, which ships
with Windows 11 and recent Windows 10 updates (the installer adds it when it is missing).

## Features

- **Capture**: region, window, full screen, scrolling and repeat last region, on a frozen screen.
  Windows, menus and parts of a window (toolbars, panels, lists) are detected under the pointer.
  The default hotkey is `Ctrl+Shift+C`.
- **Clipboard first**: the capture is copied as an image and as a file, ready to paste into a
  document, a chat or a folder.
- **Annotate**: arrows, shapes, text, callouts, highlighter, numbered steps, blur, spotlight,
  crop, pen, stamps and image effects. Hold a key while drawing for a rectangle, a line, an
  ellipse or an arrow.
- **Boards**: an infinite canvas to explain with shapes, arrows, connectors, sticky notes and
  pictures, with 36 board themes, a clean or hand-drawn look and alignment guides. Frame a board
  into pages, present them as a slideshow, or export them to PDF and PowerPoint.
- **Present**: zoom into your screen (`Ctrl+1`), draw on it with pen, highlighter, arrows,
  shapes, text, blur, a laser pointer or a spotlight (`Ctrl+2`), show a break timer (`Ctrl+3`)
  or keep working in live zoom (`Ctrl+4`). Everything shows in a screen share, and the annotated
  screens are kept in the library's Presentations tab.
- **Retouch**: crop, magic wand and eraser; open any picture file as a capture.
- **Record**: a region, a window or the whole screen, with the microphone, the system sound and
  the camera. Every click becomes a numbered step screenshot. MP4 or GIF.
- **Edit the video**: cut, speed up, zoom, captions, lower thirds, transitions, music with
  ducking, loops, animated intros, outros and calls to action saved as your own templates, and
  MP4 export.
- **Library**: recent captures, boards, recordings and video projects, one click away, in
  folders and sub-folders, with a full backup and restore. Share any of them as one `.snipou`
  file.
- **Languages**: English, French, Spanish, Dutch and German.
- **Private**: no account, no telemetry, no network calls. Everything stays on your computer.

![Placing steps, an arrow and blur on a screenshot](media/annotate.gif)

![A Snipou board explaining a weekly routine with steps, a screenshot, a callout and sticky notes](media/03-board.png)

![The same board in four themes: Cards, Pastel, Blueprint and Chalkboard](media/04-themes.png)

![A board split into four pages, ready to present](media/board-pages.webp)

![Zooming into a dashboard with Ctrl+1 and drawing on it](media/presenter.webp)

![The video editor: an animated intro over a looping clip, a music track and the Repeat settings](media/video-editor.webp)

## First launch

The installer and portable builds are not code-signed yet, so Windows may show "Windows protected your PC" the first time.
Click **More info**, then **Run anyway**.

Snipou starts with Windows and waits in the notification area, so its hotkeys always work. To
turn that off: Settings › General › **Launch at login** (or Windows Settings › Apps › Startup).
The portable build never adds itself to startup.

To check a download, compare its SHA-256 with `SHA256SUMS.txt` in the release:

```powershell
Get-FileHash .\snipou-setup.exe -Algorithm SHA256
```

## Updates

The Store edition is updated by Windows. The installer and portable builds never check for
updates by themselves: new versions are published on the
[Releases](https://github.com/arnaudgastelblum/snipou-releases/releases) page; on GitHub,
**Watch → Custom → Releases** notifies you of them.

## Licence

Snipou is free to use, for personal and professional purposes. It is closed source; all rights
reserved. See [LICENSE](LICENSE). It includes open-source components, listed with their licences
in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
