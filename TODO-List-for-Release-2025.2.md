The 2025.2 release is planned for the summer of 2025.  Struck out items have been completed.

## Issues

* [Issue #292](https://github.com/smlnj/smlnj/issues/292): `SockUtil.recvVec` behaviour does not match documentation

* ~~[Issue #297](https:://github.com/smlnj/smlnj/issues/297): macOS installer does not initialize CM paths correctly~~

* ~~[Issue #302](https://github.com/smlnj/smlnj/issues/302): `PPAbsyn` raises exception when pattern matching on infix constructor~~

* ~~[Issue #303](https://github.com/smlnj/smlnj/issues/303): The exception `IO.Io` is not accessible~~

* ~~[Pull #306](https://github.com/smlnj/smlnj/pull/306): Extend inverse power of 5 table for `Real.fromString`~~

* ~~[Pull #311](https://github.com/smlnj/smlnj/pull/311): Fix `heap2exec`~~

## Other Changes

* ~~Updates to ASDLgen tool~~

* ~~Update CFG ASDL specification to include more bit-level operations~~

* Switch to putting CFG pickles in the binfiles and generating the code at boot time.  This change should make
  cross-platform porting easier and more robust.  It also eliminates the need for a "developer" build of the
  runtime system that includes multiple LLVM targets.

## Stretch Goals

* Linux/ARM support (Raspberry Pi)
