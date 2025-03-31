The 2025.2 release is planned for the spring/summer of 2025.  Struck out items have been completed.

## Issues

* [Issue #292](https://github.com/smlnj/smlnj/issues/292): `SockUtil.recvVec` behaviour does not match documentation

* ~~[Issue #297](https:://github.com/smlnj/smlnj/issues/297): macOS installer does not initialize CM paths correctly~~

* [Issue #302](https://github.com/smlnj/smlnj/issues/302): `PPAbsyn` raises exception when pattern matching on infix constructor

## Other Changes

* Switch to putting CFG pickles in the binfiles and generating the code at boot time.  This change should make
  cross-platform porting easier and more robust.  It also eliminates the need for a "developer" build of the
  runtime system that includes multiple LLVM targets.
