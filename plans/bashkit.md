# Bashkit as an execution backend for Cloudflare OS: feasibility

*Companion in spirit to `plans/pi-impl.md`, but earlier in the pipeline: this is a feasibility
study, not an implementation guide. Every platform claim below was verified by running the code
in `workerd` (via `wrangler dev`) on 2026-08-05; the harness is reproduced in §7.*

**Bashkit**: <https://github.com/everruns/bashkit> — a sandboxed bash interpreter written in Rust
(virtual filesystem, no process spawning, no host syscalls), shipped as a Rust crate, a napi
module, a Python package, and `@everruns/bashkit-wasm` (`wasm32-unknown-unknown`,
single-threaded, no `SharedArrayBuffer`/COOP/COEP).

---

## 1. Premise correction: Cloudflare OS does not use just-bash

The premise of this study was that Cloudflare OS already embeds `just-bash`, so swapping in a
different bash implementation would be a drop-in exercise. It does not.

There is no bash, no shell, and no `just-bash` anywhere in the tree: no dependency in any
`package.json`, no entry in `pnpm-lock.yaml`, and the only matches for "bash" in the repo are
` ```bash ` fences in gatekeeper READMEs. There is also no filesystem abstraction to back — the
agent's `readFile`/`writeFile`/`editFile` tools operate on **Yjs documents**
(`ydoc.getMap<Y.Text>(rootName)`), not a filesystem, and code execution is JavaScript.

So the honest framing is: **bashkit cannot be a "backend for" Cloudflare OS, because there is no
bash layer to back.** The real question is whether adding a bash-and-VFS capability buys
Cloudflare OS anything it does not already have. §5 answers that. §3 and §4 establish what is
technically possible, which turns out to be more than expected.

### What exists today

| Concern | Today's mechanism |
|---|---|
| Agent "code mode" | `executeCode` tool → `OverseerDurableObject.executeCodeMode()` loads a **Dynamic Worker** (`env.LOADER.load`) whose `modules` are `harness.js` + the agent's JS, with `globalOutbound: null` |
| Gadget execution | `loadGadgetWorker()` → `env.LOADER.get(...)`, `modules` built from every `.js` file in the gadget's Y.Doc root |
| Files | `Y.Text` entries in a `Y.Doc` map, one root per workpiece; edits replay as Yjs updates so they can be proposed, previewed, and accepted |
| Reaching the outside world | Never directly. `globalOutbound: null`; capability RPC stubs (gatekeepers, AI models, agent spawner) are injected as `env` bindings |
| Security | Gatekeepers authorize each call and record an `ObservationDescription`; observers gate sharing (`docs/observers.md`) |

Everything below is measured against that architecture.

---

## 2. What ships in `@everruns/bashkit-wasm`

Feature surface (from `knowledge/runtimes/browser-package.md`): full bash syntax, the text-tool
builtins (`grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, `tr`, `find`, `jq`, …), a virtual
filesystem, resource limits, and JS custom builtins (sync **and async**).

Intentionally absent: `http_client` (`curl`/`wget`), `ssh`, `sqlite`, embedded `python`,
`realfs`, native interop. Reaching the network is expected to happen through a host-supplied
custom builtin — which is exactly the Cloudflare OS binding model.

Public API is small: `new Bash(options)`, `execute()` / `executeSync()`, `reset()`, and a
`fs` handle (`readFile`/`writeFile`/`appendFile`/`exists`/`mkdir`/`remove`/`ls`). §6 lists what
the wasm bindings do **not** expose that this integration would need.

---

## 3. Verified platform findings

All numbers from `wrangler 4.119.0` / `workerd`, local dev, x86-64 Linux container. Times are
wall-clock inside the Worker.

### 3.1 Runtime WebAssembly compilation is blocked — this is the constraint that shapes everything

```
{"syncCompile":"ERR: WebAssembly.Module(): Wasm code generation disallowed by embedder",
 "asyncCompile":"ERR: WebAssembly.instantiate(): Wasm code generation disallowed by embedder"}
```

A Worker cannot turn bytes into a `WebAssembly.Module` at runtime, no matter where the bytes came
from. Naively, that means the bashkit wasm must be a statically bundled module in
`workshop-backend`, and can never enter a Dynamic Worker — which would kill options B and C
outright. That turns out to be wrong, because of 3.2.

### 3.2 The Worker Loader accepts a `wasm` module type (undocumented)

