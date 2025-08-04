The 2025.3 release is planned for the late summer / early autumn of 2025.  Struck out items have been completed.

## Issues

## Other Changes

* Switch to the [new binfile format](https://github.com/smlnj/.github/wiki/New-Binfile-Format) that treats
  binfiles and archives as generic containers.

* Switch to putting CFG pickles in the binfiles and generating the code at boot time.  This change should make
  cross-platform porting easier and more robust.  It also eliminates the need for a "developer" build of the
  runtime system that includes multiple LLVM targets.

## Stretch Goals

* Linux/ARM support (Raspberry Pi)
