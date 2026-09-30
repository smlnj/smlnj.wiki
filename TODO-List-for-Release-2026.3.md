The 2026.3 release is planned for the end of Summer of 2026.  Struck out items have been completed.

## Issues

* [Issue #251](https://github.com/smlnj/smlnj/issues/351): Real literals and `Real.fromString` disagree

## Other Changes

* ~~Introduced mixed record support into the compiler and runtime system; this mechanism is used in several
  places:~~
    - ~~passing extra arguments in `CPSTrans`~~
    - ~~representing the literal vector~~
    - ~~closure conversion~~
    - ~~preserving live variables across GC invocations~~

* ~~New version of the literal byte code that accounts for mixed records~~

## Stretch Goals

* Switch to putting CFG pickles in the binfiles and generating the code at boot time.  This change should make
  cross-platform porting easier and more robust.  It also eliminates the need for a "developer" build of the
  runtime system that includes multiple **LLVM** targets.

* New CFG IR based on "Functional SSA" design.