The [API reference](https://developers.cloudflare.com/dynamic-workers/api-reference/#modules)
documents `js`, `cjs`, `py`, `text`, `data`, and `json`. It does not document `wasm`. `wasm`
nevertheless works, and is the only thing that works:

```js
modules: {
  "m.wasm": { data: bytes },   // → "Argument 0 must be a WebAssembly.Module"
  "m.wasm": { wasm: bytes },   // → works; the guest imports a real WebAssembly.Module
}
```

The host passes an `ArrayBuffer`; `workerd` compiles it and the Dynamic Worker's
`import m from "m.wasm"` receives a `WebAssembly.Module`. This is the load-bearing finding of
this study: **bashkit can run inside the same Dynamic Worker isolation Cloudflare OS already uses
for `executeCode` and for gadgets.** It is also the largest single risk (§6.3), because it is
undocumented.

### 3.3 Bashkit runs in a Worker, end to end

Static import into `workshop-backend`-style Worker (`import wasmModule from "./bashkit_wasm_bg.wasm"`):

```json
{"execMs": 84, "initMs": 0,
 "stdout": "rows: 3\nsum: 6\n[2,4,6]\nloop 1\nloop 2\nloop 3\n/home/user/sub/f.txt:hi\n",
 "exit": 0, "customBuiltin": "GATEKEEPER SAYS: HELLO WORLD"}
```

That script exercised `cd`, `wc`, command substitution, `awk -F,`, a `jq` pipeline, a `for` loop,
`mkdir -p`, output redirection, `grep -r`, and an **async** JS custom builtin behind a pipe. No
polyfills, no `nodejs_compat`, no compatibility flags.

### 3.4 Bashkit runs inside a Dynamic Worker, with a gatekeeper-style RPC binding

Injecting the wasm via `{wasm}` into `env.LOADER`, with a `WorkerEntrypoint` handed to the guest
as `env.GITHUB`, and a bash builtin that calls it:

```js
const b = new Bash({ customBuiltins: {
  "gh-issues": async (ctx) => await env.GITHUB.listIssues(ctx.argv[0]),
}});
await b.execute(`gh-issues everruns/bashkit | jq -r '.[] | "#\\(.n) \\(.title)"' | sort`);
```

Timings across 5 requests through `LOADER.get("bashkit-v1", …)`:

| | ms |
|---|---|
| Cold: load Dynamic Worker (incl. wasm compile) + init + exec | 95 |
| Warm (loader cache hit), per request incl. bash exec | 8–10 |
| Bash exec alone, warm | 3 |
| `initBashkit()` inside a freshly loaded guest | 4 |

This is the shape that matters: a capability RPC stub reached from a bash pipeline, inside an
isolate with `globalOutbound: null`. Gatekeeper authorization and observation recording are
untouched — the builtin is just another caller.

### 3.5 The wasm can live in R2 and never touch the Worker bundle

```json
{"r2Bytes": 6176228, "fetchMs": 31, "loadRunMs": 78, "out": "from-r2-loaded-wasm\n2\n"}
```

Fetching the module from R2 at request time and passing the `ArrayBuffer` straight into
`modules["bg.wasm"] = {wasm: bytes}` works. So the 10 MB compressed Worker-size limit is not a
constraint at all if the Dynamic Worker path is used — the binary is data, versioned in R2
alongside the blueprint content that already lives there.

### 3.6 Size

| Artifact | Bytes |
|---|---|
| `bashkit_wasm_bg.wasm` (release, `wasm-opt -Oz`) | 6,176,228 (5.9 MiB) |
| gzip -9 | 2,279,847 (2.2 MiB) |
| JS glue + wrapper | 43 KB |

Against Workers limits: 2.2 MiB gzipped fits inside both the 10 MB paid and the 3 MB free bundle
limit, and 5.9 MiB fits the 64 MB uncompressed limit — but it would consume a fifth of the paid
budget in a Worker that already bundles `pi-ai`, the provider SDKs, Puppeteer, and Yjs. Prefer
R2 + Dynamic Worker (3.5), or a dedicated service-bound Worker.

### 3.7 Performance

50,000-line / 2.33 MB synthetic access log in the VFS, each stage on a fresh `Bash`:

| Stage | ms (wasm, workerd) |
|---|---|
| `cat file > /dev/null` | 15 |
| `wc -l < file` | 18 |
| `grep 'code=500' file \| wc -l` | 19 |
| `sed 's/host[0-9]/HOST/' file \| tail -1` | 42 |
| `cut -d' ' -f2 \| sort \| uniq -c \| sort -rn \| head -3` | 48 |
| `awk '{n++} END {print n}'` | 69 |
| `awk '{for(i=1;i<=NF;i++) if ($i ~ /^bytes=/) …}'` | **15,679** |

Creating 50 `Bash` instances: 4 ms. Executing a trivial script on each: 17 ms. 100 sequential
`echo hi | tr a-z A-Z`: 11 ms. So instance churn is free and ordinary text processing over
megabyte inputs is tens of milliseconds — comfortably inside the 30 s default CPU limit.

**One outlier, and it is a bashkit bug, not a wasm tax.** `awk`'s `~` operator costs ~28 µs per
evaluation; the equivalent `index()` costs ~0.4 µs:

| Same awk loop, 300k evaluations | native bashkit | wasm |
|---|---|---|
| `index($i,"bytes=")==1` | 0.18 s | — |
| `$i ~ /^bytes=/` | 8.63 s | 15.7 s |
| `n += length($i)` (no match) | 0.14 s | — |

`grep` over the same data is 19 ms, so the regex engine itself is fine — the awk match path
appears to recompile per evaluation. Native→wasm is a consistent **~1.8×**, which is the real
platform tax and is unremarkable. The awk hot path should be fixed in bashkit before anyone runs
LLM-authored awk over real data in a Worker; a 50k-line file is not a large input, and 15.7 s of
CPU is half the default request budget.

---

## 4. Where bashkit could plug in

### Option A — a `bash` tool for the agent, over a workspace VFS

Add a `bash` tool beside `readFile`/`writeFile`/`editFile`/`executeCode`. Seed a `Bash` from the
chat's Y.Doc files, run the agent's script, write changed files back as Yjs updates so they flow
through the existing propose/preview/accept machinery.

- **Fit:** good. Runs in the backend DO or a Dynamic Worker; no new security surface (the VFS is
  in-memory and per-call; no egress without a builtin).
- **Value:** real but bounded. It gives the agent `grep`/`sed`/`awk`/`jq` over workspace content
  without round-tripping file bodies through the model, and gives multi-file edits in one call.
- **Cost:** the Y.Doc ↔ VFS bridge is the actual work, and it is not trivial — `editFile` today
  is a careful, replayable, conflict-aware operation, and a bash script that rewrites ten files
  has to produce the same kind of reviewable change set.

### Option B — bash as the code-mode language (ScriptedTool over gatekeeper bindings)

Bashkit's `ScriptedTool` composes tool definitions into builtins so an LLM orchestrates N tools in
one bash script. Cloudflare OS's `executeCode` already achieves exactly this with JavaScript, over
capnweb stubs, with `self` callbacks, `ctx.restore()` persistence, and structured-clone results.

- **Fit:** technically proven (§3.4).
- **Verdict:** **not worth it.** Bash would replace a typed, async, object-capability RPC surface
  with stringly-typed flags and JSON-through-pipes, and would lose `self`, stub persistence, and
  streaming. Recommend against.

### Option C — a shell inside gadgets

Expose bashkit to gadget code so a gadget can offer a terminal or run user-authored scripts.

- **Fit:** works (§3.4), needs no platform change beyond shipping the module.
- **Verdict:** niche; a blueprint, not a platform feature. It is, however, the cheapest way to
  ship something real and learn the operational story.

---

## 5. Recommendation

**Feasible, and the platform work is smaller than expected — but it is an additive capability,
not a backend swap.** Cloudflare OS's execution story (JS in Dynamic Workers, capability
bindings, Y.Doc source of truth) is coherent and bashkit does not improve it. What bashkit adds
is a *filesystem-and-text-processing* surface that Cloudflare OS currently does not have at all.

