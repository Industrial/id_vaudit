# id_vaudit

`vaudit`: auditd's log summarised for STIG evidence. Written in
[Voltaic](https://github.com/Industrial/voltaic) on
[id_effect](https://github.com/Industrial/id_effect).

It reads auditd's log incrementally, summarises it per rule key and per day, and
exports the result as node_exporter textfile metrics and a bounded evidence store.
`vaudit --help` lists the commands and options.

## Install

```nix
inputs.id_vaudit.url = "github:Industrial/id_vaudit/v0.1.0";
# then inputs.id_vaudit.packages.${system}.default, or overlays.default (pkgs.id_vaudit)
```

or `cargo install id_vaudit` (the binary is `vaudit`). Extracted with its history from
[nixos-dotfiles](https://github.com/Industrial/nixos-dotfiles) `rust/tools/vaudit`, whose
`features/security/vaudit` runs it (runbook: `docs/runbooks/vaudit.md` there).

## License

MIT
