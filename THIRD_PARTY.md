# Third-party code

This project is licensed under the GNU GPL version 3 (`LICENSE`). It contains the following code
that comes from other projects.

## FFmpeg (Bink 1 video and audio decoder)

- Files: everything in `src/media/bink/` (`bink.h`, `bink_audio.cpp`, `bink_bits.h`,
  `bink_reader.cpp`, `bink_tables.cpp`, `bink_tables.h`, `bink_video.cpp`).
- Origin: ported from FFmpeg `libavformat/bink.c`, `libavcodec/bink.c`, `binkdsp.c`,
  `binkaudio.c`; the tables in `bink_tables.cpp` are taken from `libavcodec/binkdata.h` byte for
  byte and renamed.
- Copyright: (c) 2007-2011 Konstantin Shishkov, Peter Ross, Daniel Verkamp and the FFmpeg
  developers (each file names the authors of the part it comes from).
- License: GNU Lesser General Public License, version 2.1 or later. This project uses it under
  the GNU GPL version 3, as the LGPL allows (LGPL 2.1, section 3). The notices in the files are
  kept. The license text is `src/media/bink/COPYING.LGPLv2.1`.
- Changes: C++11 port, no libav* dependencies, restructured for use on a worker thread.
  Upstream: <https://ffmpeg.org/>.

## Art

The PS Vita LiveArea icon, background and start button image in `platforms/vita/sce_sys/` are fan
art by Either-Version-9577.

## Build tools (not included)

VitaSDK and the system toolchains and libraries are used to build the binaries and are not part of
this source.
