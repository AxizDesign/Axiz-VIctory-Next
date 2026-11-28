# VIctory-NVIDIA integration handoff

The complete attached VIctory-NVIDIA tree has 291 files, matching
`a4d05e7fd0af904130809c334a6008d62c24db6a` after normalizing line endings.
The archive SHA-256 is
`F7D7957F89653D7B76650BE4C3D9684ECF341EFBA77EA1BBF41EC13CC1797B80`.
[Source snapshot](https://github.com/trustno1-coder/VIctory-NVIDIA/tree/a4d05e7fd0af904130809c334a6008d62c24db6a)

The pre-integration Release is preserved under
`C:\Games\GTA6\Axiz-VIctory-NVIDIA-Reference\validated\a4d05e7f`.
Its executable SHA-256 is
`649E2EBB1A51EFD8A4E6CB0D2A0602D6F0D4C69B475075DE04672213BD16D1FD`.
The prior Cool Fox candidate is still on the repository's `main` branch
and archived locally as `coolfox-rc1`. The original Axiz repository was
left in place.

The public branch omits the non-GPL BCPack binary and the inherited
GPL-2.0-only CPU decoder and dependent optional write-site patcher
throughout its Git history. Remaining history and authors are preserved
where possible. Commit IDs differ after history filtering. A locally
authorized BCPack table is an explicit compile-time input.

```powershell
$env:VICTORY_BCPACK_TABLES = 'C:\path\outside\the\checkout\bcpack-tables.bin'
$env:VICTORY_ADAPTER = 'NVIDIA'
cargo build --release --locked -p victory
cargo test --release --locked --workspace --no-fail-fast -- --test-threads=1
cargo build --profile diag --locked -p victory --features diagnostics
cargo xtask policy
```

Use the Series X profile for the native-resolution comparison. The candidate
`play` and batch defaults no longer select the lower resolution, a lighting
stand-in, or a preset that skips two passes. The separate local launcher in
the original Axiz checkout retains its existing Series S arguments.
The donor source's optional SDK and mod integrations were not activated.

See [integration ledger](INTEGRATION.md) for ports, inherited subsystems,
and deferred work.
