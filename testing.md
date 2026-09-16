# Testing

Phase 0: run Bash syntax checks and `python3 -m unittest discover -s tests/unit -v`. Safety tests exercise clean-path containment and verify source files survive. Run the inventory collector without elevation and inspect its output. `build.sh --check` is expected to fail until build prerequisites and a vendored profile exist.

Phase 1 requires ShellCheck, a clean Arch reference build, artifacts and successful BIOS/UEFI QEMU boots. No ISO or VM result exists yet.

Later phases require multi-disk installer safety, disconnected-network/download/signature failures, installed boot, hardware selection fixtures, first-login behavior and physical audio/network/suspend tests. See the full handoff test matrix. Never convert untested into supported.
