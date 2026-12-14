# Funke Tools: corresponding source of ffmpeg-core and libheif-js

[funke.tools](https://funke.tools) runs two open-source binaries in the browser whose licences require offering their source:

- `@ffmpeg/core` 0.12.10, a GPL build of FFmpeg 5.1.4 (with x264, x265, LAME, FriBidi and other libraries), used under the GPL-3.0.
- `libheif-js` 1.23.5 (LGPL-3.0), with libheif and libde265.

The complete corresponding source of both, each at its exact commit, is attached to the release
[`ffmpeg-core-0.12.10-source`](../../releases/tag/ffmpeg-core-0.12.10-source) as `ffmpeg-core-0.12.10-source.tar.gz`, with its SHA-256.
`SOURCES.txt` inside the archive lists the URL, ref, commit and licence of every piece, and the build scripts of
[ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm/tree/v12.15) are included.

This repository holds only that source. The licence texts are in `LICENSES/`.
