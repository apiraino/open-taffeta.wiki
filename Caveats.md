`rocket` requires the rust `nightly` compiler (which is in flux by definition) and that gets a bit on the nerves to the
`diesel` crate, so you may want to pin a working combo of a nightly version + `diesel` crate and carefully evaluate
upgrades.

Ensure using a nightly version that goes along with Rocket: check the [Travis CI config
file](https://github.com/SergioBenitez/Rocket/blob/master/.travis.yml).

For support on Rocket ensure to check the log of the [IRC #rocket channel](https://mozilla.logbot.info/rocket).

Q: *There's a warning when I derive Queryable (or other), but my code compiles*
```
5 | derive ( Debug , Clone , Copy , QueryId , Default ) ] pub struct $ column_name
  |                                 ^^^^^^^ names from parent modules are not accessible without an explicit import
```
A: Yeah, we know (see [this
issue](https://github.com/rust-lang/rust/issues/50504#issuecomment-409609119)),
nothing you can do atm, just ignore it or mute with:
```
RUSTFLAGS="-Aproc-macro-derive-resolution-fallback"
```
or better:
``` rust
#[allow(proc_macro_derive_resolution_fallback)]
```

Q: I want to test Rust 2018 preview, break all the things!

A: Sure, why not. Apply [these changes](https://www.ncameron.org/blog/how-to-help-test-the-2018-edition/) and run `cargo
run`. If it won't compile, try using [cargo
fix](https://rust-lang-nursery.github.io/edition-guide/editions/transitioning.html) to (hopefully) automagically fix
your code.
