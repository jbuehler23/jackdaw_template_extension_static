# jackdaw-template-extension-static

A [cargo-generate](https://cargo-generate.github.io/cargo-generate/)
template for creating a
[jackdaw](https://github.com/jbuehler23/jackdaw) extension crate
using the **static-embed** pattern: the extension builds as a
regular rlib, consumers depend on it as a plain Rust library, and
everything links statically into the editor binary at compile
time. No dylibs, no cdylibs, no FFI, no rustc-wrapper, no
platform-specific link failures.

## Usage

Via Bevy CLI (preferred):

```sh
bevy new my_ext -t https://github.com/jbuehler23/jackdaw_template_extension_static
```

Via cargo-generate directly:

```sh
cargo generate --git https://github.com/jbuehler23/jackdaw_template_extension_static --name my_ext
```

The scaffolded crate exposes a public `MyExt` struct (renamed to
match your project) that implements `JackdawExtension`, plus a
thin `src/main.rs` launcher so `cargo run` spins up a jackdaw
editor with only this extension registered.

## Consuming from another project

Depend on the scaffolded crate and wire it in:

```toml
[dependencies]
my_ext = { path = "../my_ext" }
```

```rust
use jackdaw::prelude::*;

App::new()
    .add_plugins(DefaultPlugins)
    .add_plugins(
        EditorPlugin::new()
            .with_extension("my_ext", || Box::new(my_ext::MyExt))
            .build(),
    )
    .run();
```

## Why static instead of dylib?

The older cdylib-based
[`jackdaw_template_extension`](https://github.com/jbuehler23/jackdaw_template_extension)
produces a drop-in `.so` / `.dylib` / `.dll` that the editor
dlopens at runtime — great for distributing extensions to other
jackdaw users without recompiling the editor. But the cdylib/FFI
path is **currently unstable on Windows**: the editor's SDK proxy
dylib hits MSVC's 65,535 export cap (LNK1189), and the scaffolded
project build hits link-path escaping issues (LNK1181). Both are
non-trivial to fix and may remain flaky as Bevy grows.

The static template is Windows-clean. Trade-off: consumers have
to rebuild their editor binary to pick up a new version of the
extension. For in-team extensions that's fine. For widely
redistributed extensions, you may still want the dylib path once
it stabilises.

## License

Dual-licensed under MIT and Apache-2.0 to match jackdaw's own
licensing. Scaffolded extensions are yours — pick any license you
like.
