# Contributing to Floki

Thanks for your interest in Floki.

Floki is a single-maintainer project — a tool I built for my own VFX and compositing
work and released publicly because it might be useful to others. That shapes what I
can realistically take on, so this document is mostly about setting expectations
honestly rather than listing rules.

## Pull requests

**I'm not accepting unsolicited pull requests.**

This isn't a judgement about code quality. Reviewing a change here means holding the
GPU render pipeline, the playback memory contract, and a patched `exr` fork in my head
at the same time, and I can't do that reliably for changes I didn't plan. I'd rather
say so up front than leave good work sitting in a queue for months.

There is one exception: if I've explicitly asked you for a change, or an issue is
labelled `help wanted` and assigned to you, a PR is welcome and expected.

## What actually helps

Issues. Genuinely — this is where an outside perspective is worth the most to me:

- **Bug reports**, especially crashes, hangs, and rendering that comes out wrong.
- **EXR files that break it.** Floki reads output from a lot of renderers, and the ones
  I don't have access to are exactly the ones that expose bugs. A file that misbehaves
  is worth more to me than a patch for it.
- **Feature requests from other VFX/compositing TDs** — how your shop actually reviews
  frames is information I can't get any other way.
- **Build failures** on platforms, GPUs, or toolchains I don't run.

The automated suite is blind to a whole class of bug — see [What the test suite can't
see](#what-the-test-suite-cant-see) below for why an outside report earns its keep here.

### Filing a good bug report

Please include:

- What happened, and what you expected instead.
- Your OS, GPU, and Rust version (`rustc --version`).
- Steps to reproduce.
- The `.exr` file that triggered it, if you're able to share it — please make sure you
  have the right to. If you can't, `cargo run --release --no-default-features --bin inspect_exr -- <file.exr>` dumps the
  part / channel / compression layout, which is often enough to diagnose the problem.
- Log output. Set `RUST_LOG=floki=debug` before launching to get Floki's own traces
  without the wgpu and eframe noise.

## Building it locally

You don't need to be contributing to want a local build — for debugging a report, or
for your own fork.

1. Install Rust via [rustup](https://rustup.rs/).
2. `cargo run --release --no-default-features`. **Always use `--release`**: debug EXR
   parsing is painfully slow. `--no-default-features` builds the pure-Rust OCIO stub. A
   plain `cargo run` enables the default `system-ocio` feature and fails unless
   OpenColorIO is installed. CI's `Test & Lint` job builds the same stub:
   `cargo fmt --all -- --check`, then `cargo clippy --all-targets --no-default-features -- -D warnings`
   and `cargo test --all-targets --no-default-features`.
3. For color management, build with OCIO enabled — `cargo ocio-run` gives you the
   self-contained vendored build (needs cmake, make or ninja, python, and a C++ toolchain). See
   the [README](README.md#color-management-opencolorio) for the details.

On Windows, go through `scripts\run-windows.ps1` instead of calling cargo directly — it
imports `vcvars64` and puts the toolchain on `PATH`, without which the build dies on a
missing `cmake`. `scripts\run-windows.ps1 test` runs the full CI gate locally.

The architecture tour at the bottom of the [README](README.md#architecture) is the
fastest way into the codebase.

## What the test suite can't see

Worth knowing if you're forking, debugging, or wondering why a bug report is worth more
to me than a patch.

Floki's suite is GPU-free by design and runs on a plain CI runner, and the soak harness
auto-plays and never idles — so a whole class of bug is invisible to both: anything whose
trigger is *human timing*. The case that made this a rule was
[#236](https://github.com/byvfx/floki/issues/236), where pausing playback filed the whole
idle span as one frame time and poisoned the frame-time percentiles for the next 240
frames. It survived 360 passing tests and a dozen clean soak runs, because no automated
run ever sits still the way a person does.

So for anything touching playback, caching, or the viewer, **a real interactive session
is a merge gate here, not a formality.**
[TESTING.md](TESTING.md#what-the-suite-cant-see) has the rest: what the suite genuinely
can't reach, what a dogfooding pass looks like, and the two traps that bite when you're
measuring rather than looking.

This is the part I can't automate away, and it's exactly where an outside report earns
its keep: if you hit something ugly during real work, you ran a test I can't write.

## Forking

Floki is licensed under the AGPL-3.0-or-later, so fork it freely and build whatever you need on
top, as long as what you ship or host with it is AGPL too. If you
ship something interesting, I'd like to hear about it — open an issue and tell me.

## Credit

Contributions that landed before this policy are credited in the
[Acknowledgements](README.md#acknowledgements) section of the README, and that credit
stands.
