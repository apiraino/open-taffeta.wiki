[Rocket](https://rocket.rs/) uses the [latest Rust nightly compiler](https://github.com/SergioBenitez/Rocket/blob/master/.travis.yml) (which is in flux by definition) and that occasionally gets a bit on the nerves to other crates, so you may want to pin a working combo of a nightly version carefully evaluate upgrades.

I'm pinning down a [working known Rust nightly version](https://github.com/apiraino/open-taffeta/blob/master/.travis.yml) and change it *only* when I'm sure.

For support on Rocket ensure to check the log of the [IRC #rocket channel](https://mozilla.logbot.info/rocket).

### Q: *There's a warning when I derive Queryable (or other), but my code compiles*
```
5 | derive ( Debug , Clone , Copy , QueryId , Default ) ] pub struct $ column_name
  |                                 ^^^^^^^ names from parent modules are not accessible without an explicit import
```
#### A: Yeah, we know (see [this issue](https://github.com/rust-lang/rust/issues/50504#issuecomment-409609119))
Nothing you can do atm, just ignore it or mute with:
```
RUSTFLAGS="-Aproc-macro-derive-resolution-fallback"
```
or better:
``` rust
#[allow(proc_macro_derive_resolution_fallback)]
```

### Q: I want to test Rust 2018 preview, break all the things!

#### A: Sure, why not.
Apply [these changes](https://www.ncameron.org/blog/how-to-help-test-the-2018-edition/) and run `cargo run`. If it won't
compile, try using [cargo fix](https://rust-lang-nursery.github.io/edition-guide/editions/transitioning.html) to
(hopefully) automagically fix your code.

As of latest nightly/stable (1.30 / 1.29) there should be [no more need to explicitate](https://github.com/apiraino/open-taffeta/commit/75b72562739c396f08de72016be2bf50a14f7911) 2018 edition.

### Q: Why can't I compile anymore the `frank_jwt = "3.0.2"` crate?!
``` bash
$ cargo build
...
error: failed to run custom build command for `openssl v0.9.24`
...
```

#### A: There were some backward-breaking changes in the `openssl-sys` crate
Temporarily use a patched version, wait for [this](https://github.com/GildedHonour/frank_jwt/issues/45) to be merged, then update to the fixed `frank_jwt` package.
``` git
-frank_jwt = "3.0.2"
+# workaround for https://github.com/GildedHonour/frank_jwt/issues/45
+frank_jwt = { git = "https://github.com/koala-kalda/frank_jwt", rev = "79f145469cf5f5b17e1e1f9d707bae182f3e02b0" }
```

### Q: why oh why this error?!?!
``` bash
jman@valkyrie:~/Projects/rust/open-taffeta$ cargo_check
   ...
   Compiling rocket v0.3.17
error[E0658]: The attribute `catch` is currently unknown to the compiler and may have meaning added to it in the future (see issue #29642)
   --> /home/jman/.cargo/registry/src/github.com-1ecc6299db9ec823/rocket-0.3.17/src/http/status.rs:174:7
    |
174 |     #[catch(500)]
    |       ^^^^^
    |
    = help: add #![feature(custom_attribute)] to the crate attributes to enable
```
#### A: Sorry, no idea :-(

### Q: Edition 2018: `rocket_contrib` diesel procedural macro re-exports.
#### A: not ready for prime time (as of December 2018)

### Q: Compiling fails with error: unrecognized command line option ‘-m64’

full error:

``` bash
arm-linux-gnueabihf-gcc: error: unrecognized command line option ‘-m64’
thread 'main' panicked at 'execution failed', /home/jman/.cargo/registry/src/github.com-1ecc6299db9ec823/ring-0.13.5/build.rs:645:9
note: Run with `RUST_BACKTRACE=1` environment variable to display a backtrace.
```

#### A: Dude, unset `$CC` before compiling open-taffeta
