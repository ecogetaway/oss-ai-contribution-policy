# llvm/llvm-project — AI-contribution policy (catalogue entry)

- **Project:** [llvm/llvm-project](https://github.com/llvm/llvm-project)
- **Policy location:** [llvm/docs/AIToolPolicy.md](https://github.com/llvm/llvm-project/blob/main/llvm/docs/AIToolPolicy.md)
- **Captured on:** 2026-07-11 · **re-verified:** 2026-12-06 (pinned to [`cefe2d8`](https://github.com/llvm/llvm-project/blob/cefe2d8b1ad6ea7fcc13a57c492d1ce21070399a/llvm/docs/AIToolPolicy.md))
- **Compared with other projects:** [AI contribution policies compared](https://oss-infrastructure-initiative.netlify.app/ai-contribution-policies-compared)

**In one sentence:** Any tool may be used with a human in the loop, and substantial tool-generated content should be labelled (an `Assisted-by:` trailer is suggested), but pull request descriptions must be written by a person, other AI-assisted text must be labelled, agents may not act without approval, and AI must not be used on good first issues.

> **Update, 2026-12-06 (re-verified at source).** On 2026-12-04 LLVM added a summary and a "Policy for textual communication" ([llvm/llvm-project#243459](https://github.com/llvm/llvm-project/pull/243459)): pull request descriptions must be fully human-written; other substantially AI-assisted text (issues, comments, RFCs, Discourse threads) must be clearly labelled and kept separate from human-written text; and in RFCs it must be non-essential. Translation and proofreading do not count as substantially AI-assisted, and code comments and documentation are outside "textual communication". An earlier edit on 2026-11-26 ([#245962](https://github.com/llvm/llvm-project/pull/245962)) replaced "LLM" with "AI" throughout. The code-contribution rules, the agent ban and the good-first-issue rule are unchanged.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | disclosed-allowed — "contributors can use whatever tools they would like … but there must be a human in the loop" |
| stance (pull request descriptions) | prohibited since 2026-12-04 — "Pull request descriptions must always be human-written" |
| stance (issues, comments, RFCs, Discourse) | disclosed-allowed with labelling since 2026-12-04 — substantially AI-assisted text "must be clearly labelled, and separated from human-written text"; in RFCs it must be "non-essential/auxiliary". Translation and proofreading are not counted |
| stance (autonomous agents) | prohibited — "bans agents that take action in our digital spaces without human approval"; unattended review bots included |
| disclosure required? mechanism? | Yes for "substantial amounts of tool-generated content" — commit trailer suggested: `Assisted-by: <name of code assistant>` |
| attestations required | understands-change and reviewed-output in substance: "must read and review all AI-generated code or text" and "be able to answer questions about their work" |
| enforcement | Not specified as a sanction; framed as review-worthiness and accountability |
| first-time contributors | Welcomed, steered to "start with small contributions"; **AI tools must not be used on `good first issue` items** |

## Verbatim excerpt
> "LLVM's policy is that contributors can use whatever tools they would like to craft their contributions, but there must be a **human in the loop**. […] Contributors are expected to **be transparent and label contributions that contain substantial amounts of tool-generated content** … use a commit message trailer like Assisted-by: <name of code assistant>."

> "Pull request descriptions must always be human-written. […] For other textual communication, the use of substantially AI-assisted text is allowed, but must be clearly labelled, and separated from human-written text."
> — Policy for textual communication (added 2026-12-04)

## Notes
Closest existing policy to this project's draft schema (disclosure + attestation + trailer mechanism). Three v0.2 signals: (1) **agent vs. human-using-AI** as distinct policy subjects; (2) scope carve-outs by issue label (good-first-issue reserved for human learning); (3) explicit coverage of *review comments* as a contribution class. **Added 2026-12-04:** (4) a code-versus-text asymmetry — liberal for code, strict for prose; (5) *labelling and separation inside the text itself* (e.g. a collapsed block) as a disclosure mechanism distinct from a trailer or template field; (6) an explicit carve-out for translation and proofreading, which matters for non-native English contributors.
