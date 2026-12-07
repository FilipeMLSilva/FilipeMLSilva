<picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark-17360a06.svg"><img src="assets/hero-light-7256775e.svg" width="100%" alt="Filipe Silva. Enjoying life, building AI systems. The handoff signature: an orange line, drawn by a person, continues as cyan dots on a grid, carried by a machine."></picture>

<details>
<summary><picture><source media="(prefers-color-scheme: dark)" srcset="assets/vision-dark-14b0a4b5.svg"><img src="assets/vision-light-3168b214.svg" width="100%" alt="Project 01. V.I.S.I.O.N, Very Intelligent System Inside One Network. Observes how work happens on one machine, remembers it, and answers from that record. Now becoming its own IDE. Python · Rust · Typescript. Look inside."></picture></summary>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/why-dark-19901d96.svg"><img src="assets/why-light-d7f6d069.svg" width="100%" alt="Why it exists. To know how its owner works, so person and machine build better together. VISION watches focus, files, commits, searches, terminal commands and prompts on one machine, turns them into episodes, and answers from that record. The accumulation is the work: every day it knows a little more about how its owner builds."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ide-dark-43492292.svg"><img src="assets/ide-light-66f256ac.svg" width="100%" alt="Now building: VISION IDE. An IDE the model runs, not one it sits inside. Built from scratch, not a fork. Threads: One named goal owns its chats, the agents they spawn and the jobs attached. Editor: Monaco with language servers for Python, TypeScript, Rust and PowerShell; debugpy. Terminal, files, git: Real PTY shells that die with their job, a file watcher, search. Visualizers: 25 kinds of data drawn in place: charts, graphs, tables, timelines. Tailoring: Levels of self-change to its own workbench, each snapshotted, each undoable. Quota-aware: Every model call is accounted against the plan&#x27;s limits before it is made."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/arch-dark-27347b9b.svg"><img src="assets/arch-light-9616a49e.svg" width="100%" alt="Architecture. A Rust host (Tauri 2) supervises the core and owns terminals and file watching. A strict TypeScript workbench (Monaco, xterm.js, LSP and DAP) renders it. They talk to vision-core, Python, over JSON-RPC on stdio. One schema folder generates both the TypeScript types and the Pydantic models. The core is a uv workspace of 14 packages: sense, record, chats, threads, govern, synth, tailor, learn, eval, health, dispatch, lint, base, core. Only synth may call a model."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/inside-dark-fe289dd3.svg"><img src="assets/inside-light-c2a4987f.svg" width="100%" alt="Principles. Observer always on, model almost never: Capture and accounting are free deterministic code. The model runs only at boundaries. An episodic memory: Focus, files, git, browsing, shell and prompts become episodes, recalled with local embeddings. Believe only what is checked: Every outside capability has a probe, a result and an expiry. Unprobed means refused. Masked before it is stored: Secrets and employer names become stable keyed placeholders at a single choke point. It watches its own agents: Quota accounting, and an alarm when an agent&#x27;s context grows faster than its role should."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/method-dark-9133737c.svg"><img src="assets/method-light-fafe61ef.svg" width="100%" alt="How it is built. Seasons, not sprints: Spring plans, Summer develops, Fall tests, Winter improves. A version is numbered only when its Seasons are done. An orchestrator and its agents: One model plans, briefs and reviews; implementation agents work in fenced territories and hand over in writing. Gates, not trust: Strict types, an import-graph lint, one schema for both languages, CI on Windows, macOS and Linux. Proof by failure: Every fix ships with a test that fails without it; mutation runs test the tests. Real-window E2E: The installed app is driven end to end and screenshotted against the design reference. It learns from its mistakes: Each lesson is written as context, lesson and evidence, and the relevant ones are injected into the next brief."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark-0bec2a8c.svg"><img src="assets/stack-light-b016da43.svg" width="100%" alt="Technology. CORE: Python 3.12, uv workspace, Pydantic, pyright strict, SQLite, ONNX Runtime, MiniLM embeddings. SHELL: Rust, Tauri 2, TypeScript, Vite, Monaco, xterm.js, LSP, DAP. MODELS: Claude Agent SDK, Opus orchestrates, Sonnet implements, Haiku files, Kokoro speech, local."></picture>

**In its own code.** Three short excerpts, unedited.

**Unprobed means refused.** A refusal is a result the system reasons about, never an exception. <sub>`capability/probes.py`</sub>

```python
def probe(name: str, *, costs_quota: bool = False, ttl_days: int = 14,
          description: str = ""):
    def decorate(func):
        _PROBES[name] = (func, costs_quota, ttl_days, description or func.__doc__ or "")
        return func
    return decorate


def _no(detail: str, evidence: str = "", **data) -> dict:
    """A refutation. This is a *result*, not an error — see registry.__doc__."""
    return {"status": registry.REFUTED, "detail": detail, "evidence": evidence,
            "version": None, "data": data}
```

**Masked before it is stored.** The same value always gets the same placeholder, so the record stays joinable without ever holding the secret. <sub>`core/mask.py`</sub>

```python
def placeholder(kind: str, value: str) -> str:
    """The stable placeholder for `value` of `kind`, e.g. `⟨host:3f9a1c⟩`."""
    digest = hmac.new(_key(), f"{kind}\0{value}".encode("utf-8"),
                      hashlib.sha256).hexdigest()[:6]
    return f"⟨{kind}:{digest}⟩"
```

**It notices an agent spiralling.** A CUSUM over context growth per turn: drift is caught early, noise is not. <sub>`govern/runaway.py`</sub>

```python
def alarm_turn(turn_contexts: list[float], g: float, k: float = K_ALLOWANCE,
               h: float = H_THRESHOLD, warmup: int = WARMUP_TURNS) -> int | None:
    """Index into `turn_contexts` of the first turn whose CUSUM passes h, else None."""
    s = 0.0
    for i in range(1 + warmup, len(turn_contexts)):
        s = max(0.0, s + (turn_contexts[i] - turn_contexts[i - 1] - g - k))
        if s > h:
            return i
    return None
```

<br>

</details>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/jobs-dark-74996b1a.svg"><img src="assets/jobs-light-a01f25c5.svg" width="100%" alt="Project 02. J.O.B.S, Just One Built-In System · for Devs and POs. A VS Code cockpit where agents research, plan, build, test and refine, and every outward step waits for a person. Typescript · Rust."></picture>

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/create-dark-d7d84c27.svg"><img src="assets/create-light-babe3aa0.svg" width="100%" alt="How I create. Plan: Decisions are made before the code, not during it. Build: Each feature ships complete, never half-wired. Test: Machines prove it, people sign it off, nothing ships blind. Optimize: Every release adds stability, not new risk. Automate: A well-run system needs oversight, not intervention. Across the five, the line hands off to dots: planning is all person, automation all machine."></picture>

<br>

<p align="center"><sub>Engineered by Filipe, built by V.I.S.I.O.N.</sub></p>
