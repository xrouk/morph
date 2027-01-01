<img src="docs/icon.png" width="96" alt="">

# Morph

Converts video, audio and images between 54 formats, on your own computer.

Drop files or folders on the window, choose what they should become, and press
*Convert All*. You can set a format for each file, or one for all of them. Each file can be paused.

![Morph converting a list of files](docs/convert.png)

## Installing

Download `Morph-Setup.exe` from the
[latest release](https://github.com/xrouk/morph/releases/latest) and open it. It
needs 64-bit Windows 10 or 11, and no administrator. It is not code-signed, so
Windows may warn about an unknown publisher.

Morph uses [FFmpeg](https://ffmpeg.org) to convert files. If you don't have it,
the installer downloads it for you (252 MB) from
[Gyan's builds](https://www.gyan.dev/ffmpeg/builds/) and checks that it is the
right file. Uninstalling Morph removes that copy too, and keeps your settings.

If you have another program called Morph, this one installs as *Morph Converter*
so that neither replaces the other.

### Without installing

`Morph.exe`, in the same release, runs on its own. If FFmpeg is missing, Morph
offers to install it with winget. You can also put `ffmpeg.exe` and `ffprobe.exe`
next to `Morph.exe`.

### Check your download (optional)

Releases are signed with [Minisign](https://jedisct1.github.io/minisign/), so you
can check that a file came from me and wasn't changed. Download its `.minisig`
file next to it, then run this in the same folder:

```powershell
minisign -Vm Morph-Setup.exe -P RWQ9bjPMRHW04jNxwyYVgj0fC3pnvl5ZGeBQsmjgCikin5GqRhwuuZo3
```

It should say `Signature and comment signature verified`. For the version without
an installer, use `Morph.exe` instead. The same public key is in
[minisign.pub](minisign.pub).

## Formats

- **Video:** MP4, MKV, MOV, WebM, AVI, WMV, M4V, FLV, MPG, VOB, TS, M2TS, 3GP, OGV, MXF
- **Audio:** MP3, M4A, WAV, FLAC, OGG, Opus, AAC, ALAC, WMA, AIFF, M4R, M4B, MKA, AC3, MP2, AMR, WavPack, TTA, CAF, AU
- **Images:** PNG, JPG, WebP, AVIF, GIF, ICO, PDF, TIFF, BMP, JXL, APNG, JP2, TGA, QOI, EXR, HDR, PPM, PCX, SGI

It opens these except PDF, plus SVG, PSD and most other things FFmpeg can read.

It also converts between kinds:

| From | To | You get |
| --- | --- | --- |
| Video | Audio | Its sound |
| Video | GIF, WebP, AVIF, APNG | An animation |
| Video | Other images | One frame |
| Audio | Video | The cover art, or a moving waveform |
| Audio | Image | The cover art, or a drawing of the waveform |
| Image | Video | A few seconds of the picture, or the animation |

Only a picture, or a video without sound, cannot become audio.

## Good to know

- The original file is never changed or replaced.
- If only the container changes, such as MKV to MP4, the video is copied instead
  of encoded again. That takes seconds and loses nothing. *Small* quality or a
  smaller size always encodes.
- HDR video becomes ordinary colour for H.264, and stays HDR for H.265 and AV1.
- See-through parts turn white in formats without transparency.
- Settings are kept in `%APPDATA%\Morph\settings.json`.
- *Check for updates* in About downloads a newer version, checks that it is signed
  with the key above, installs it and opens Morph again.
- Morph only goes online when you press that, or let it install FFmpeg.

## License

Morph is free to download and use, but it is not open source: the source code is not published, and all rights are reserved.

Made by Rouk using Claude.
