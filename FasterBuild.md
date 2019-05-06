Have a look [here](https://vfoley.xyz/rust-compile-speed-tips).

If you can, split the project in submodules, you will only compile the modules with actual code changes.

Use `cargo-check` - caveat: [bug with warnings](https://github.com/rust-lang/cargo/issues/3624#issuecomment-413217365).

About `sccache` [src](https://www.reddit.com/r/rust/comments/96pmn5/how_to_alleviate_the_pain_of_rust_compile_times/e44u94y/): `sccache` was written primarily to support CI, we use it in Firefox CI for caching C/C++ and Rust compilation and it's incredibly successful there. We run thousands of builds daily, with many of them running in parallel as developers land new changes, and we get a very high cache hit rate (it hovers around 99%) because most code changes don't touch the majority of the source that gets built. `sccache` works for local development, it just hasn't had a lot of work done to support that use case.
