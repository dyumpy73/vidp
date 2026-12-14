# VidP (Video Player)

Lightweight C media player built with FFmpeg, SDL3, and libass.

## Features

- Hardware decode (VAAPI / CUDA / VDPAU) with automatic SW fallback
- ASS/SSA + SRT/WebVTT subtitles, pre-loaded so they never desync
- Interactive OSD with mouse controls (play, seek, volume, subtitles)
- Multi-threaded pipeline, persistent demuxer (seek works after EOF)
- Playlist from folders or files, natural sort
- Idle screen with file picker + drag & drop

## Install

**Any Linux (recommended):**
```bash
wget https://github.com/dyumpy73/vidp/releases/latest/download/VidP-x86_64.AppImage
chmod +x VidP-x86_64.AppImage
./VidP-x86_64.AppImage
```

**Debian Forky / Testing / Sid:**
```bash
wget https://github.com/dyumpy73/vidp/releases/latest/download/vidp_0.2.1_amd64.deb
sudo dpkg -i vidp_0.2.1_amd64.deb
sudo apt install -f
```

> **`.deb`** is built on Debian Forky. Older Debian use the AppImage.

## Building

Deps: FFmpeg 6.1+, SDL3, SDL3_ttf, libass, plus a TrueType font.

### Arch
```bash
sudo pacman -S gcc pkg-config ffmpeg sdl3 sdl3_ttf libass ttf-dejavu
```

### Debian / Ubuntu
```bash
sudo apt install gcc pkg-config libavcodec-dev libavformat-dev libavutil-dev \
    libswscale-dev libswresample-dev libsdl3-dev libsdl3-ttf-dev libass-dev \
    fonts-dejavu-core

make release                    # optimized
sudo make install               # or: make install PREFIX=$HOME/.local
```

Manual build without Make:
```bash
gcc -O2 -Wall -Wextra src/*.c -o vidp \
    $(pkg-config --cflags --libs libavformat libavcodec libavutil \
      libswscale libswresample sdl3 sdl3-ttf libass) -lm -lpthread
```

## Usage

```bash
vidp file.mkv         # single file
vidp folder/          # directory
vidp ep1.mkv ep2.mkv  # explicit files
vidp                  # idle screen
```

- Supported: `mkv mp4 avi webm mov flv m4v wmv mpg mpeg ogv`.

## Controls

### Keyboard

| Key | Action |
| :--- | :--- |
| **Space** | Pause / resume |
| **← / →** | Seek −10s / +10s |
| **↑ / ↓** | Volume ±10% |
| **F** | Fullscreen |
| **N / P** | Next / Previous track |
| **V** | Toggle subtitles |
| **S** | Cycle subtitle streams |
| **Esc** | Quit |


### Mouse

Move mouse → OSD appears. Click play/pause, drag seek bar, prev/next, CC, mute.

### idle & File picker

| Key | Action |
| :--- | :--- |
| **CTRL+O** | Open file picker |
| **Enter** | Play (or open folder) |
| **Backspace** | Parent folder |
| **Space + arrows** | Range select |
| **Ctrl+A** | Select / unselect all |
| **Ctrl+Enter** | Play all media in the folder |
| **Esc** | Cancel / quit |


## Environment

| Variable | Effect |
| :--- | :--- |
| `VIDP_SCALE=off` | Disable texture downscaling to window size |
| `VIDP_THREADS=<n>` | Video decoder threads (default 2 on HW, min(4,cores) on SW). |
| `VIDP_FRAME_QUEUE=<n>` | Frame queue size, 2–8. |
| `VIDP_PACKET_QUEUE=<n>` | Packet queue size, 4–32. |
| `VIDP_LOWMEM=1` | Minimal queues for low-RAM systems. |
| `VIDP_HW=off` | Force software decode. |


 ## Known Limitations
 
- Single audio track only (first one).
- Image-based subtitles (PGS, VobSub) are not supported.
- No audio-only files.
- No loop.
- HDR → 8-bit without tone mapping (no zero-copy HW decode).
- Network streams (`http://`, `rtsp://`) are not supported.

## License

[GNU General Public License v2.0 or later](LICENSE).

Third-party:
- **FFmpeg** — GPL-2.0-or-later — [ffmpeg.org](https://ffmpeg.org/)
- **SDL3** — zlib — [libsdl.org](https://www.libsdl.org/)
- **libass** — ISC — [github.com/libass/libass](https://github.com/libass/libass)
