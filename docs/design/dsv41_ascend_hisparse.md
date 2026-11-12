# DSV4.1 Ascend HiSparse development branch

Pair this checkout with `zyz111222/vllm-ascend` branch
`decoder-kvoffload-dsv41`. See its `examples/decoder_kvoffload/README.md`
for setup, validation status and benchmark commands.

This Core change retains the Hot-first admission fix for the GLM C25 stall and
adds compressed physical-page geometry, shared-source output capacity and C1/C2
mirror addressing. The paired Ascend backend keeps its existing resolver ABI.
It is based on Core `24420b7a341af37a9bc3186e6fc6062512e0aa58`.

Twelve focused allocator regressions passed in preparation. The paired Ascend
branch has 22 passing DSV4.1 CPU checks. Device and full-model qualification are
pending; source-machine occupancy prevented NPU execution. AI assistance was
used. These branches are for review and validation, not a release claim.
