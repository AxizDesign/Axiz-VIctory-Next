# Axiz-VIctory-Next integration handoff

## Foundation and local builds

The mandatory foundation is the complete Cool Fox archive at
`42b95b990f2dd05c34cf174f35b81df07a714cd7`, matching
[DoubleGhosty's Cool Fox Git snapshot](https://github.com/DoubleGhosty/cool_fox/tree/42b95b990f2dd05c34cf174f35b81df07a714cd7).
The unmodified archive built in Release with pinned dependencies.
The reference executable is in
`C:\Games\GTA6\Axiz-VIctory-Next-Reference\build\release\victory.exe`.
SHA-256 is `772715C6AA3DD291C866B8A67BC08BDDF0A805BD7F84B5D8D52EF09783A52DF1`.
The existing Axiz-VIctory checkout and its stability executables are separate.

The public history preserves the Cool Fox commit graph and author metadata
where possible. It omits the non-GPL BCPack table and inherited GPL-2.0-only
decoder paths, so published Git IDs after those files first appeared differ
from the original source IDs. The authorized BCPack input stays local and
is supplied at compile time. GPL-3.0-or-later applies to project source.
The [asset policy](docs/asset-policy.md) describes the boundary.

```powershell
$env:VICTORY_BCPACK_TABLES = 'C:\path\outside\the\checkout\bcpack-tables.bin'
$env:VICTORY_D3D12_NVIDIA = '1'
cargo build --release --locked -p victory
cargo test --release --locked --workspace --no-fail-fast -- --test-threads=1
cargo build --profile diag --locked -p victory --features diagnostics
cargo xtask policy
```

The BCPack input is required for full builds and tests. Hosted CI runs the
public-source suite. Run the full suite locally with that input.

## Integration ledger

| Subsystem | Source | Decision | Validation |
| --- | --- | --- | --- |
| Runtime, renderer, HLE, streaming, queues, PSOs, launch configuration | Cool Fox `42b95b99` | Full foundation, including per-heap staging, allocation backoff, lean remapping, pipeline worker recovery and texture residency | Reference Release and workspace suite |
| Pipeline book and shutdown | Belobug `1438f09ddaaf558d81d373a36aec8d07cb67cb63`, Yoshi-233 | Direct import of append retry, serialized writeback and orderly shutdown flush | Pipeline book retry tests |
| DXGI queries and residency decisions | Belobug `0e301a9c84bae3fc0b6eaea1faf4e446ecb87855`, IronMan, plus Axiz `45049c1b` | Integrated independent segment sampling. Cool Fox budget policy remains in place. Local pressure still works if the shared query fails. | NVIDIA device, pool and residency tests |
| Host sampler heap | Belobug `dd67ae73681ce552a1c71c809553e1a25b6b854c`, ESAT | Imported hardware-sized sampler heap and null sentinel | GPU descriptor suite |
| Texture prelude, descriptor part sync, pinned constant buffers and raw CBVs | Belobug `5d6bd841`, `4ad85270`, `86dc1097`, `3920dc26` | Deferred. Prelude and descriptor parts conflict with Cool Fox upload and journal ownership. In-place constants and CBVs need NVIDIA output and lifetime coverage. | No activation |
| Ambient and upscaling experiments | Belobug, LNX, fxceless, Vilocity | Existing Cool Fox implementations kept as opt-in where applicable. Donor substitutes and AMD-only paths excluded from the NVIDIA candidate. | Series X and no launch-time lighting substitute in the generic launcher |
| Console CPU compatibility | Vertex `4c687ec71cf2bbbe6b44463b5b0f88a46175c395`, proneonn | Imported the full manual-derived Zen instruction emulator. Removed XCL decoder and the experimental write-site patcher that depended on it. | Generated opcode and native CPU fixtures |
| Failed readback | Vertex `25308e60`, reddxd-byte lineage | Imported guard preventing a failed post-removal fetch from merging data. | Fence and GPU readback tests |
| DirectStorage ownership and write-watch variants | Vertex `8b2d0630`, `7985cbf8` | Deferred. Cool Fox already retains and revisits page lists with its own scheduler. Submission snapshots need a separate integration test for racing remaps and later frees. | Existing Cool Fox DirectStorage fixtures |
| Shader LDS and binding | LNX `7c6c806e` (VItoriaBr lineage), archive `c04e6159` | Imported LDS out-of-range handling. Repeated PSO binding is already tracked by address in Cool Fox. Native DXR replacement and precision experiments deferred. | LDS and shader GPU fixtures |
| Buffer comparisons | fxceless `81d54b06f728ade90e450acb67e8c2e0735b024d`, PiloteCode lineage, archive `9a9091d1` | Imported the first-slice underflow fix and its assertions. Adapted the fixture to the retained D3D12 host. | Generated unaligned 48 MiB comparison |
| Dispatch and ray-tracing branches | fxceless `9a9091d1`, `3461f52f` | Deferred the BVH path, GPU detile, and shared constants imports. They need their own NVIDIA ordering and output comparisons. Archived diagnostic captures were not imported. | No activation |
| Resource retirement | Vilocity native `4315c7728089cb522c8c858dcbba3ae1d907098f`, voidopcode, archive `c5db8684` | Imported per-worker batches, retaining original fence stamps and flush at end of recording. Demand compute wait already exists. Excluded GPL-2.0-only compat engine and proprietary SDK integrations. | Batch and recording tests |
| Sampler translation and test lifetimes | Upstream VIctory `94c1ead4`, `e62dce48` | Imported anisotropic point-mip handling and descriptor fixture lifetime correction. Null CBVs, unaligned PSO stream reads and typed UAV capability checks are already in Cool Fox. | Sampler and descriptor tests |
| Axiz queue, shaders, NVIDIA and diagnostics | Axiz `419adcd2`, `6eeafef8`, `85463586`, `a9dc520c`, FictionHub `787c7b43` | Imported bounded backlog selection, signed packed dot lowering, explicit adapter selection, full opt-in validation and first-uncompleted DRED reporting. Equivalent fence completion and lean mapping already exist in Cool Fox. | Queue ordering, NVIDIA shader tests, fence and breadcrumb fixtures |
| Axiz texture tiling, speculative PSO and experiments | Axiz `29f1d5b4`, `f56b50f9`, `382b5524`, `de0e649d`, `5d7cacd6` | Deferred layout and optional PSO changes where representations differ. Cool Fox's own lean remap and Windows allocator remain. The bounded queue is retained independently. | Previous Axiz Release available for comparison |

Donor license and provenance pins:
[Belobug](https://github.com/Belobug/VIctory-Belobug-AMD/tree/4eb6cfdf9e61cb112f1f811344ec0dd309eddd6c),
[Vertex](https://github.com/proneonn/Vertex/tree/33f26c4e),
[LNX](https://github.com/Linox-IDK/LNX-victory/tree/c04e6159c1452a24afa73e205a52b31bf0e9d24a),
[fxceless](https://github.com/fxceless/victory-fork/tree/9a9091d180f044726463d3db819808086daeebae),
[Vilocity native](https://github.com/voidopcode/vilocity/tree/c5db868475b94b638572d3e309a0ff7ee772b350/native),
[upstream VIctory](https://github.com/Marvisak/VIctory), and
[prior Axiz branch](https://github.com/AxizDesign/Axiz-VIctory/tree/codex/cpu-streaming).
All imported components use GPL-3.0-or-later. The Vilocity compat component
declares GPL-2.0-only and was excluded.

## Candidate checkpoint

Release executable: C:\Games\GTA6\Axiz-VIctory-Next\target\validated\coolfox-rc1\victory.exe.
SHA-256: 20F98BE75E5C51700758DFB3E1820B35B8CE25C798BC10ECB8AA21A0070EB074.
The unmodified reference passed 1,047 tests with 50 ignored and zero failures.
The candidate passed focused tests for queue order, retirement batching,
sampler limits and filtering, pipeline book retries, DRED formatting,
device-removal fence handling, and the 48 MiB comparison.
The generated 20 MiB GPU-local upload, writes and readback fixture passed
for both builds. The candidate CPU decoder passed 25 focused tests.
Full NVIDIA regression and the separate diagnostics build were started.
Read candidate-regression.log and candidate-diagnostic.log in the local
reference directory for their final status. No title or gameplay ran.
Continue with full validation, then the deferred submission-prelude and
DirectStorage ownership integrations with generated equivalence fixtures.