So the decision is a product one: does the agent need to munge data files, or only to write
gadgets? Today it only writes gadgets, and everything it edits is JS in a Y.Doc — which is why
the answer is "adopt Option A only if you intend to give workspaces real files".

Cheapest honest sequencing:

1. Fix the bashkit `awk` regex hot path (§3.7) and land the missing wasm bindings (§6.1). These
   are prerequisites for any option, and are bashkit-side work with no Cloudflare OS commitment.
2. Ship Option C as a blueprint. Zero platform risk, exercises the R2 + `{wasm}` loader path in
   production, and answers the operational questions (compile cost at scale, isolate memory under
   concurrency).
3. Only then decide on Option A, with the Y.Doc bridge as the sole remaining unknown.

Rough effort for Option A once the bindings exist: the wasm/loader plumbing is a day; the Y.Doc ↔
VFS change-set bridge, the tool description, permission gating, and streaming are the real cost —
call it a couple of weeks, most of it in code that has nothing to do with bash.

---

## 6. Gaps and risks

### 6.1 `@everruns/bashkit-wasm` is missing bindings this integration needs

The napi bindings (`crates/bashkit-js`) expose these; the wasm bindings
(`crates/bashkit-wasm/src/lib.rs`) do not:

| Missing | Why Cloudflare OS needs it |
|---|---|
| `commit()` / `checkout()` / `snapshot()` (snapshot history) | Persist a workspace VFS in DO storage/R2 across turns; branch per chat, mirroring the existing per-message code-version model |
| `analyze()` (static script analysis) | Pre-execution permission gating — the natural join point with Gatekeepers, and the analogue of today's auto-approval logic |
| `cancel()` | The agent turn is abortable today; a runaway script must be interruptible |
| `executeWithOutput()` streaming | `executeCode` streams `toolOutputDelta` to the UI; bashkit-wasm returns one final result |
| Binary file I/O (`readFile` returns `string` only) | Attachments, PDFs, images |
| `stat`/`readdir`/`symlink`/`chmod`/`rename`/`copy` on the JS `fs` handle | Any real Y.Doc ↔ VFS bridge |

