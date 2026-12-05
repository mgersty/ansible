# Inference on hal (10.1.1.105)

Runs an OpenAI-compatible LLM server as a native binary managed by systemd
on `hal`, an **AMD Ryzen AI Max "Strix Halo"** box. This is not a CUDA
machine, so the setup differs substantially from a stock install of either
engine below.

The llama.cpp playbooks build llama.cpp from source on the host (pinned
commit, ROCm/HIP backend) and run each service as a plain systemd unit — no
Docker (migrated off the `server-rocm` image 2026-12). They expect the host
ROCm userspace, a compiler toolchain and the ROCm dev metapackage; the
playbooks install the build dependencies but do not install ROCm itself. The
legacy vLLM playbook has its own containerized ROCm setup.

**Configured services: four llama.cpp models, with only one GPU model active
at a time.** `llama-cpp` serves Qwen3.8-27B on the GPU at `:8000` with the
usual OpenAI endpoints (`qwen3.8-27b`); `kev-4b` serves the Kev-4B decision
model on CPU at `:8003` with llama.cpp's native `POST /v1/systemone`
typed-decision endpoint — see
[Decision models via `/v1/systemone`](#decision-models-via-v1systemone);
`qwen3-5` serves Qwen3.5-4B (small chat + vision, `qwen3.5-4b`) on the GPU at
`:8004` — see [Qwen3.5-4B via `qwen3-5.service`](#qwen35-4b-via-qwen3-5service);
and `qwen4-35b` serves Qwen4-35B-A3B (35B MoE / 3B active, chat + vision,
`qwen4-35b-a3b`) on the GPU at `:8006` — see
[Qwen4-35B-A3B via `qwen4-35b.service`](#qwen4-35b-a3b-via-qwen4-35bservice).
The playbook enables and starts only the selected GPU chat service via
`llama_cpp_active_service` (default `llama-cpp`) and stops/disables the other
GPU units. `kev-4b` remains separately available on CPU. vLLM served a 30B model
here until 2026-09-05, when we hit a hardware ceiling with a follow-up model
(below) and pivoted. Both playbooks are kept in this directory — see [Why we
moved off vLLM](#why-we-moved-off-vllm) — but only run one engine at a time;
they fight over the GPU, and llama.cpp binds `0.0.0.0:8000`, the same host
port vLLM used.

## What the target actually is

Probed on 2026-08-02; re-probed 2026-12-04 (UMA carveout changed since):

| | |
|---|---|
| GPU | Radeon 8060S iGPU, **gfx1151** (RDNA 3.5) |
| VRAM | 96 GiB visible to ROCm (98304 MiB, UMA carveout) |
| System RAM | ~30.5 GB usable (`MemTotal` 2026-12-04; the August probe saw 61 GB before the carveout grew) |
| CPU | 32 threads |
| Disk | 1.4 TB free on `/` at re-probe (grow the LV if this is tight — see the assert message in either playbook) |
| OS | Ubuntu 26.04 LTS ("resolute") |

The amdgpu kernel driver and ROCm userspace are provisioned on the host.
llama.cpp/ROCm requires `/dev/kfd` and a DRM render node (configured by
`llama_cpp_render_node`); vLLM has its own ROCm container configuration.

## Layout

```
hal.server/
├── ansible.cfg                  # inventory + become_ask_pass (hal needs a sudo password)
├── inventory.yml                # hal -> 10.1.1.105, in the vllm, llama_cpp, laya_cpp, knowline, trocr groups
├── group_vars/
│   ├── llama_cpp.yml            # current: native build pin, models (chat + decision + Qwen3.5), ports, tunables
│   ├── laya_cpp.yml             # laya.cpp: source pin, model revision, server args
│   ├── knowline.yml             # KnowLine decision model: GGUF, server args
│   └── vllm.yml                 # retired: kept for rollback, see below
├── tasks/
│   └── llama-cpp-native.yml     # shared: build + install llama.cpp (ROCm/HIP) on the host
├── files/
│   └── laya-cpp/
│       ├── Dockerfile           # laya.cpp CPU/Vulkan server image
│       ├── entrypoint.sh        # preserves server defaults while accepting runtime flags
│       └── README.md
├── llama-cpp.yml                # current playbook (four selectable services: 2 chat + decision + Qwen3.5 + Qwen4)
├── systemone-example.sh         # curl example for POST /v1/systemone on kev-4b.service
├── laya.cpp.yml                 # laya.cpp (typed-decision model) build and service (superseded, see below)
├── knowline.yml                 # KnowLine-4B-Gen5.5 decision model (2nd llama.cpp service, :8002)
├── thinkingcap.yml              # ThinkingCap Qwen3.8-27B (separate service, :8010); no inventory group currently
├── inkling.yml                  # Inkling-2-Mini UD-Q4_K_XL + mmproj (separate service, :8005)
├── vllm.yml                     # retired playbook, still runnable
├── uninstall.yaml               # vLLM teardown (llama.cpp has no equivalent yet)
└── templates/
    ├── llama-cpp.service.j2     # current: systemd unit exec'ing the host llama-server for the chat model (:8000)
    ├── kev-4b.service.j2        # systemd unit for the Kev-4B decision model (:8003)
    ├── qwen3-5.service.j2       # systemd unit for Qwen3.5-4B (:8004)
    ├── qwen4-35b.service.j2     # systemd unit for Qwen4-35B-A3B (:8006)
    ├── inkling.service.j2       # systemd unit for Inkling-2-Mini (:8005)
    ├── knowline.service.j2      # KnowLine decision model: systemd unit (:8002)
    ├── thinkingcap.service.j2   # ThinkingCap Qwen3.8-27B: systemd unit (:8010)
    ├── vllm.service.j2          # retired
    └── vllm.env.j2              # retired
```

## Usage

```bash
cd hal.server
ansible-playbook llama-cpp.yml -K          # starts llama_cpp_active_service (default: llama-cpp)
# Switch the active GPU model in group_vars/llama_cpp.yml, e.g.
# llama_cpp_active_service: qwen3-5 or qwen4-35b,
# then rerun to stop the current service and start the selected one.
ansible-playbook laya.cpp.yml -K           # laya.cpp Vulkan build and service (superseded by /v1/systemone)
ansible-playbook knowline.yml -K           # KnowLine-4B-Gen5.5 decision model on :8002
ansible-playbook inkling.yml -K            # Inkling-2-Mini (UD-Q4_K_XL + mmproj) on :8005
```

`inkling.yml` is a GPU service like `llama-cpp` and `qwen3-5` -- stop the
active GPU chat service before starting it (see the section below).

laya.cpp can also run as a plain Docker container instead of the native
build (same port 8001, don't run both at once) — see
[Running laya.cpp as a standalone Docker image](#running-laya-cpp-as-a-standalone-docker-image).

## Running laya.cpp as a standalone Docker image

The `files/laya-cpp/` directory contains a self-contained image: it compiles
`laya-cli` from source and bakes in the pinned typed-decisions checkpoint
(~843 MB),
so a fresh machine needs nothing but Docker. The same image serves all three
backends — select one at `docker run` time:

```bash
cd hal.server
docker build -t laya-cpp files/laya-cpp

docker run --rm -p 8001:8001 laya-cpp                                   # CPU (default), any machine
docker run --rm -p 8001:8001 --device /dev/dri laya-cpp --amd-gpu      # AMD/Intel Linux
# NVIDIA Linux (driver + NVIDIA Container Toolkit on the host):
docker run --rm -p 8001:8001 --device nvidia.com/gpu=all laya-cpp --nvidia-gpu
```

Notes:

- The backend can also be selected with `-e LAYA_BACKEND=cpu|amd|nvidia`;
  the flag and the env var are equivalent. Legacy `--vulkan` maps to
  `--amd-gpu`.
- On **Docker 29+** hosts, `--gpus all` can fail with
  `AMD CDI spec not found` even with NVIDIA correctly configured; the explicit
  CDI form `--device nvidia.com/gpu=all` works on all Docker versions.
- The build requires ubuntu:26.04-era packages (the 24.04 glslc segfaults on
  laya's Vulkan shaders). A pure-CPU image without Vulkan is available with
  `--build-arg LAYA_VULKAN=OFF`.
- On hal itself, the image runs fine with `--device /dev/dri` and
  `--amd-gpu` against the Radeon 8060S iGPU — but the native ansible service
  already holds port 8001, and both share the GPU with llama.cpp, so pick one
  and stop the others.

`files/laya-cpp/README.md` covers pinned revisions, the NVIDIA CDI note in
detail, backend-selection mechanics, and the HTTP endpoints.

A first run of `llama-cpp.yml` checks out and builds llama.cpp (a few minutes
on hal; the 30 GB Docker image it replaces is gone) plus ~22 GB of
target/MTP/mmproj weights, ~3 GB of decision-model weights, ~4 GB of
Qwen3.5-4B weights + mmproj, and ~63 GB of Qwen4-35B-A3B shards + mmproj, so
budget time for the weights on a slow link (the 62.3 GB Qwen4 download alone
is two 7200-second-budgeted transfers). Re-runs skip each file if already
present.

Useful tags:

```bash
ansible-playbook llama-cpp.yml -K --tags preflight   # check GPU, disk
ansible-playbook llama-cpp.yml -K --tags build       # build/install llama.cpp (pinned commit), verify ROCm/HIP device
ansible-playbook llama-cpp.yml -K --tags model       # (re-)download weights only
ansible-playbook llama-cpp.yml -K --tags service     # re-render the unit and restart
ansible-playbook llama-cpp.yml -K --tags verify      # poll /health and list models
```

To move to a newer llama.cpp, bump `llama_cpp_commit` in
`group_vars/llama_cpp.yml` (keep it at or after `llama_cpp_min_build`) and
re-run with `--tags build,service,verify`; the build is idempotent and keyed
on the commit + GPU arch, so unchanged re-runs skip straight to the units.

## Decision models via `/v1/systemone`

llama.cpp natively serves typed "System 1" decision questions since build
b11361 ([ggml-org/llama.cpp#29818](https://github.com/ggml-org/llama.cpp/pull/29818);
[announcement](https://huggingface.co/blog/ggml-org/decision-models-in-llamacpp)):
`POST /v1/systemone` takes a `state` (text/JSON, or images for vision models)
and typed questions — `choice` (options → top option + probability each),
`score` (2–10 levels → expected level), `noul` (yes/no → P(yes)) — answered in
one forward pass. Decision models are ordinary GGUFs flagged with
`{arch}.decision.type` metadata, so the chat model cannot answer them; a
decision model has to be loaded.

`kev-4b.service` runs a second llama.cpp service (same host-built binary, no
GPU layers, shared `/opt/llama-cpp` home) dedicated to the decision model: a
classic single-model `llama-server` with `--model
/opt/llama-cpp/models/served/kev-4b/Kev-4B-Q4_K_M.gguf --alias kev-4b
--ctx-size 8192`, listening on `:8003`. The chat model stays on
`llama-cpp.service` (`:8000`) exactly as before.

| service | port | model | endpoints |
|---|---|---|---|
| `llama-cpp` | `:8000` | `qwen3.8-27b` (UD-Q8_K_XL + MTP draft + mmproj) | `/v1/chat/completions`, `/v1/completions`, … |
| `kev-4b` | `:8003` | `kev-4b` (ggml-org/Kev-4B-GGUF, Q4_K_M, 3 GB, Apache-2.0) | `/v1/systemone` |
| `qwen3-5` | `:8004` | `qwen3.5-4b` (unsloth/Qwen3.5-4B-GGUF, UD-Q4_K_XL + mmproj, ~3.6 GB, Apache-2.0) | `/v1/chat/completions`, `/v1/completions`, … |
| `qwen4-35b` | `:8006` | `qwen4-35b-a3b` (unsloth/Qwen4-35B-A3B-GGUF, UD-Q8_K_XL 2 shards + mmproj, ~63 GB, Apache-2.0) | `/v1/chat/completions`, `/v1/completions`, … |

Chat clients are unchanged: `llama-cpp` still answers `model: "qwen3.8-27b"`
on `:8000`. Decision clients point at `:8003` and keep the `"model"` field at
the level of `state` — see `systemone-example.sh`. Other ggml decision models
(Julia-1, Laya, lev, OpenJev, Clef) drop in by changing
`llama_cpp_decision_model_*` in `group_vars/llama_cpp.yml` and re-running —
the unit, directory and served id all follow those variables.

Weights for all services live side by side in `/opt/llama-cpp/models/served/`
(one subdirectory per model), so adding a model downloads only its own files;
the retired flat quants and the `thinkingcap/` subdirectory in
`/opt/llama-cpp/models/` are simply not mounted as `--model` by any unit.

## Qwen3.5-4B via `qwen3-5.service`

`qwen3-5.service` runs a third llama.cpp service (same host-built binary, GPU
offload, shared `/opt/llama-cpp` home) serving
[unsloth/Qwen3.5-4B-GGUF](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF):
`--model /opt/llama-cpp/models/served/qwen3.5-4b/Qwen3.5-4B-UD-Q4_K_XL.gguf
--mmproj /opt/llama-cpp/models/served/qwen3.5-4b/mmproj-F16.gguf --alias
qwen3.5-4b --ctx-size 262144 --reasoning off`, listening on `:8004`. It speaks
the same OpenAI endpoints as `llama-cpp` — point a client at `:8004` with
`model: "qwen3.5-4b"`.

- **Architecture.** The GGUF is the `qwen35` architecture (Gated DeltaNet +
  Gated Attention hybrid, 262144 native context, image-text-to-text). llama.cpp
  supports it since
  [ggml-org/llama.cpp#19468](https://github.com/ggml-org/llama.cpp/pull/19468)
  (merged 2026-02-10), so the existing `llama_cpp_min_build` gate (b11361)
  already covers it — no image or tag change is needed.
- **Thinking mode.** Qwen3.5 Small-series models (0.8B/2B/4B/9B) disable
  thinking by default in the chat template. `llama_cpp_qwen35_reasoning`
  (default `off`) maps to llama-server's `--reasoning on|off`, the current
  replacement for the deprecated
  `--chat-template-kwargs '{"enable_thinking":...}'` (ignored since build
  b8322). Set it to `on` to force the thinking path; `--reasoning-format
  deepseek` puts thinking in `message.reasoning_content`.
- **Vision.** Image input uses the separate F16 projector (`mmproj-F16.gguf`);
  send `image_url` content in chat messages. The Qwen3.5 GGUFs do not work in
  Ollama because of this separate-mmproj requirement; use llama.cpp-compatible
  backends.
- **No MTP.** The unsloth Qwen3.5-4B repo publishes no separate MTP draft head,
  so this service runs without speculative decoding.
- **One service at a time.** Set `llama_cpp_active_service: qwen3-5` in
  `group_vars/llama_cpp.yml` and rerun `ansible-playbook llama-cpp.yml -K`.
  The playbook enables and starts that unit and stops/disables the other GPU
  unit, so both chat models are never loaded concurrently; `kev-4b` remains
  available on CPU. Change it back to `llama-cpp` to
  switch back. The 4B service alone fits comfortably with its full 262144
  context.
- **Swap quants by changing variables.** Other quants (e.g. `Q4_K_M`,
  `UD-Q2_K_XL` for speed, `UD-Q8_K_XL` for quality) drop in by changing
  `llama_cpp_qwen35_model_file` and `_url` and re-running — the unit, directory
  and served id follow those variables.

## Qwen4-35B-A3B via `qwen4-35b.service`

`qwen4-35b.service` runs a fourth llama.cpp service (same host-built binary,
GPU offload, shared `/opt/llama-cpp` home) serving
[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
UD-Q8_K_XL:
`--model /opt/llama-cpp/models/served/qwen4-35b-a3b/Qwen4-35B-A3B-UD-Q8_K_XL-00001-of-00002.gguf
--mmproj /opt/llama-cpp/models/served/qwen4-35b-a3b/mmproj-F16.gguf --alias
qwen4-35b-a3b --ctx-size 262144 --spec-type draft-mtp --spec-draft-n-max 2
--reasoning on --load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU`,
listening on `:8006`. It speaks the same OpenAI endpoints as `llama-cpp` —
point a client at `:8006` with `model: "qwen4-35b-a3b"`.

- **Architecture.** Qwen4-35B-A3B (Qwen, Apache-2.0, released 2026-12-03) is a
  35B-parameter mixture-of-experts model with 3B active per token (256
  experts, 8 routed + 1 shared active), a hybrid Gated DeltaNet (linear
  attention) + sparse-attention layout, a 1M native context window, and a
  vision encoder (text/image input). The GGUF is the `qwen4exp`
  architecture, supported in mainline llama.cpp since b12958
  ([ggml-org/llama.cpp#33626](https://github.com/ggml-org/llama.cpp/pull/33626),
  merged 2026-12-03) — `llama_cpp_min_build` was raised to that floor, so the
  pinned `llama_cpp_commit` must be at or after it.
- **Two shards, one of them a lookup table.** The quant is split into a 40.5 GB
  model shard (weights + embedded MTP head) and a 21.8 GB second shard that
  holds only the per-layer n-gram "engram" table (20.5B values, Q8_0 in this
  quant). llama.cpp loads shard 2 automatically when pointed at shard 1, so
  the unit passes a single `--model`. The repo's `engram/` folder offers the
  table at other precisions (lossless BF16 40.9 GB down to 11.5 GB IQ4_NL)
  for swapping via `--ple` or file replacement; the table is read on demand,
  not resident.
- **Memory layout on hal (96 GiB iGPU + ~30 GB system RAM).** The model
  shard, KV cache and compute buffers go to the iGPU; `-ot
  per_layer_token_embd=CPU` keeps the 21.8 GB engram table in system RAM,
  mmap'd and read on demand (`--load-mode mmap --lazy-mode on`, per the
  [unsloth Qwen4 run guide](https://unsloth.ai/docs/models/qwen4)). This is
  the largest model this box runs — with only ~30 GB of system RAM the
  engram table is a big fraction of it, so watch the startup logs for OOM
  before raising `--ctx-size` or running other memory-hungry services.
- **MTP is embedded.** Every Qwen4 quant embeds the MTP head (BF16, ~1.72 GB
  in UD-Q8_K_XL), so there is no separate MTP file and no `--model-draft` —
  `--spec-type draft-mtp` alone enables speculative decoding, at unsloth's
  recommended depth 2 (~1.3x decode in their measurements; depths 3–4 are
  slower).
- **Vision.** Image input uses the separate F16 projector
  (`mmproj-F16.gguf`); send `image_url` content in chat messages.
- **Thinking mode.** Qwen4 defaults to thinking mode (`reasoning_effort=high`,
  `preserve_thinking` on) in its chat template. `llama_cpp_qwen435_reasoning`
  (default `on`) maps to llama-server's `--reasoning on|off`; set `off` to
  disable thinking (the model card then wants different sampling settings).
  `--reasoning-format deepseek` puts thinking in
  `message.reasoning_content`, like the other chat services.
- **One GPU service at a time.** Set `llama_cpp_active_service: qwen4-35b` in
  `group_vars/llama_cpp.yml` and rerun `ansible-playbook llama-cpp.yml -K`.
  The playbook enables and starts that unit and stops/disables the other GPU
  units (`llama-cpp`, `qwen3-5`), so no two GPU models are loaded
  concurrently; `kev-4b` remains available on CPU.
- **Swap quants by changing variables.** Other quants (e.g. `UD-Q4_K_XL` for
  memory, the IQ-series for speed) drop in by changing
  `llama_cpp_qwen435_model_file` / `_url` (both shards) and re-running — the
  unit, directory and served id follow those variables.

## Inkling-2-Mini via `inkling.service`

`inkling.service` runs another llama.cpp service (same host-built binary, GPU
offload, shared `/opt/llama-cpp` home) serving
[unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF):
`--model /opt/llama-cpp/models/inkling/Inkling-2-Mini-UD-Q4_K_XL.gguf --mmproj
/opt/llama-cpp/models/inkling/mmproj-F16.gguf --alias inkling-2-mini --jinja
--ctx-size 262144 --temp 1.0 --top-p 1.0 --top-k 0 --min-p 0.0`, listening on
`:8005`. It speaks the same OpenAI endpoints as `llama-cpp` — point a client
at `:8005` with `model: "inkling-2-mini"`.

- **Architecture.** Inkling 2 Mini (Thinking Machines, Apache-2.0, released
  2026-11-20) is a 26.2B mixture-of-experts model with 3.4B active
  parameters; the middle 12 of its 24 layers run three times on shared
  weights, so about 5.4B parameters are active per token. It is natively
  multimodal (text and image input, up to 1M context). The GGUF is the
  `inkling2_loop` architecture, supported in mainline llama.cpp since b12600
  ([ggml-org/llama.cpp#32694](https://github.com/ggml-org/llama.cpp/pull/32694),
  merged 2026-11-20). The root files in the unsloth repo are in the mainline
  layout, but builds before b12611
  ([ggml-org/llama.cpp#32704](https://github.com/ggml-org/llama.cpp/pull/32704))
  give wrong output on the looped passes (perplexity ~130 instead of ~7.65)
  — the pinned `llama_cpp_commit` (v1.1.1, b12977) is well past b12611. The
  `llama_cpp_min_build` gate (b12958) covers the other services, so inkling
  needs no extra floor of its own.
- **Vision.** Image input uses the separate F16 projector
  (`mmproj-F16.gguf`); send `image_url` content in chat messages.
- **Sampling.** The model card recommends temperature 1.0 with no
  truncation; the unit sets those as the server-level defaults.
- **No DSpark drafter.** The repo publishes optional DSpark drafters for
  speculative decoding
  ([ggml-org/llama.cpp#32218](https://github.com/ggml-org/llama.cpp/pull/32218),
  merged 2026-11-24), but they are deliberately not enabled: the drafter
  GGUF format tracks the exact PR head it was converted for, so builds other
  than that one may reject it with a tensor-shape error, and the model runs
  the same without one (measured speedup is only ~1.1–1.2x, and in some
  configurations slower than none). Revisit once a verified build is known
  good.
- **One GPU service at a time.** `inkling.service` uses the GPU, so stop the
  active `llama-cpp` / `qwen3-5` / `thinkingcap` service before starting it
  (`sudo systemctl stop llama-cpp`, or whichever GPU unit is running —
  `systemctl is-active llama-cpp qwen3-5 thinkingcap` shows which). The
  17.6 GB model plus its 262144 context fits the iGPU the same way the other
  chat services do, but not alongside one of them.
- **Swap quants by changing variables.** Other quants (`UD-Q3_K_XL` for
  speed, `UD-Q8_K_XL` for quality, the IQ-series for memory) drop in by
  changing `il_model_file` / `il_model_url` in `inkling.yml` and re-running —
  the unit, directory and served id follow those variables.

## Laya and laya.cpp

Laya is a typed-decision model/runtime, separate from the generative LLM API
served by llama.cpp. The `laya.cpp.yml` playbook provisions Vulkan build
dependencies, checks out laya.cpp, builds it, and installs a systemd service.
It has a separate inventory group and defaults to port 8001 to avoid the
llama.cpp service on port 8000.

**Superseded for new work:** llama.cpp's native `/v1/systemone` (above) speaks
the same System 1 schema and is already served by `llama-cpp.service`, so
laya-cpp and knowline no longer add capability the main service lacks. Both
are currently `inactive` on hal; retire them (and free the GPU memory and
build tree) when nothing still targets `:8001`/`:8002`.

`group_vars/laya_cpp.yml` was checked against upstream (lkarlslund/laya.cpp,
2026-09-26): the Vulkan build flags (`-DLAYA_CUDA=OFF -DLAYA_VULKAN=ON`,
CMake 3.24+, C++20, ICU, nlohmann-json, glslc/SPIR-V headers, ggml and
cpp-httplib submodules) produce `build-vulkan/bin/laya-cli`; the server is
`laya-cli --server --host ADDR --port PORT --model <store-root> --variant
typed-decisions --vulkan`; routes are `GET /health`, `GET /v1/models`,
`POST /v1/systemone` (JEV schema) and `POST /predict` (batched). The
typed-decisions checkpoint is the five files under the store root of
`convaiinnovations/laya-typed-decisions` (pinned revision
e`e929ae5...`, ~843 MB `model.safetensors`); English and multilingual are the
other variants. Retired 2026-11-04: the `english` checkpoint
(`convaiinnovations/laya` @ `55cf4c4...`) was replaced because on S1MB's own
`laya--typed-decisions-*` tasks it scores near floor (choice 0.020 /
noul 0.007 / score 0.004; Task Avg 13.4, rank 181/228), while
typed-decisions scores choice 0.287 / noul 0.444 / score 0.635 on the same
tasks. Same ModernBERT-large encoder, so only the checkpoint download and
`--variant` flag change.

A self-contained container alternative lives in `files/laya-cpp/`
(Dockerfile + usage notes) — see the
[standalone Docker image section above](#running-laya-cpp-as-a-standalone-docker-image)
for build/run commands and backend selection. Since both services use the
same GPU, consider stopping llama.cpp while running laya.cpp workloads.

## How it runs

systemd owns the `llama-server` process directly, one unit per service, so
`systemctl status llama-cpp` / `systemctl status kev-4b` / `systemctl status
qwen3-5` / `systemctl status qwen4-35b` reflect the real process state:

```
ExecStart=/opt/llama-cpp/llama.cpp/bin/llama-server \
    --model /opt/llama-cpp/models/served/qwen3.8-27b/Qwen3.8-27B-UD-Q4_K_XL.gguf \
    --model-draft /opt/llama-cpp/models/served/qwen3.8-27b/mtp-Qwen3.8-27B-Q4_0.gguf \
    --spec-type draft-mtp --spec-draft-n-max 3 \
    --mmproj /opt/llama-cpp/models/served/qwen3.8-27b/mmproj-F16.gguf \
    --alias qwen3.8-27b --host 0.0.0.0 --port 8000 \
    --ctx-size 262144 --gpu-layers all --flash-attn auto \
    --reasoning-format deepseek --no-reasoning-preserve --metrics
```

The binary comes from the pinned source build in `/opt/llama-cpp/llama.cpp`
(source tree in `/opt/llama-cpp/src`); all units share it and point
`--model` at host paths under `/opt/llama-cpp/models` directly. `kev-4b`
has `--gpu-layers 0` and runs on CPU; the playbook starts only the selected
service and verifies its `/health` and `/v1/models` endpoints. When the
active service is `kev-4b`, it also probes `/v1/systemone` on `:8003`.

The services run as root, so `/dev/kfd` and the DRM render node are reachable
without group gymnastics (the `render`/`video` group membership in the play
is for interactive CLI use). Docker remains on the host for unrelated
workloads, but no llama.cpp deployment uses it.

## Measured on hal

`unsloth/Qwen3.8-27B-GGUF`, target quant `UD-Q8_K_XL` with the separate
`MTP/mtp-Qwen3.8-27B-Q4_0.gguf` draft head, `--ctx-size 262144`,
`--gpu-layers all`, and `--flash-attn auto` on Vulkan/RADV. The service enables
llama.cpp's native `draft-mtp` speculative decoding with up to three draft
tokens per step.

The target model is about 31.46 GB and the MTP draft head is about 1.37 GB,
so the preflight budget rounds the combined download to 34 GB. The previously
cached lower-quanted files are not removed and can still be used for rollback by changing
`llama_cpp_model_file`; the current service also needs the MTP draft file.

The existing hal benchmark for UD-Q4_K_XL without MTP was ~12.0 tok/s decode;
there is no UD-Q8_K_XL + MTP benchmark yet. MTP throughput is hardware- and
workload-dependent, so measure the deployed
service rather than assuming a fixed speedup. MTP adds verification work and
can reduce prompt-processing throughput even when it improves generation.

For comparison, the retired vLLM deployment measured ~19.6 tok/s decode with
a *different* model (30B MoE, real `awq_marlin` INT4 kernel) and ~1.9 tok/s
decode with the *same-generation* Qwen3.8-27B on a Quark/MXFP4 quant, because
gfx1151 has no native MXFP4 compute path. See below for the full story.

## Why we moved off vLLM

Short version: we deployed `amd/Qwen3.8-27B-Quark-AWQ-MXFP4` on vLLM first
(see `group_vars/vllm.yml`'s model-selection comments for that whole saga),
and it worked *correctly* but was unusable slow — ~1.9 tok/s — because gfx1151
cannot do native MXFP4 math. vLLM's own log says so outright:

```
The current platform does not support native MXFP4/MXFP6 computation.
Simulated weight dequantization ... will be used, with the linear layers
computed in high precision.
```

That is a silent ~10x regression with no error and no obvious warning outside
the engine log — the server answers requests fine, just slowly. Rather than
chase down a different vLLM-compatible quant (plain AWQ was the other option,
but ROCm's AWQ/GPTQ kernels on gfx1151 are picky about `group_size`, and FP8
MoE isn't supported on ROCm at all — see the compatibility table in the old
section below), we tried llama.cpp with the same model family in GGUF form and
a Vulkan backend, and it was both **faster** (~12 tok/s, a 6x win over the
MXFP4 fallback) and **simpler to run** (no ROCm, no `/dev/kfd`, a 310 MB image
instead of 47 GB, ~5s cold start instead of ~10 minutes of
compile/warmup). That combination made the switch an easy call.

If you're deciding between the two engines on this hardware in the future:
llama.cpp/Vulkan is the better default for gfx1151 today. Reach for vLLM only
if you need something it does that llama.cpp doesn't (e.g. specific batching
behavior at higher concurrency, or a model architecture llama.cpp hasn't
implemented yet) — and if the quant format matters, check the same class of
gotcha this section describes before assuming a quant "works" just because the
server starts.

## Verifying

The playbook polls `/health` and prints the served model list. Manually:

```bash
curl http://10.1.1.105:8000/v1/models

curl http://10.1.1.105:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen3.8-27b","messages":[{"role":"user","content":"hello"}]}'

# Qwen4-35B-A3B (its own port)
curl http://10.1.1.105:8006/v1/models
curl http://10.1.1.105:8006/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen4-35b-a3b","messages":[{"role":"user","content":"hello"}]}'

# Inkling-2-Mini (its own port)
curl http://10.1.1.105:8005/v1/models
curl http://10.1.1.105:8005/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"inkling-2-mini","messages":[{"role":"user","content":"hello"}]}'

# Typed decision (kev-4b service, its own port)
curl http://10.1.1.105:8003/v1/systemone \
  -H 'Content-Type: application/json' \
  -d '{"model":"kev-4b","state":"Customer message: I was charged twice for my order.",
       "questions":{"route":{"type":"choice",
             "instructions":"Which team should handle this?",
             "criteria":{"billing":null,"shipping":null,"technical":null}}}}'
```

`/v1/systemone` against the chat model on `:8000` answers 501 `This model is
not a decision model` — expected; decision questions go to `kev-4b` on `:8003`.

## Things worth knowing (llama.cpp / current)

- The current deployment uses ROCm/HIP. Older performance notes below describe
  the prior Vulkan configuration and are historical, not current guidance.
- **ROCm/HIP device access.** The native `llama-server` reads `/dev/kfd` and
  `llama_cpp_render_node` directly (the services run as root). Host ROCm
  userspace is installed separately; the playbook checks the device nodes and
  asks the host-built binary to enumerate its HIP device
- The previous Vulkan deployment used about 34 GiB with `--gpu-layers all`
  and `--ctx-size 262144`. ROCm-reported memory and available GTT can differ;
  check startup logs on hal before increasing context or concurrent slots.
- **The `--alias` flag sets the served model id.** Without it, the OpenAI
  `model` field is the literal file path passed to `--model` (e.g.
  `/opt/llama-cpp/models/Qwen3.8-27B-UD-Q3_K_XL.gguf`), which is what you'll
  see if you ever run the binary manually without this flag.
- **Each service is a classic single-model `llama-server`.** The served model
  id is the `--alias` flag, and per-model flags (`ctx-size`, `spec-type`,
  `reasoning-format`, …) are on each unit's command line. All units share
  `/opt/llama-cpp/models`, the host-built binary and the GPU; chat answers on
  `:8000`, decisions on `:8003`.
- **`--reasoning-format deepseek` puts the model's `<think>...</think>` output
  in `message.reasoning_content`** instead of leaving it inline in
  `message.content`. This model is a hybrid thinking/non-thinking model (same
  family as the vLLM-era deployment), so client configs need to handle
  `reasoning_content` — see `~/.pi/agent/models.json` on this machine for how
  Pi's config maps that in.
- **Tool calling and the model's own chat template work out of the box** with
  `--jinja` (the default), no separate `--tool-call-parser`-equivalent flag
  needed the way vLLM required matching `hermes` to the model family.
- **The unsloth install guide this deployment is based on is generic and
  CUDA-first.** We use its *model and quant recommendation*
  (`unsloth/Qwen3.8-27B-GGUF`, `UD-Q4_K_XL`) and download URL; for the
  engine itself we compile llama.cpp from source with the ROCm/HIP backend
  on the host (see `tasks/llama-cpp-native.yml`), which is the closest
  practical cousin of the guide's compile-from-source steps on this box.
- **The API is unauthenticated by default.** Set `llama_cpp_api_key` to
  require `Authorization: Bearer <key>`.
- **ufw gates the llama.cpp ports normally** now that nothing is
  `docker publish`-ing them; the play still adds the allow rules when ufw is
  active. For a tighter posture set `llama_cpp_bind_host: 127.0.0.1`.

## Things worth knowing (vLLM / retired, kept for rollback)

- **Disk is the binding constraint, and the fix is LVM, not cleanup.** The
  vLLM image is 47 GB extracted and its default model ~20 GB, against a root
  LV that Ubuntu's installer sized at 100 GB — while leaving ~1.72 TB of the
  1.8 TB NVMe unallocated in `ubuntu-vg`. To grow it (ext4 resizes online, no
  unmount):

  ```bash
  sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv   # or -L +500G
  sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
  ```

- **GPU passthrough is verified before the service is configured.** The
  playbook runs `torch.cuda.is_available()` inside the image with the same
  `--device` and `--group-add` flags the unit will use, so a passthrough
  problem surfaces as a clear failure rather than a systemd restart loop.
- **`--group-add` uses numeric GIDs**, same reasoning as the llama.cpp role
  above but for two groups (`render` and `video`, since ROCm compute needs
  both `/dev/kfd` and `/dev/dri`).
- **The container runs as root internally**, which is what AMD documents and
  what the image expects. Files it writes into `/opt/vllm/models` are
  therefore root-owned.
- **`HSA_OVERRIDE_GFX_VERSION` is deliberately unset.** gfx1151 is natively
  supported in ROCm 7.13. The override to `11.0.0` that older Strix Halo
  guides recommend would now select the *wrong* kernels.
- **The model's quantisation format is load-bearing — and the failure mode is
  not always a refusal to start. It can also just be silently slow.** Verified
  on hal:

  | Model | Result |
  |---|---|
  | `ELVISIO/…-AWQ` (AWQ 4-bit, group 128) | **works well** — `awq_marlin` kernel, ~19.6 tok/s |
  | `amd/…-Quark-AWQ-MXFP4` | **starts and works, but slow** — gfx1151 has no native MXFP4 compute, so vLLM falls back to "simulated weight dequantization" computed in bf16: ~1.9 tok/s |
  | `Qwen/…-FP8` | `NotImplementedError: No FP8 MoE backend supports the deployment configuration` |
  | `cyankiwi/…-AWQ-4bit` (group 32) | `Failed to find a kernel that can implement the WNA16 linear layer` |
  | BF16 | ~56-61 GB of weights depending on model size; will not fit in 64 GiB with a usable KV cache |

  The MXFP4 case is the one that ultimately drove the pivot to llama.cpp: no
  error, no warning that surfaces outside the logs, and the server answers
  requests correctly — just ~10x slower than a model with a real accelerated
  kernel.

  For AWQ/GPTQ, `ConchLinearKernel` supports only group sizes `[-1, 128]`, and
  `ExllamaLinearKernel` needs float16 activations. So check `group_size` in
  the repo's `config.json` before trying another AWQ candidate on vLLM/ROCm —
  128 works, 32 does not.
- **`VLLM_ROCM_USE_AITER` was deliberately left unset**, not set to 0 — vLLM's
  backend oracle treats the variable being *set at all* as an explicit
  request and drops AITER from consideration without testing it. AITER
  already reports "does not support current device rocm" on gfx1151 anyway.
- **Secrets**: `vllm_hf_token` and `vllm_api_key` are empty in git on purpose.
  Pass them with `-e` or ansible-vault; they land in `/opt/vllm/vllm.env` at
  mode `0600`.

To bring vLLM back: `ansible-playbook vllm.yml -K` re-renders and restarts
its unit. Stop llama.cpp first (`sudo systemctl stop llama-cpp`) — they both
want port 8000 and the GPU.
