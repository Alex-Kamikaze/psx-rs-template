# psx-rs-template

Simple template for Cargo Generate to create a new application for PS1 using [psx-sdk-rs](https://github.com/ayrtonm/psx-sdk-rs/tree/main)

# Usage
If you don't have them already, install [cargo-generate](https://github.com/cargo-generate/cargo-generate) and [cargo-psx](https://crates.io/crates/cargo-psx/0.1.4):
```
cargo install cargo-generate
cargo install cargo-psx
```

Then generate a project using this template:
```
cargo generate --git https://github.com/Alex-Kamikaze/psx-rs-template
```

## Using emulators
By default, you can choose between Mednafen and PCSX-Reloaded, both of which has a first-class support for running application within cargo-psx. You can choose preffered option by selecting it at the project generation, or use None to bypass it.

When you wanna run your project, you can just type __cargo psx run__, and the selected emulator will run your application

## No emulators
When 'None' option is chosen, you cannot run your app by cargo psx, instead you wanna build your app by typing __cargo psx build__, and then launch it with whatever emulator you like (for example, [Duckstation](https://duckstation.org/))

## License
Licensed under either of

 - Apache License, Version 2.0
   ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
 - MIT license
   ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.

## Contribution
Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall
be dual licensed as above, without any additional terms or conditions.