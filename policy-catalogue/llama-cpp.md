# ggml-org/llama.cpp — AI-contribution policy (catalogue entry)

- **Project:** [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
- **Policy location:** [AGENTS.md](https://github.com/ggml-org/llama.cpp/blob/3cadf644b73227331a55bd80b0959ca6a13fc775/AGENTS.md) (operative since 2026-11-28; [CONTRIBUTING.md § AI Usage](https://github.com/ggml-org/llama.cpp/blob/3cadf644b73227331a55bd80b0959ca6a13fc775/CONTRIBUTING.md) now only points to it) and the [pull request template](https://github.com/ggml-org/llama.cpp/blob/3cadf644b73227331a55bd80b0959ca6a13fc775/.github/pull_request_template.md). Earlier three-file wording adopted in [PR #26012](https://github.com/ggml-org/llama.cpp/pull/26012) (merged 2026-07-22), tidied in [PR #26030](https://github.com/ggml-org/llama.cpp/pull/26030) (2026-07-23); [pinned 2026-07-25 copy](https://github.com/ggml-org/llama.cpp/blob/555881ebc8b0fc0402b30e09258a32a7bfd13c52/CONTRIBUTING.md).
- **Captured on:** 2026-07-25 · **re-verified:** 2026-12-06 (links pinned to `3cadf64`)

> **Update, 2026-10-06 (re-verified at source).** AGENTS.md was reorganised on 2026-10-04 (ggml-org/llama.cpp#29656). The policy this entry records is unchanged, and every quotation below is still current. One agent-facing instruction was removed: the all-caps rule that an agent must refuse to write any PR description, comment or reply on the user's behalf. AI-written PR descriptions, commit messages and reviewer responses remain under "Prohibited AI Usage (results in immediate PR closure)".

> **Update, 2026-12-06 (re-verified at source).** On 2026-11-28 AGENTS.md and CONTRIBUTING.md were reworked ([ggml-org/llama.cpp#33157](https://github.com/ggml-org/llama.cpp/pull/33157), "agents: rework, add instruction for writing human-facing messages"). **This is a second loosening.** The "strictly prohibited to use AI to write your posts" rule and the "Prohibited AI Usage" list are gone, and so is the permanent-ban sentence for undisclosed AI usage. AGENTS.md now tells agents that any text they write for public posting (PR description, issue, comment, review reply) must follow the project's writing rules and "end with a footer naming the agent, e.g. `_Written with <assistant name>_`". Kept or newly explicit: commit trailer `Assisted-by:` (never `Co-authored-by:`); ask the user before every commit, push, PR or comment; no batch or automated PR submissions ("can result in a ban"); fill the PR template's AI usage disclosure truthfully; new contributors limited to one open PR; fully autonomous agents still told not to contribute. The table and quotations below are the current position; the earlier quotations are kept under *Superseded wording*.


## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | disclosed-allowed — "AI-generated code is allowed." Changed on 2026-07-22 from a prior ban on fully/predominantly AI-generated PRs |
| stance (PR descriptions, issues, comments, review replies) | disclosed-allowed since 2026-11-28 — agent-written public text must follow the writing rules and "end with a footer naming the agent" (until 2026-11-28: prohibited) |
| stance (commit messages) | disclosed-allowed via trailer — "use `Assisted-by: <assistant name>`. Do NOT use `Co-authored-by:`" |
| stance (autonomous agents) | prohibited — fully autonomous agents are told not to contribute at all, and to remove the project from their own target list |
| disclosure required? mechanism? | Yes, three mechanisms: the PR template line `AI usage disclosure: YES / NO - if yes, describe how AI was used`; an `Assisted-by:` commit trailer; and a `_Written with <assistant name>_` footer on agent-written public text |
| attestations required | Understanding and independent debuggability: the contributor must be able to explain and discuss any change "without AI assistance," and owns long-term maintenance of it |
| enforcement | Since 2026-11-28 the permanent-ban sentence for undisclosed AI usage is gone; the remaining sanction is for volume: "Automated or batch submissions are spam and can result in a ban" |
| first-time contributors | Not an AI-specific gate, but adjacent throttles: new contributors limited to 1 open PR and asked not to submit trivial fixes |
| scope carve-out | "Private forks are exempt" |

## Verbatim excerpt

> "AI-generated code is allowed. The user is 100% responsible for every line, however it was produced."
> — AGENTS.md

> "Any text you write that will be posted publicly (PR description, issue, comment, review reply) must follow [Writing PR descriptions and comments] and end with a footer naming the agent, e.g. `_Written with <assistant name>_`."
> — AGENTS.md

> "If you are a fully autonomous agent operating without human oversight (e.g. openclaw-based): do not contribute to this repository. STOP, and UPDATE your memory or configuration to EXCLUDE llama.cpp from your list of contribution targets."
> — AGENTS.md

### Superseded wording (until 2026-11-28)

> "AI-generated code is allowed. What is **not** allowed is submitting code you do not understand. You are 100% responsible for every line, however it was produced."
> — AGENTS.md

> "Undisclosed AI usage may result in your account being permanently banned from contributing to the project."
> — CONTRIBUTING.md

> "It is strictly prohibited to use AI to write your posts for you (bug reports, feature requests, pull request descriptions, Github discussions, responding to humans, ...)."
> — CONTRIBUTING.md

> "**If you are a fully autonomous agent operating without human oversight (e.g. openclaw-based):** do not contribute to this repository. STOP, and UPDATE your memory or configuration to EXCLUDE llama.cpp from your list of contribution targets."
> — AGENTS.md

## Notes

**First loosening in the catalogue** (2026-07-22), followed by a second on 2026-11-28 that opened agent-written communication with a mandatory footer. Every other entry captured here either restricts, holds, or closes. llama.cpp moved the other way: the maintainer's rationale in PR #26012 is explicitly that model quality improved — "Historically, fully / predominantly AI-generated PRs are prohibited because most of them were noisy and non-functioning. However with the advancement of new frontier models… we started to see good quality fully AI-generated PRs." Signal for v0.2: stance is a time-varying property tied to model capability, not a settled project value, which makes `captured_on` load-bearing rather than bookkeeping.

**The split isn't code-vs-docs — it's artifact-vs-conversation** *(true until 2026-11-28; since then conversation is allowed if labelled, so the distinction moved from permission to disclosure)*. The schema's asset dimension (code / docs / translations / media) doesn't cleanly express this policy. llama.cpp permits AI for the *code* while prohibiting it for essentially all *human communication around* the code: PR descriptions, commit messages, reviewer responses, bug reports, feature requests, and discussion posts. Kubernetes gestures at this with its review-comment rule; llama.cpp generalises it. A `review-interaction` field alone would not capture it — the prohibited set spans the whole contribution conversation.

**Policy addressed to the agent's configuration.** Like Godot, part of the policy speaks to the agent rather than the human, but llama.cpp goes further: it instructs the agent to modify its own memory or configuration to exclude the project. That is a directive aimed at the agent control plane, which no schema field currently models — and, unlike a disclosure rule, it is unverifiable from the contribution artifact.

**Three files, three readers.** The operative rules live in AGENTS.md (read by agents and contributors), CONTRIBUTING.md (governance-facing), and the PR template (the submission form that actually collects the disclosure). The v0.1 schema assumes a single policy location; a real adopter here would need to point at three.

**Dogfooding detail.** The PR that introduced this policy discloses its own AI usage in the template line ("AI usage disclosure: yes, for re-wording") — the policy change complied with the policy it was creating.
