# Changelog

## [0.7.1](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.7.0...feedback_machines/v0.7.1) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([52c9f3a](https://github.com/seuros/feedback_machines/commit/52c9f3a4dc18473f3bd204b96bdcbd138a3420c7))

## [0.7.0](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.6.2...feedback_machines/v0.7.0) (2026-11-18)


### ⚠ BREAKING CHANGES

* exact, zero-width hysteresis bands over Thresholds<T>

### Features

* exact, zero-width hysteresis bands over Thresholds&lt;T&gt; ([baa2b02](https://github.com/seuros/feedback_machines/commit/baa2b0288c1f8a20248acebeb47ee4a92a00e385))

## [0.6.2](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.6.1...feedback_machines/v0.6.2) (2026-11-17)


### Features

* Dwell, a condition that must hold continuously for a span ([ca0e3a6](https://github.com/seuros/feedback_machines/commit/ca0e3a63bc8a5e759ff514c67869af2daaa7d737))

## [0.6.1](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.6.0...feedback_machines/v0.6.1) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([9bb4894](https://github.com/seuros/feedback_machines/commit/9bb4894c90331d9112dbb49a74f130eaa28c4eb3))

## [0.6.0](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.5.1...feedback_machines/v0.6.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* add Pid/Hysteresis restored and seal both controllers

### Features

* add Pid/Hysteresis restored and seal both controllers ([c5dc3b7](https://github.com/seuros/feedback_machines/commit/c5dc3b7d97857ccd596562f6364c6918cb63b173))

## [0.5.1](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.5.0...feedback_machines/v0.5.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 ([3ddc2cc](https://github.com/seuros/feedback_machines/commit/3ddc2cca66cf3c87e3181b7da7aab665221dc43b))

## [0.5.0](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.4.0...feedback_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* read reals exactly through matryona-machines 0.3

### Features

* read reals exactly through matryona-machines 0.3 ([21418cd](https://github.com/seuros/feedback_machines/commit/21418cdbfe6b897fe9de975ca9b8a157aed6b648))

## [0.4.0](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.3.0...feedback_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* build the binding on matryona-machines 0.2; read Gains and Limits from the struct; compiler-checked symbols; ship no test files

### Features

* build the binding on matryona-machines 0.2; read Gains and Limits from the struct; compiler-checked symbols; ship no test files ([19023a5](https://github.com/seuros/feedback_machines/commit/19023a591da9a54ecb606eab51a9cc035eccf7a7))

## [0.3.0](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.2.0...feedback_machines/v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* seal Gains and Limits, re-validate them at the binding, hold no borrow while Limits.new runs

### Features

* seal Gains and Limits, re-validate them at the binding, hold no borrow while Limits.new runs ([8aee9ef](https://github.com/seuros/feedback_machines/commit/8aee9efe086af88530c672abd235f92f64d4fb32))

## [0.2.0](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.1.4...feedback_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* converted to the fleet conventions. One exhaustive Refusal per crate, Result from every operation that can refuse, a refusal changes nothing, provable idempotent repeats are honoured, Ruby mirrors the core. No compatibility aliases. step and observe return Result; Ruby takes Gains and Limits values.

### Features

* refuse bad samples with Refusal and take elapsed as Integer nanoseconds in Ruby ([cc23741](https://github.com/seuros/feedback_machines/commit/cc23741e0f1309717910b8752b14e6bbef1dcf13))

## [0.1.4](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.1.3...feedback_machines/v0.1.4) (2026-11-06)


### Bug Fixes

* crates.io keywords and categories for the core ([fa5503e](https://github.com/seuros/feedback_machines/commit/fa5503e226b815de6da68bf3710f3b108c27ce2c))

## [0.1.3](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.1.2...feedback_machines/v0.1.3) (2026-11-06)


### Bug Fixes

* keep test sources out of the packaged gem and crate ([d507afd](https://github.com/seuros/feedback_machines/commit/d507afd8ea54ec317a9b3dccbeb0cb4e3d455f6f))

## [0.1.2](https://github.com/seuros/feedback_machines/compare/feedback_machines/v0.1.1...feedback_machines/v0.1.2) (2026-11-06)


### Bug Fixes

* cross builds no longer compile for the host ([c724a14](https://github.com/seuros/feedback_machines/commit/c724a1461d0e5e0b8a710ce12222a14f1c1f4013))

## [0.1.1](https://github.com/seuros/feedback_machines/compare/feedback_machines-v0.1.0...feedback_machines/v0.1.1) (2026-11-06)


### Features

* initial extraction ([d273a1e](https://github.com/seuros/feedback_machines/commit/d273a1e1a17979e275ded3d02618e316e45d34f3))
