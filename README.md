# remedy-sidecars

Pinned mirror of third-party binaries bundled into Remedy desktop apps, so builds
don't depend on upstream download sites staying up or allowing CI traffic.

Assets are copied **unmodified** from upstream. Consumers must verify them against
the SHA-256 values pinned in their own repo (see `scripts/fetch-sidecars.sh` in
`remedy-transcription`), not against `SHA256SUMS` here alone.

## Releases

### `ffmpeg-9.1-macos-arm64`

| Asset | SHA-256 |
|---|---|
| `ffmpeg.zip` | `1f66e9a690a7f1c9e60b012379f8869c11818d1797f45b21dbb2f2564ba61ae1` |
| `ffprobe.zip` | `6ef2df5f575042923a28537ab37adf936f28bf3e7b85de23a1447ed447ec1dbd` |

- Upstream: Martin Riedl's FFmpeg builds, https://ffmpeg.martin-riedl.de/
  (`/download/macos/arm64/1795207104_9.1/`). Checksums match the `.sha256` files
  published there.
- Static arm64 build (links only macOS system libraries), signed with Developer ID
  team `KU3N25YGLU`.
- License: FFmpeg built with `--enable-gpl --enable-version3`, so GPLv3.
  Source: https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz and the build scripts at
  https://ffmpeg.martin-riedl.de/.

#### Observed on 2026-12-30

The downloaded `ffmpeg.zip` and `ffprobe.zip` from `ffmpeg-9.1-macos-arm64`
matched the SHA-256 values above. Both extracted executables reported the
same build flags (`-buildconf`),
signing chain (`codesign -dv --verbose=2`) and linked libraries (`otool -L`).

```text
configuration: --prefix=/Volumes/ffmpeg_arm64/out --pkg-config-flags=--static --extra-version='https://www.martin-riedl.de' --enable-gray --enable-libxml2 --enable-version3 --enable-gpl --enable-openssl --enable-libfreetype --enable-fontconfig --enable-libharfbuzz --enable-libbluray --enable-libsnappy --enable-libsrt --enable-libvmaf --enable-libass --enable-libklvanc --enable-libzimg --enable-libzvbi --enable-libaom --enable-libdav1d --enable-libopenh264 --enable-libopenjpeg --enable-librav1e --enable-libsvtav1 --enable-libvpx --enable-libvvenc --enable-libwebp --enable-libx264 --enable-libx265 --enable-libmp3lame --enable-libopus --enable-libvorbis --enable-libtheora

Authority=Developer ID Application: Martin Riedl (KU3N25YGLU)
Authority=Developer ID Certification Authority
Authority=Apple Root CA
TeamIdentifier=KU3N25YGLU
```

- `/System/Library/Frameworks/` — Foundation.framework, AudioToolbox.framework,
  CoreAudio.framework, AVFoundation.framework, CoreVideo.framework,
  CoreMedia.framework, CoreGraphics.framework, IOKit.framework, OpenGL.framework,
  VideoToolbox.framework, ApplicationServices.framework, CoreFoundation.framework,
  CoreImage.framework, AppKit.framework, CoreServices.framework,
  DiskArbitration.framework, CoreText.framework
- `/usr/lib/` — libSystem.B.dylib, libbz2.1.0.dylib, libiconv.2.dylib,
  libc++.1.dylib, libobjc.A.dylib

## Updating

1. Download the new build and its published `.sha256` from upstream; confirm they match.
2. Create a new release here named for the version (never replace assets in an
   existing release).
3. Update the URL and pinned SHA-256 values in the consuming repo.
