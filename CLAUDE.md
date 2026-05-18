# Claude Code guidance for this repo

## What this project is

Set up a Windows 11 Pro Hyper-V host so that Ubuntu guest VMs — used as isolated sandboxes for coding-agent experiments — can call LLM and vision models on the host's RTX 5090 and access the host webcam. See `README.md` for the full architecture.

## Locked-in decisions (don't re-litigate)

- **Compute proxy, not GPU passthrough.** The 5090 stays on the Windows host running Ollama. Agent VMs call it over HTTP. They never touch the GPU directly.
- **Hyper-V, not WSL2.** Isolation is the point. WSL2 is permanently out of scope — see the `feedback-no-wsl2` memory.
- **Ollama on Windows native** as the starting inference server. LM Studio is an acceptable swap-in (same `/v1` API).
- **Internal Hyper-V vSwitch** between host and agent VMs; no default external egress.
- **`usbipd-win`** for the webcam path.

If a user message contradicts one of these, treat it as new information — confirm the intent and update both this file and the memory, don't silently revert.

## Things to keep in mind

- The host is Windows 11 Pro, not Server. DDA is unsupported and **not** the chosen path — don't bring it up except to explain why it was ruled out.
- The 9950X has an RDNA 2 iGPU (2 CUs). It's relevant only as a "host display fallback" insurance policy; the compute-proxy plan doesn't depend on it.
- Agent VMs must remain meaningfully isolated. When suggesting network rules, default to deny-by-default with explicit allows (host:11434 in, almost nothing else).
- Don't fabricate device IDs, GPU model strings, or webcam vendor/product IDs. Have scripts discover them at runtime or ask the user.

## Conventions

- Host-side automation: PowerShell, under `host/`. Not yet created.
- Guest-side automation: bash, under `guest/`. Not yet created.
- Per-track deep dives: markdown under `docs/`. Not yet created.
- Don't create those directories until there's real content. README-first by user request.
- Scripts should be **idempotent / re-runnable** — the user will iterate.

## Working style

- Confirm before mutating the Windows host (Hyper-V config changes, vSwitch creation, firewall rules, driver installs). Host changes are hard to reverse.
- Guest-side changes are cheap — encourage VM checkpoints before experiments and iterate freely.
- For the user: prefers terse, concrete recommendations with tradeoffs explicit; doesn't want WSL2 suggested as a workaround; brainstorms iteratively before committing.

## Open questions still unanswered

- Specific webcam model (vendor/PID) for the `usbipd` bind rule.
- Which models to pull into Ollama first (coder + vision pick).
- Whether to add auth in front of Ollama (probably not for solo use, revisit if needed).
- Whether to script the camera attach at VM boot or leave it manual per session.

Resolve before writing track-specific scripts.