None are deep — they are binding surface over code that already exists — but they are the
difference between "runs in a Worker" and "usable as a tool backend".

### 6.2 Platform limitations that survive

- **No wall-clock time on `wasm32-unknown-unknown`** (`L-WASM-001`): `sleep N` returns
  instantly, and `timeout N cmd` fails closed with exit 125. LLM-authored scripts use both. The
  only backstops against a runaway script are the fuel budget, `maxCommands`, and
  `maxLoopIterations` — none clock-based — plus the Workers CPU limit killing the request.
  With no `cancel()` (6.1), a bad script burns the full CPU budget.
- **No `curl`/`wget`** in the wasm build. Aligned with `globalOutbound: null`, but it means
  every egress path must be an explicit host builtin. That is the right design here; it is also
  work.
- **No `sqlite`, no embedded `python`** in the wasm build.
- **Single-threaded**: `cmd &` runs synchronously (`L-WASM-003`).

### 6.3 The `{wasm}` module type is undocumented

Options B and C, and the bundle-size escape hatch in 3.5, all rest on a Worker Loader feature
that is not in the public API reference. It works in `workerd` today and was not verified against
production Cloudflare. Before committing, confirm with Cloudflare that `{wasm}` is supported and
intended to stay. If it is withdrawn, the fallback is a statically bundled module in a dedicated
service-bound Worker — which costs the isolation property that made Option C attractive.

### 6.4 Isolate memory

128 MB per isolate covers the JS heap *and* wasm allocations. A bashkit instance is cheap to
create (§3.7) but its VFS is in-memory and its limits (`maxMemory`, `max_total_variable_bytes`
default 10 MB) are per-instance, not per-isolate. Concurrency limits need measuring under real
load before Option A ships.

---

## 7. Reproducing the measurements

Build the module and check its size:

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.126
bash crates/bashkit-wasm/scripts/build.sh          # -> crates/bashkit-wasm/pkg/
gzip -9 -c crates/bashkit-wasm/pkg/bashkit_wasm_bg.wasm | wc -c
```

Static-import path (§3.3) — copy `pkg/*` next to a Worker with
`{"main":"worker.js","compatibility_date":"2026-02-01"}`:

```js
import wasmModule from "./bashkit_wasm_bg.wasm";
import { initBashkit, Bash } from "./index.js";
let ready = initBashkit(wasmModule);
export default { async fetch() {
  await ready;
  const b = new Bash({ files: { "/home/user/data.csv": "a,1\nb,2\n" } });
  return new Response((await b.execute("awk -F, '{s+=$2} END {print s}' /home/user/data.csv")).stdout);
} };
```

Dynamic Worker path (§3.4/§3.5) — host Worker needs `worker_loaders: [{binding:"LOADER"}]` and
Text/Data module rules for the glue:

```js
import glueSrc from "./bashkit_wasm.js?text";
import wrapperSrc from "./index.js?text";

const GUEST = `
import { initBashkit, Bash } from "bashkit/index.js";
import wasmModule from "bashkit/bg.wasm";
export default { async fetch(req, env) {
  await initBashkit(wasmModule);
  const b = new Bash({ customBuiltins: {
    "gh-issues": async (ctx) => await env.GITHUB.listIssues(ctx.argv[0]),
  }});
  const r = await b.execute("gh-issues everruns/bashkit | jq -r '.[].title'");
  return new Response(r.stdout);
} };`;

const bytes = await (await env.WASM_BUCKET.get("bashkit.wasm")).arrayBuffer();
const w = env.LOADER.get("bashkit-v1", async () => ({
  compatibilityDate: "2026-02-01",
  mainModule: "main.js",
  modules: {
    "main.js": GUEST,
    "bashkit/index.js": wrapperSrc,
    "bashkit/bashkit_wasm.js": glueSrc,
    "bashkit/bg.wasm": { wasm: bytes },     // undocumented; see §6.3
  },
  env: { GITHUB: ctx.exports.Gatekeeper({}) },
  globalOutbound: null,
}));
```

The `awk` regression (§3.7) reproduces without any of the above:

```bash
python3 -c "open('access.log','w').write(''.join('a b bytes=%d c\n'%(i%1000) for i in range(50000)))"
cat access.log | bashkit -c 'awk "{for(i=1;i<=NF;i++) if (\$i ~ /^bytes=/) n++} END {print n}"'   # ~8.6s
cat access.log | bashkit -c 'awk "{for(i=1;i<=NF;i++) if (index(\$i,\"bytes=\")==1) n++} END {print n}"'  # ~0.18s
```
