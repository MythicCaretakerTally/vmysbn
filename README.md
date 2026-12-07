> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# [RustCrypto]: Cryptographic Big Integers

[![crate][crate-image]][crate-link]
[![Docs][docs-image]][docs-link]
[![Build Status][build-image]][build-link]
[![codecov][coverage-image]][coverage-link]
![Apache2/MIT licensed][license-image]
![Rust Version][rustc-image]
[![Project Chat][chat-image]][chat-link]

A pure-Rust big integer library built from the ground up for cryptographic use.

It provides constant-time, `no_std`-friendly implementations of modern formulas using const generics.

[Documentation][docs-link]

## Goals

- Supports `no_std`-friendly, const-generic, stack-allocated big integers.
- Constant-time by default (see [Security notes](#security-notes)). Functions that run in variable time are marked explicitly.
- Takes advantage of what const generics can do today on stable Rust.
- Supports `const fn` wherever possible, with the goal of computing values at compile time.
- Optional heap-allocated `Boxed*` types behind an `alloc` feature.

## Supported CPU architectures

This crate is designed to run in constant time on the following CPU architectures:

- `arm` (32-bit)
- `aarch64` ✅
- `riscv32` ✅
- `riscv64`
- `thumbv6` ✅
- `thumbv7` (with checks for `thumbv7em` ✅)
- `x86`
- `x86_64` ✅
- `wasm32` (`nlimbs` only, sampled with [Wasmcop] on Cranelift and Singlepass)

✅ marks architectures where CI uses [`ctverify`] and [BINSEC] to check the operations covered by our [verification drivers](ctverify/).

Other architectures are officially unsupported. However, a portable fallback implementation based on bitwise arithmetic and `black_box` is provided for use at your own risk, with no constant-time codegen guarantees. Please do not open issues about codegen problems on unsupported CPU architectures: they will be closed with a note that they're unsupported. If you want such problems addressed, please open a pull request that fixes them instead.

Note that this library is NOT suitable for processors with a variable-time multiplication operation—for example, one that short-circuits on multiply-by-zero / multiply-by-one, such as certain 32-bit PowerPC CPUs and microcontrollers.

## Security Notes

This crate has been [audited by NCC Group], with no significant findings. We thank [Entropy] for funding the audit. Note that the implementation has diverged significantly since that audit.

All functions in the crate are designed to execute in constant time unless explicitly specified otherwise (via a `*_vartime` name suffix).

Constant-time behavior assumes an optimized build with `debug-assertions = false` and `overflow-checks = false`, as in Cargo's default [`release` profile]. Enabling either option can introduce branches on secret values, even if no assertion fails and no arithmetic overflows.

## Minimum Supported Rust Version (MSRV) Policy

Raising the MSRV is not considered a breaking change and can happen in patch releases.

The crate's MSRV covers all supported targets and crate feature combinations, excluding explicitly unstable features.

## License

Licensed under either of:

- [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [MIT license](https://opensource.org/license/mit)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

[//]: # (badges)

[crate-image]: https://img.shields.io/crates/v/crypto-bigint?logo=rust
[crate-link]: https://crates.io/crates/crypto-bigint
[docs-image]: https://docs.rs/crypto-bigint/badge.svg
[docs-link]: https://docs.rs/crypto-bigint/
[build-image]: https://github.com/RustCrypto/crypto-bigint/actions/workflows/crypto-bigint.yml/badge.svg?branch=master
[build-link]: https://github.com/RustCrypto/crypto-bigint/actions/workflows/crypto-bigint.yml?query=branch:master
[coverage-image]: https://codecov.io/gh/RustCrypto/crypto-bigint/graph/badge.svg?token=B4J72KDXXJ
[coverage-link]: https://codecov.io/gh/RustCrypto/crypto-bigint
[license-image]: https://img.shields.io/badge/license-Apache2.0/MIT-blue.svg
[rustc-image]: https://img.shields.io/badge/rustc-1.87+-blue.svg
[chat-image]: https://img.shields.io/badge/zulip-join_chat-blue.svg
[chat-link]: https://rustcrypto.zulipchat.com/#narrow/stream/300602-crypto-bigint

[//]: # (links)

[RustCrypto]: https://github.com/rustcrypto
[`ctverify`]: https://github.com/RustCrypto/ctverify
[BINSEC]: https://binsec.github.io/
[Wasmcop]: https://github.com/jedisct1/wasmcop
[audited by NCC Group]: https://www.nccgroup.com/us/research-blog/public-report-entropyrust-cryptography-review/
[Entropy]: https://entropy.xyz/
[`release` profile]: https://doc.rust-lang.org/cargo/reference/profiles.html#release


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
