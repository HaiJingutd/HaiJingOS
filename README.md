**English** | [简体中文](README.zh-CN.md)

# HaiJingOS

**Three perspectives, one conclusion.**
*No construction, no destruction.*

HaiJingOS is an Android client for multi-agent decision-making, built on the DeepSeek API. It does not hand a question to a single model. It places a small council around every request: one orchestrator that owns the outcome, and three persona modules that are forced to look at the problem from different angles. You talk to the orchestrator; the orchestrator talks to the council.

The app is written in plain Java, renders its entire interface programmatically, and ships without Gradle or AndroidX — small, readable, and easy to modify.

---

## Three modes

### Standard — one request, three minds

The orchestrator's persona and the three module personas are merged into a single system prompt, and the model answers once while embodying all three viewpoints. Cheapest and fastest; good for everyday questions where you want a balanced answer rather than a debate.

    user ──▶ [orchestrator + module A + B + C] ──▶ answer

### Dimension — five requests, visible reasoning

    1. orchestrator writes a brief (and allocation weights)
         │
         ├─▶ 2. module A ─┐
         ├─▶ 3. module B  ├─ answered in parallel, three live columns
         └─▶ 4. module C ─┘
         │
    5. orchestrator synthesizes, names disagreements, decides

The three modules never see each other's answers, so their opinions stay independent. The synthesis is required to state where they disagreed and why one view won. On a phone this phase runs in landscape: the brief at the top, a tree connector branching into three live columns, then the synthesis back in portrait.

### Iterate — a plan that must pass review

    1. orchestrator drafts a plan
    2. three modules critique it in parallel (agree / disagree + concrete fixes)
    3. if any module disagrees, the orchestrator rewrites with
       original request + every previous draft + every previous critique
    4. repeat until all three agree, or the round limit / token budget is hit

Every round is four requests. Later revisions see the entire history of drafts and objections, so the model can answer each criticism explicitly instead of re-rolling the dice. A round counter and consumed tokens are shown while it runs.

---

## The modules are yours

| Field | Meaning |
|---|---|
| Name | Shown on cards, conversation turns, and vote summaries |
| Persona prompt | Worldview, what it pays attention to, what it refuses to do |
| Model | Flash or Pro (deepseek-flash / deepseek-v4-pro) |
| Reasoning effort | Off / low / high / max, mapped to reasoning_effort |
| Web access | Follow global, off, search only, or search + read links |

Defaults ship with three deliberately contrasting personas (structure, criticism, invention), but they are only starting points. Modules end every answer with a machine-readable tail:

    Stance: agree | disagree | revise
    Vote:   for | against | abstain
    Gist:   one line

That is how Iterate decides whether a round passed, and how the UI shows ballots instead of guessing from prose.

---

## Prompt architecture

    system:
      1. behavioral definition  ─ persona, duties, output contract, tools
      2. history and materials  ─ materials, recent turns, per-round context
    user:
      3. current request        ─ new message + attachments

The order is intentional. Stable behavior comes first, growing context sits in the middle, and the part that changes every turn is last, where recency helps most. A layout switch can move materials ahead of the persona for comparison, and every call reports its measured prompt_cache_hit_tokens so you can see which arrangement caches better on your traffic. Attachments always travel in block 3, so they never disturb the cacheable prefix.

---

## Token budgets and cost

In Dimension and Iterate you set a total budget for the whole turn (input + output, all requests). The app:

1. reserves room for the orchestrator's own calls
2. asks the orchestrator for per-module weights
3. clamps and normalizes those weights into a sane band
4. computes each call's max_tokens from the remaining budget with a 0.97 safety factor
5. adjusts the final call so the turn lands inside the budget
6. reports budget, actual usage, per-stage allocation, and deviation

A calibration factor learned from real usage numbers keeps the estimator from drifting. A thin bar above the composer shows how much of the budget is gone. Cost is computed with official peak/off-peak pricing (weekdays 9–12 and 14–18 are peak); tapping the token counter shows per-stage input, cache hits, output, and currency, plus the session total.

---

## Streaming

- SSE parsing handles chunk boundaries, keep-alives, CRLF, and multi-line data
- A JSON null is never rendered as the word "null"
- Bold and inline code render as styles while text is still arriving, even when markers are split across packets
- New text is followed frame by frame; scrolling up pauses following until you tap back-to-bottom
- 429 and 5xx responses retry with backoff, but only before any content arrives, so a retry never duplicates half an answer

---

## Search and documents

Web access uses DeepSeek's server-side tools (deepseek_web_search, deepseek_read_url). The model decides when to search; the client shows queries, opened pages, and in-page lookups live, and turns citations into a source list. Search and fetch carry no tool charge, only tokens.

Documents go through the Files API: PDF, Word, and PowerPoint are parsed server-side, plain text and spreadsheets are uploaded as user data, and the returned file id is referenced in the request. Images are downscaled before being inlined. Attachments are sent only in their own turn; history keeps a text placeholder instead of re-uploading.

---

## Sessions and the archive

Conversations live in a drawer: create, switch, rename, pin, delete, or branch from any earlier session. Branching deep-copies the history so two lines can diverge without touching each other. Sessions are auto-titled after the first turn, and any conversation can be exported as Markdown.

The archive is a local character database: personality summary and traits, relationships, and an event timeline. It can be encrypted with AES-256-GCM using a key derived from a passphrase with PBKDF2, re-locks itself after a few minutes in the background, and cannot be read without the passphrase.

---

## Interface

Light by default — warm off-white surfaces, pearl input area, graphite buttons — with a complete dark theme that inverts the same design tokens. Everything is drawn in code: custom bottom sheets instead of system dialogs, custom toasts, a three-segment mode switch with a sliding translucent highlight, animated cards, and a single shared motion vocabulary.

The splash screen plays a bundled video, respects silent mode and a splash sound setting, and falls back to the logo if decoding fails. The launcher icon is generated from a user-supplied logo, with legacy densities and a transparent adaptive foreground.

---

## Reliability

- Per-stage retry: a failed stage re-runs alone using its cached request body
- Backoff: rate limits and transient errors retry at 1.2s / 3.2s
- Crash log: uncaught exceptions are stored locally and shown with a copy button on the next launch
- Cancellable: the stop button aborts in-flight connections
- Defensive parsing: every field the API may return as null is handled

---

## Build

No Gradle, no AndroidX. The APK is produced by a small shell pipeline:

    javac ─▶ d8 ─▶ aapt (manifest + resources) ─▶ zipalign ─▶ apksigner

Only the JDK, aapt, zipalign, and apksigner are required. tools/ holds the manifest generator and icon assets, build.sh produces a signed APK, and test/ contains JVM unit tests plus an end-to-end harness against a local mock API.

Requirements: Android 7.0 (API 24) or newer, compiled against API 34.

---

## Known limits

- DeepSeek API only; no pluggable providers yet
- Vision and document parsing are Flash-only on the platform, so requests with attachments downgrade to Flash automatically
- Peak/off-peak pricing is computed from local time; public holidays are treated as weekdays
- No cloud sync, accounts, or multi-device state
- The UI is code-built, so deep visual redesigns are code changes rather than XML changes

---

## Roadmap

Session search and archiving, a side-by-side comparison view for Dimension, version diffs for Iterate, bookmarks and quoted follow-ups, a relationship graph for the archive, completion notifications, and launcher shortcuts for each mode.

---

## License

TBD (MIT or Apache-2.0 recommended).