# Aperio: SFTP

This adapter connects [Aperio](https://aperiocal.app) with an SFTP server, as a place where Aperio keeps its devices in step.

Aperio is a calendar, task and contact app that is built for the keyboard and the screen reader
first. Its core lives in [aperio-cal/aperio](https://github.com/aperio-cal/aperio), and each of its apps takes the
adapters it wants.

## What is in here

- `adapter-sftp`: the adapter, a plain Rust library on top of the core's traits.
- `adapter-sftp-plugin`: the same as an Aperio plugin, with its manifest `plugin.json`.

## Build it

```sh
cargo test
```

Cargo fetches the core's crates from its repository. To try a change of the core together with
one here, name your checkout of it for one run:

```sh
cargo test --config 'patch."https://github.com/aperio-cal/aperio".cal-core.path="../aperio/crates/cal-core"'
```

`tests/aperio.rs` in the plugin runs what Aperio asks of every adapter.

## In an app

An app names the plugin with a tag of this repository and links it in:

```toml
adapter-sftp-plugin = { git = "https://github.com/aperio-cal/sftp", tag = "v0.3.1" }
```

```rust
manager.register_linked(adapter_sftp_plugin::linked())?;
```

Issues belong to [the core's repository](https://github.com/aperio-cal/aperio/issues), and
[how to contribute](https://aperiocal.app/developers/contributing/) is written there too.

## Licence

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you like.
