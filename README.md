# Muybridge Motion

Record your screen, edit the video and make it small, on Windows.

- Record the whole screen or a part of it, with your face in a corner if you like
- Cut, join, speed up, add text, blur passwords, zoom, crop, change colors and backgrounds
- Add music, record a voice over, take away background noise
- Make recordings much smaller without visible loss, and export where you want

## Download

**[Download Muybridge Motion for Windows](https://github.com/alkadoHs/muybridge-motion/releases/latest/download/MuybridgeMotion-Setup.exe)**

Open the file you downloaded and press **Install**. It installs just for you, without an
administrator, and appears in the Start menu.

Windows may say "Windows protected your PC", because the app is new and not yet known to
Windows. Choose **More info**, then **Run anyway**.

You need Windows 10 or 11, 64-bit. The first time it starts, the app downloads FFmpeg, the
engine it uses for video, unless it is installed already (about 115 MB, once).

## Updates

The app looks for a new version once a day, downloads it in the background, and installs it
the next time it starts, or when you press **Restart now**. You can turn this off in
Settings. Every update is signed; one that isn't signed by the maker is never installed.

## Removing it

Open Windows Settings, then Apps, then Installed apps, find Muybridge Motion and choose
Uninstall. Your projects, recordings and exported videos are kept.

## Checking a download

Each release has `SHA256SUMS`, the checksum of the installer, and `SHA256SUMS.sig`, its
Ed25519 signature. The public key is:

```
557a5a1a4ad83491b73d778a3b8c5d48e5d11961cdac639404ebb71999a5767c
```

## About the name

Eadweard Muybridge photographed a running horse in 1878, frame by frame. Those pictures were
among the first moving pictures.

FFmpeg is free software under the GPL, in a build by [gyan.dev](https://www.gyan.dev/ffmpeg/builds/).
