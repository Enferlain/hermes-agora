# Pre-M4 review: semantic gaps and Hermes integration constraints

20 October 2026 · Recorded from the pre-M4 design review at `28faa11`
(362 passed / 0 skipped; ruff/format/ty clean)

## Why this note exists

M4 must not be framed as "replace `ScriptedMainModel` with Hermes."
Scripted replay was able to fake around two runtime capabilities that
real inference will expose immediately. Both are now first-class,
M4-blocking beads (`hermes-agora-ynq.2`, `hermes-agora-ynq.1`); this note
is the repo-side record so the constraints survive without the tracker
and are visible from any checkout.

## Gap 1 — the model does not receive the admitted context

The coordinator currently sends this as the main-step context:

```python
messages = [{"role": "user", "content": f"snapshot:{snapshot.id}:fragments:{len(snapshot.selected_fragment_refs)}"}]
```

(`agora/coordinator.py`, `_context_summary`) while
`ModelCallEnvelope.supplied_fragment_refs` claims the snapshot fragments
were supplied. Harmless under scripted M1–M3 — the script already knew
its next step. False for a real model.

**M4 task (`ynq.2`):** a real context serializer that dereferences the
admitted fragments/views, reads their permitted payload bytes, and
renders their provenance/audience/authority metadata into the actual
messages. `exact_messages_payload_ref` must then BE the bytes the model
saw, not an abstract summary claiming inputs were supplied.

## Gap 2 — no implemented private-planning inference path

The architecture explicitly allows an `INTERNAL_ONLY` protected view to
be used in a **non-effect-capable internal snapshot**, followed by a
separately permitted external continuation. The coordinator hardcodes
`build_snapshot(..., effect_capable=True)`, and an `INTERNAL_ONLY` view
grant reaches the model only as a typed notice
(`access:GRANTED:view:<id>:uses:INTERNAL_ONLY:codes:-`) — never the
transformed value. The scripted affordability story worked because its
script magically knew the predicate result; a real model would learn
"you were granted something internal" without learning whether
`affordable=true` or `false`.

**M4 task (`ynq.1`, after `ynq.2`):** implement the full flow —

```text
effect-capable main context
        ↓ REQUEST_ACCESS
INTERNAL_ONLY view granted
        ↓
non-effect-capable internal deliberation
  [actual permitted view payload present]
        ↓
derived state / intent / requested permissible view
        ↓
fresh effect-capable continuation
        ↓
CommitGate
```

The producer lineage from that internal reasoning must survive into the
continuation so externally observable influence still routes REQUIRED
where appropriate. Acceptance: the affordability story driven by a model
whose only channel to the predicate result is the materialized view.

## Hermes integration trap

A vanilla `AIAgent.run_conversation()` (NousResearch/hermes-agent) does
considerably more than "send these messages to llama.cpp": default
system identity/guidance, runtime/platform/profile metadata,
project/context files, SOUL identity, built-in and external memory,
skills/session-search guidance, tools, plugin prompt sections,
compression/auxiliary calls, background review, and LLM request
middleware. The middleware is explicitly **fail-open** — a Hermes
plugin/middleware must never be Agora's security boundary.

**First adapter runs Hermes deliberately boring:**

```python
skip_context_files=True
load_soul_identity=False
skip_memory=True
skip_background_review=True
enabled_toolsets=[]
max_iterations=1
quiet_mode=True
```

Features are added back only after they are represented in Agora's
context/capability model.

**Admitted-call design question (answer explicitly in the M4 proposal):**
even boring-mode Hermes injects its own built-in system prompt/runtime
material — is that infrastructure prompt part of the admitted model call,
or does Agora go beneath the full AIAgent prompt builder? Leaning: keep
the public `AIAgent` interface (not Hermes internals) and bind the actual
physical request to the Agora call record.

**Capture proxy (the acceptance oracle, not Hermes hooks):**

```text
Agora
  ↓ admitted call expectation
Hermes AIAgent
  ↓ actual OpenAI-compatible request
Agora validation/capture proxy
  ├─ request matches allowed call → record + forward
  └─ unexpected messages/tools/call → reject
  ↓
llama.cpp
```

The proxy sees the request AFTER Hermes prompt construction and
middleware, fails closed BEFORE the model sees unexpected bytes, records
byte-exact request evidence, and rejects surprise auxiliary calls.
Hermes's `pre_api_request` hook is observer-only with a size-capped
sanitized representation — observability only, never the oracle.
Initially assert **zero auxiliary Hermes calls** during an Agora
main/reviewer turn; later admit specific ones as compute sinks
deliberately, never accidentally.

**Evidence pinning:** M4 evidence must state the Agora commit, Hermes
commit, llama.cpp build, model, and adapter config — never "tested
against Hermes main."

## Sequence and tracker state

```text
M4 design/OpenSpec
    ↓
1. real context/message serialization          (ynq.2)
2. non-effect-capable private-planning path    (ynq.1, blocked by ynq.2)
3. durable interest/preference records         (c4b, blocked by ynq.1)
4. narrow Hermes adapter + exact request capture
5. local llama.cpp baseline
6. real main-port replay
7. real reviewer-port replay
8. paired-world / selective-vs-full-review measurements
```

`c4b` blocks M4 (the ROADMAP requires "one agent identity and durable
agent state"; either implement the preference/interest records or do not
expose PARTICIPATE/ADOPT_PREFERENCE to the real model yet). `cwm` (the
named-external-change resume detector) is tied to M5 at minimum. `8pw`
(run-dir re-entrancy) stays P3 while every M4 experiment uses a fresh
run directory; it becomes M4 work if outer-process crash-and-relaunch
becomes an acceptance property.

**M5 is deliberately not started from this state.**
