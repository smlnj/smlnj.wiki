The 2025.3 release is planned for the late summer / early autumn of 2025.  Struck out items have been completed.

## Issues

* ~~[Issue #314](https://github.com/smlnj/smlnj/issues/314): LLVM fails to build using the build.sh script~~

* ~~[Issue #315](https://github.com/smlnj/smlnj/issues/315): Run-time system fails to build using the `build.sh` script~~

* ~~[Issue #316](https://github.com/smlnj/smlnj/issues/316): asdlgen fails to build with gcc 15~~

## Other Changes

* ~~Switch to the [new binfile format](https://github.com/smlnj/.github/wiki/New-Binfile-Format) that treats
  binfiles and archives as generic containers.~~

* Switch to putting CFG pickles in the binfiles and generating the code at boot time.  This change should make
  cross-platform porting easier and more robust.  It also eliminates the need for a "developer" build of the
  runtime system that includes multiple **LLVM** targets.

* ~~Switch the pickling of skeletons in **CM** to use an **ASDLgen** pickler.  Eventually, we want to switch all of the
  compiler's pickling infrastructure over to **ASDLgen**, so this change is a first step toward that goal.~~

* Expose new bit-level primops that were introduced in 2025.2 (*e.g.*, population count, count leading zeros, *etc*.).

## Stretch Goals

* ~~Linux/ARM support (Raspberry Pi)~~
