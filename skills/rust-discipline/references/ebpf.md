# Rust eBPF with Aya

Choose a hook from a decision the kernel can actually make. XDP sees frames
before the normal network stack. TC ingress has an skb and packet access
helpers. Socket lookup sees a local transport tuple during listener selection.
TLS identities, HTTP methods and signed grant outcomes belong to the service.
Trace a representative request from the receiving interface through the
listener and application decision before choosing a hook.

## Build and load

Keep the user-space Aya loader on the host target and the small kernel program
on its BPF target. Select the byte order for the target. Pin the Aya crates,
Rust toolchain and BPF linker used to produce the ELF. For a build that compiles
core, install the matching nightly rust-src component. Record the ELF digest
and program section so the test loads the artifact that will be shipped.
Consult the [Aya build guide](https://aya-rs.dev/book/start/development).

Prefer typed context helpers and map APIs that satisfy the consumer's Rust
policy. Check offsets, packet ends and alignment for every read. Test short
headers, fragments and encapsulation when parsing packets. Specify the width,
layout, padding and byte order on both sides of each map boundary. Bound map
cardinality and work per invocation. Decide how lookup misses, map exhaustion,
stale entries and counter overflow affect the packet verdict.

Load with the target guest kernel to exercise its verifier. Capture the verifier
diagnostic on rejection. Check kernel configuration, supported hook, interface
or namespace, effective capabilities and whether the guest permits the BPF
syscall. The VM host and a confined process in the VM can have different rights.
Keep those checks associated with the guest boot ID and kernel release.

## Attach and exercise

Scope attachment to the intended service and specify the verdict for unrelated
traffic. Keep the link owned for its entire operating lifetime. Test attach
conflict, partial startup failure, shutdown and restart with an existing
attachment. When pinning an object, record who removes it and what happens if
the loader crashes. Publish a policy generation atomically where multiple keys
must agree. Include removal, reload, expiry and clock changes in parity tests.

Drive matching and nonmatching traffic across the actual hook. Verify the
client outcome and the application's independently observed outcome. Include
another port or service on the interface. Check counters or events against
known traffic and distinguish packets, connection attempts and requests.
Account for per-CPU aggregation, retries and lost events when relevant.
Detach the owned link and repeat the control case. A host parser unit test,
verifier acceptance, attachment and observed traffic each establish a
different property. Record the last stage reached on failure.

## Measure the application outcome

For a TLS service, establish the configured rate ceiling from operation weights
and source/global budgets. Count completed, authorized operations over elapsed
wall time. Record refusals, errors and tail latency alongside success. Compare
the same build with attachment off and on, using the same peers, quota state,
signer, storage, CPU allocation, connection reuse and offered load. Run clean
traffic and a repeatable mixture of legitimate and refused traffic separately.
Warm up, alternate runs and retain per-run counts and durations. Correlate any
gain with work avoided at the listener or application. For an observer, repeat
with observation disabled to measure its cost.
