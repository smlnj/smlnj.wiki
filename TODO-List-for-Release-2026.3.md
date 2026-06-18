The 2026.3 release is planned for the end of Summer of 2026.  Struck out items have been completed.

## Issues

* [Issue #251 (Real literals and `Real.fromString` disagree)](https://github.com/smlnj/smlnj/issues/351)

## Other Changes

* Switch to putting CFG pickles in the binfiles and generating the code at boot time.  This change should make
  cross-platform porting easier and more robust.  It also eliminates the need for a "developer" build of the
  runtime system that includes multiple **LLVM** targets.

## Stretch Goals

* New CFG IR based on "Functional SSA" design.
