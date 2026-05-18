# Hyper-V Hardware Access

Expose host GPU and camera to Ubuntu guest VMs running on a Windows 11 Pro Hyper-V host, in a way that preserves the VMs as isolated sandboxes for coding-agent experiments.

## Decisions (locked in)

- **GPU model: compute proxy, not passthrough.** The RTX 5090 stays on the Windows host running an inference server. Agent VMs call it over HTTP. They never touch the GPU directly.
- **Inference server: Ollama on Windows** (native install, CUDA on 5090). LM Studio is an acceptable swap-in; both speak the OpenAI-compatible `/v1` API.
- **Network: internal Hyper-V vSwitch** between host and agent VMs. No external egress by default; egress added per-VM if needed.
- **Camera: usbipd-win** to attach the host webcam into a chosen agent VM on demand.
- **Isolation is the load-bearing constraint.** Hyper-V was chosen over WSL2 specifically for kernel separation and snapshot/checkpoint workflows. Any future option that compromises that boundary is out of scope.

## Architecture

```
┌─────────────────── Windows 11 Pro Host ─────────────────────┐
│                                                              │
│   Ollama (Windows-native)  ◄──── RTX 5090 (CUDA)             │
│   Listens on 0.0.0.0:11434                                   │
│                                                              │
│   ┌─── Hyper-V Internal vSwitch (e.g. 192.168.50.0/24) ────┐│
│   │ Host: 192.168.50.1                                      ││
│   │                                                          ││
│   │   ┌── Ubuntu agent VM #1 ──┐                            ││
│   │   │ 192.168.50.10           │                            ││
│   │   │ agent → http://         │                            ││
│   │   │   192.168.50.1:11434    │                            ││
│   │   └─────────────────────────┘                            ││
│   │   ┌── Ubuntu agent VM #2 ──┐                            ││
│   │   │ 192.168.50.11           │                            ││
│   │   └─────────────────────────┘                            ││
│   └──────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────┘
```

The agent VMs are general-purpose Ubuntu sandboxes. They reach the model server through a controlled network path. The webcam attaches to whichever VM currently needs it via `usbipd attach`.

## Hardware context

- **CPU:** AMD Ryzen 9 9950X (Zen 5, integrated RDNA 2 graphics — 2 CUs). The iGPU is the host's display fallback if anything ever requires dismounting the 5090, but the compute-proxy plan doesn't need that.
- **GPU:** NVIDIA RTX 5090 (Blackwell, 32 GB VRAM). Single GPU. Consumer card — no SR-IOV, no vGPU license. Stays on the host.
- **OS:** Windows 11 Pro with Hyper-V role enabled. Ubuntu 22.04 / 24.04 LTS guests (Gen 2).

## Components to build

| # | Component | Where it runs | Status |
|---|---|---|---|
| 1 | Ollama install + model set | Windows host | not started |
| 2 | Internal vSwitch + firewall rule (allow guests → `host:11434` only) | Windows host | not started |
| 3 | Smoke-test client (curl + a tiny Python script hitting `/v1/chat/completions` and vision endpoint) | Ubuntu agent VM | not started |
| 4 | `usbipd-win` install + bind rule for the webcam | Windows host | not started |
| 5 | Guest-side camera attach + verification (`v4l2-ctl`, quick capture) | Ubuntu agent VM | not started |

## Repo layout

```
.
├── README.md           # this file
├── CLAUDE.md           # guidance for Claude Code sessions
├── host/               # PowerShell scripts for the Windows host (not yet)
├── guest/              # bash scripts for inside Ubuntu guests (not yet)
└── docs/               # per-track deep dives if needed (not yet)
```

Directories under `host/`, `guest/`, `docs/` are created only when there's real content to put in them.

## Open questions

- **Which webcam?** Vendor/PID needed for the `usbipd` bind rule. Currently unknown.
- **Which models to pull first?** Probably a coder model (Qwen 2.5 Coder, DeepSeek Coder, or similar) and a vision model (Llama 3.2 Vision, Qwen 2.5 VL). Final pick deferred.
- **Authentication on Ollama?** Plain HTTP on a private vSwitch is fine for solo use; revisit if multiple humans or untrusted agents end up sharing the host.
- **Camera-into-VM ergonomics:** static attach at VM boot vs. manual `usbipd attach` per session. Probably manual to start.

## Why not the alternatives (brief)

- **WSL2** — shared kernel, auto-mounted `/mnt/c`, default Windows interop. Wrong shape for agent-isolation sandboxes.
- **DDA (full GPU passthrough)** — would work (9950X iGPU could cover host display), but unsupported on Win11 Pro, fragile across Windows updates, and unnecessary since agents only need to *call* models, not run CUDA themselves.
- **GPU-P (partitioning)** — Linux-guest support is community-only and immature. Revisit if needs change.
- **vLLM / SGLang on host** — Linux-native; would require WSL2 or yet another GPU-passthrough VM. Not worth it for the current workload; Ollama covers LLM + vision on Windows natively.
