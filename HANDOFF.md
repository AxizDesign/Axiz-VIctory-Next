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

## Measured checks

- On Windows 11 and RTX 5070 Ti Laptop (driver 621.14), the unmodified
  GPU and loader baseline passed 487 tests, with two indirect-dispatch
  fixture failures and 36 ignored. The imported fixtures exercise exact
  budget exhaustion and assert both charging policies. Both tests pass
  with the default policy and with `VICTORY_INDIRECT_REST=1`.
- Nine warmed, alternating `victory.exe --version` launches measured
  16.043 ms reference and 16.296 ms candidate median. This measures CLI
  process startup. The ranges overlapped.
- In the existing generated texture hash fixture, three alternating
  runs of 12 lists sampling 48 textures of 4 MiB took 31.646 ms
  reference and 31.411 ms candidate median for the deduplicated hashes.
  Both ran 48 hashes. This is a
  CPU performance control for an inherited optimization.
- No title was launched. Gameplay stability, rendering under sustained
  streaming pressure, FPS and the old GPU hang remain unverified here.

## Diagnostic build

The diagnostics executable is under
`C:\Games\GTA6\Axiz-VIctory-NVIDIA-Reference\diagnostics\diag`.
The typeless UAV fixture passed in Release and in diagnostics with DRED
enabled. Enabling the D3D12 debug layer caused the diagnostic fixture
to stop during host-device initialization on this Windows setup, both
with and without GPU-based validation. Full GBV coverage is unresolved.
The runtime leaves the requested validation settings in place.

## Validated Release

The full Release workspace pass on the RTX 5070 Ti Laptop completed with
1113 passed, 0 failed, and 48 ignored. Focused diagnostics checks are listed above.
The local Release and PDB are archived under C:/Games/GTA6/Axiz-VIctory-Next/target/validated/nvidia-rc1.
Executable SHA-256 is 78F99097DC938B65D900D9890EDE7AB2E7D2272AA7180EE7FFDEBFBD5959E3DD.

## Write-watch follow-up

The supplied NVIDIA run reported 4,235 and 6,015 ms frames, zero
pipelines being made, and 1,192 and 1,473 ms in submission write-watch
work. Descriptor synchronization spent another reported 1,113 and
1,303 ms in its full phase. The workers can overlap, so these counters
must not be added to reconstruct wall time. The 6,015 ms frame had
5,602 ms with no runtime commands queued on the GPU.

The Belobug range coverage index (`c83e54c8`) preserves the rule that a
refresh can reuse a single covering kernel query. It leaves write tracking,
descriptor mirroring and journal timestamps in place. A generated lookup
workload with 480 intervals and 9,200 lookups per round had matching
checksums. Across five paired runs of 240 rounds the median changed from
423.705 to 16.349 ms. That measures CPU journal lookup only. The existing
mixed-memory refresh workload went from 14.06 to 13.71 ms per synthetic
frame across two runs each, too small a sample to establish a runtime
speedup. RTX Release GPU tests passed 457, with zero failed and 36 ignored.

Enable `VICTORY_WRITE_WATCH_PROFILE=1` in a fresh process to add kernel
call counts, failures, scanned bytes, dirty pages and range-lock time
to the regular Release frame log. `VICTORY_LOG_FILE` persists that log
outside the repository. The timings sum across threads and can overlap.
Neither synthetic fixture reproduced the reported multi-second stalls.
Capture another slow interval before changing page protection or heap
synchronization behavior.

Local archive: C:/Games/GTA6/Axiz-VIctory-Next/target/validated/nvidia-write-watch-rc2. Executable SHA-256: 27379CBEC9CDE83A71CB8DC9C1F875E202B866D2E6663CFBF4A5FC8743B784F5.

## Scoped ownership for write-watch batches

The follow-up slow capture reported 6.90–8.17 s frames with no PSOs
being made. Successful GetWriteWatch calls accounted for 0.39–2.55 s
per frame across threads. Refused calls accounted for less than 1 ms.
Ranges requested per frame covered 1,813–1,962 MiB, with 3,609–4,580
dirty 4 KiB pages returned. Acquiring range ownership took up to 1.82 s
summed across threads. Frame, worker and kernel timings may overlap.

Bulk queries now claim only the page spans their Windows calls can
reset. Overlapping queries still wait for the dirty pages to be
published to the journal. Bulk queries still serialize the journal's
ahead snapshot. The new regression verifies that overlapping readers
wait while a query in a gap can complete. The Release NVIDIA GPU suite
passed 458 with zero failures and 36 ignored.

The existing synthetic mixed-memory refresh test used six alternating
pairs. The median was 14.19 ms with the global claim and 14.25 ms
with scoped claims. The fixture does not reproduce the reported
multi-second stalls. Scoped claims are on for this candidate. Set
`VICTORY_WRITE_WATCH_SCOPED=0` for the old lock scope in a fresh process.
The kernel query itself is unchanged. The remaining render-side gap
before GPU submission also needs attribution.

Local archive: C:/Games/GTA6/Axiz-VIctory-Next/target/validated/nvidia-watch-ranges-rc3. Executable SHA-256: ABA853C36E4B496871CD2CB2AC72468B14C59EEFC9E6DD1BCBC29E373D1A2572.

## Avoid scanning sparse gaps in write-watch batches

The earlier profile recorded roughly 1.8–1.9 GiB queried per slow frame.
Ahead planning now groups ranges only if requested pages cover at least
one eighth of the span, counting overlapping requests once. Separate
ranges still get their normal resetting query in the fallback pass.
Set `VICTORY_WRITE_WATCH_DENSE=0` in a fresh process to compare with
the former gap policy.

On Windows, a generated 256 MiB reservation with one changed 64 KiB-range
per 4 MiB took 0.191 ms when queried as one span and 0.020–0.021 ms when
queried as separate ranges. Dirty-page counts matched after warm-up.
With four alternating pairs of the existing mixed-memory refresh fixture,
the medians were 14.245 ms before and 12.730 ms after. This is the refresh
phase only. The Release GPU suite on NVIDIA passed 459 with zero failures
and 36 ignored. Separately, all 50 watch tests passed in fallback mode.

The prior RC3 remains archived. The local launcher writes subsequent
performance logs to `%TEMP%\axiz-nvidia-current.log` unless overridden.
The latest user's run did not leave a matching fresh profile, so the
effect on the reported 0.1 FPS and the pre-submission stall is still open.

Local archive: C:/Games/GTA6/Axiz-VIctory-Next/target/validated/nvidia-watch-density-rc4. SHA-256: 0A7411E1A3B18A8675C0C08F98293FD60921C217E5AD1E8E00E9068B43FE1D19.
