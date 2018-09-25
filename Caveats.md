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
