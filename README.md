# ffmpeg-v4l2request

FFmpeg with the V4L2 Request API hwaccels, packaged for **Armtix (aarch64)** on the
**Radxa CM5 (RK3588S)**, so the SoC's video decoders work on a mainline kernel.

On a mainline kernel the RK3588S decoders (rkvdec for H.264/HEVC, hantro for
H.264/VP8/MPEG-2, the AV1 VPU) are *stateless* V4L2 devices. Upstream FFmpeg cannot drive
stateless decoders, so a stock `ffmpeg` decodes everything on the CPU, and Moonlight
reports "no hardware video decoding". This package is Arch's ffmpeg recipe, configured
like the Armtix package it replaces, plus Kwiboo's V4L2 Request series
([github.com/Kwiboo/FFmpeg](https://github.com/Kwiboo/FFmpeg), branch
`v4l2-request-n8.1`, 13 commits). It `provides` and `conflicts` `ffmpeg` and is
ABI-compatible, so nothing that links libavcodec needs rebuilding. Moonlight-qt, mpv and
other libavcodec users pick the decoders up through DRM_PRIME with no changes of their own.

## Tested setup

Built and tested on one setup only:

- **Board:** a ClockworkPi uConsole with a **Radxa CM5 Lite** (RK3588S). The CM5 Lite
  needs its GPU and big cores restored with a DT overlay; see
  [uconsole-radxa-cm5](https://github.com/clutchboi556/uconsole-radxa-cm5).
- **Kernel:** mainline, built from that repo. Measured on 7.2.11, and installed
  continuously since then, through 7.3.8. None of that repo's patches touch the video
  decoders, so mainline's rkvdec, hantro and AV1 drivers are used unchanged.
- **OS:** Armtix (Artix Linux ARM, dinit).
- **Package:** `2:9.0.2-1`.

Measured from the built package: H.264 on hantro at about 300 fps at 720p, HEVC on rkvdec
at about 1250 fps, no decode errors. With Moonlight, stream HEVC where you can.

Other RK3588 and RK3588S boards on a mainline kernel (full CM5, Rock 5 and others) use the
same decoder drivers and should behave the same, but are untested. Arch Linux ARM should
work too, since Armtix's ffmpeg is configured the same way, but that is untested as well.

## Files

```
PKGBUILD                 Arch ffmpeg 2:9.0.2 recipe + --enable-v4l2-request
v4l2-*.patch             Kwiboo's series, cherry-picked onto n9.0.2 with no conflicts
0001-Add-av_stream_*.patch   Arch's Chromium compatibility patch
tools/armtix-ns          rootless Armtix aarch64 build root (user namespaces + qemu)
```

The patches sit next to the PKGBUILD because makepkg does not look in subfolders.

## Building

Do not build on a small battery-powered board. The tested path is an x86_64 host running
an Armtix aarch64 root under qemu-user, with no sudo: `tools/armtix-ns` downloads the
official Armtix dinit image, verifies it, unpacks it, and enters it in user, mount and pid
namespaces. The host needs `qemu-user-static` with the aarch64 binfmt registered with the
`F` (fix-binary) flag, and subordinate uid/gid ranges for `unshare --map-auto`. A native
aarch64 Armtix machine can skip `armtix-ns` and run `makepkg -s` directly.

```sh
tools/armtix-ns setup                        # download, verify, unpack the image
R=$HOME/uconsole-build/armtix-root/root      # armtix-ns default (override with BASE=)

# Inside the root: a build user, and the recipe in its home.
tools/armtix-ns run sh -c 'pacman -Syu --noconfirm base-devel git &&
  useradd -m builder && mkdir -p /home/builder/build/ffmpeg-v4l2request'
unshare --map-auto --map-root-user sh -c "
  cp PKGBUILD *.patch $R/home/builder/build/ffmpeg-v4l2request/ &&
  chown -R \$(stat -c %u:%g $R/home/builder) $R/home/builder/build"

# Michael Niedermayer's key signs the release tags (validpgpkeys in the PKGBUILD).
tools/armtix-ns run su builder -c 'gpg --recv-keys DD1EC9E8DE085C629B3E1846B18E8928B3948D64'

# Dependencies from the PKGBUILD, then makepkg (about 25 min under qemu on a 24-thread host).
tools/armtix-ns run sh -c 'cd /home/builder/build/ffmpeg-v4l2request &&
  pacman -S --noconfirm --needed $(su builder -c "makepkg --printsrcinfo" |
    sed -nE "s/^\t(make)?depends = //p" | sed -E "s/[<>=].*//" | grep -v "\.so\$" | sort -u) &&
  su builder -c "makepkg --noconfirm --cleanbuild -f"'
```

The package lands in `$R/home/builder/build/ffmpeg-v4l2request/`. Copy it to the device
and `sudo pacman -U` it. pacman asks to replace `ffmpeg`.

## Keeping it current

**Rebuild whenever Armtix ships a new ffmpeg.** If the `pkgver` is the same, bump
`pkgrel` and rebuild. If there is a new soname (`libavcodec.so.NN`), rebase the
`v4l2-*.patch` series onto the new tag first. Until this package matches, pacman refuses
the world update.

## License

FFmpeg and the V4L2 Request patches are LGPL-2.1-or-later. This build enables GPL
components (`--enable-gpl`), so the resulting package is GPL-3.0, as the PKGBUILD states.
The PKGBUILD is adapted from Arch Linux's ffmpeg packaging (0BSD).
