# Tepuy Pages

Tepuy's web pages. `AGENTS.md` has the project instructions.

## Back up and restore

Planning's daily encrypted backup copies the Git-ignored files that `.backup-paths` lists: Factory's local config, `.factory.toml`. On a new Mac, clone this repo to its checkout path in Planning's `projects.toml`, then put the files back by running this from the Planning checkout:

```sh
cargo run --locked --manifest-path dashboard/Cargo.toml -- restore projects.toml tepuy-pages --apply
```

Run it without `--apply` first to see what it would copy. When a new ignored file can't be regenerated, add it to `.backup-paths`.
