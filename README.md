<picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-hero-night.png"><img src="assets/me-hero-day.png" width="100%" alt="Filipe Silva. Enjoying life, building AI systems. A person draws the intent as a line. The machine carries it on as dots, across a field of many, down to its lowest point: one green dot."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-vspec-night.png"><img src="assets/me-vspec-day.png" width="100%" alt="VSpec. An IDE the model runs, not one it sits inside. V.I.S.I.O.N lives in it. It files every chat into a thread, opens what comes next and tailors the window to its owner."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-vspec-run-night.gif"><img src="assets/me-vspec-run-day.gif" width="100%" alt="The VSpec window, moving. A person asks for search. A thread appears, the file is written in the editor, the tests pass, and a second question is answered with a chart."></picture>

<p align="center"><sub>The real window, playing a made-up task.</sub></p>

VSpec is private for now, but this is what is inside. It is built from scratch, not forked from another editor:

- **Threads, not chats.** One goal owns its conversations, the agents they start and the jobs behind them.
- **A full editor.** Monaco with language servers for Python, TypeScript, Rust and PowerShell, a debugger, real terminals and Git.
- **Agents on one board.** Who is working, what needs you, and a warning when two of them change the same file.
- **It knows its limits.** Every model call is counted against the plan, and an agent that starts to spiral raises an alarm.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-memory-night.png"><img src="assets/me-memory-day.png" width="100%" alt="How it remembers. See: focus, files, git, pages, commands and prompts. Mask: secrets become placeholders before anything is stored. Shape: loose events become episodes of work. Recall: a local search finds the right ones. Answer: only here does a model speak, from what was found."></picture>

**V.I.S.I.O.N** is the system inside. It sees how work happens on one machine and answers from that record. Watching uses no model at all, only ordinary code. If part of the day is missing, it says so instead of guessing.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-viz-night.png"><img src="assets/me-viz-day.png" width="100%" alt="Answers you can touch. Three of VSpec's visuals: gradient descent on a loss surface, how a model picks the next word, and what an agent run cost step by step."></picture>

It answers with pictures too: 52 kinds, from a Gantt chart to a working neural network. The model only sends the data. Fixed code draws it, so a picture never runs what a model wrote.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-rebuild-night.png"><img src="assets/me-rebuild-day.png" width="100%" alt="It can rebuild itself, safely. Copy: it edits a copy, never the app in use. Check: types, tests and rules, no model involved. Build: a new version, set aside. Try once: the next start gives it one chance. Keep, or go back: healthy, it stays; if not, the last good one opens."></picture>

Ask for a change to the window and it makes one. Small changes are settings, bigger ones are panels it writes, and the biggest go through these five steps.

<a href="https://github.com/FilipeMLSilva/J.O.B.S"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-jobs-night.png"><img src="assets/me-jobs-day.png" width="100%" alt="J.O.B.S, Just One Built-In System. A VS Code cockpit where agents research, plan, build and test, and every outward step waits for a person."></picture></a>

<a href="https://github.com/FilipeMLSilva/docsmith"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-docsmith-night.png"><img src="assets/me-docsmith-day.png" width="100%" alt="Docsmith, documentation that knows what changed. Your agent writes the documents. A small command-line tool picks the files, checks the result and says what changed."></picture></a>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/me-create-night.png"><img src="assets/me-create-day.png" width="100%" alt="How I create. 1 Plan: decide before the code, not during it. 2 Build: each feature ships complete. 3 Test: machines prove it, people sign it off. 4 Optimize: every release adds stability. 5 Automate: oversight, not intervention."></picture>

| | Built with |
|---|---|
| **Core** | Python in 12 packages, strict types, SQLite, local embeddings |
| **Window** | Rust and Tauri, TypeScript, Monaco, xterm.js |
| **Models** | Claude Agent SDK, called from one package only |

<details><summary><b>Three short excerpts from V.I.S.I.O.N, unedited</b></summary>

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

</details>

<p align="center"><sub>Engineered by Filipe, built by V.I.S.I.O.N.</sub></p>
