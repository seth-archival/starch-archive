# Architecture

See the [current system overview](docs/system-overview.md) and
[installation architecture](docs/decisions.md).

Build tooling stages the Archiso profile, Calamares, and local integration
packages into a fresh `build/work/run-*` directory. ISO artifacts go to
`starch-out/run-*`; generated files stay outside source directories.
