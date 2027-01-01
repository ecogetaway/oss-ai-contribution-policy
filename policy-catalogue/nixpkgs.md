# NixOS/nixpkgs - AI-contribution policy (catalogue entry)

- **Project:** [NixOS/nixpkgs](https://github.com/NixOS/nixpkgs)
- **Policy location:** [CONTRIBUTING.md section "Automation/AI policy"](https://github.com/NixOS/nixpkgs/blob/master/CONTRIBUTING.md#automationai-policy) ([pinned at `7104862`](https://github.com/NixOS/nixpkgs/blob/710486257bac2a5bc1913b4377f6c60c314a32d2/CONTRIBUTING.md#automationai-policy), the last commit to touch the file, 2026-12-09, itself amending the AI policy; the policy text there is byte-identical to master at capture time).
- **Captured on:** 2026-12-20

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | disclosed-allowed: AI and other automation are permitted for code if a responsible person reviews the output before submission and any non-trivial use is disclosed. Vibe coding without review is explicitly not permitted. |
| stance (documentation) | same as code: contributions explicitly include documentation. |
| stance (translations) | exempt in part: machine translation need not be understood and is exempt from the prose ban, but responsibility and disclosure still apply, and including the original untranslated text is encouraged. |
| stance (media) | unstated |
| stance (communication) | stricter than code: prose in comments, issues, pull request descriptions, reviews, and commit message bodies after the first line must not contain LLM output at all, subject to exemptions. The policy covers GitHub comments, Matrix messages, and Discourse posts. |
| disclosure required? mechanism? | Yes. For LLM tooling used for commits, disclosure must be an `Assisted-by:` git commit trailer naming the tool and the primary model and version; `Co-authored-by:` explicitly does not count. Other tooling and contribution types may use any adequate form; pull request summaries and review comments must be disclosed separately to commits. |
| attestations required | accountability and understanding in substance: the contributor must establish a reasonable understanding of the contribution and confidence in automated output before submission, is accountable for it, and must answer questions about it without forwarding messages back and forth to automated tools. |
| enforcement | Soft-first escalation: bystanders are asked to politely point to the policy assuming good faith; a contribution clearly in violation can be closed or hidden, preferably after giving the contributor a chance to fix it. Deliberate violations are treated as breaking the Code of Conduct clause against wasting time with low-quality contributions, and repeated violations are grounds for moderation action. |
| first-time contributors | No AI-specific gate or treatment; nothing in the policy distinguishes newcomers. |

## Verbatim excerpt
> "Every contribution to Nixpkgs and related development venues, including code, documentation, and communication on GitHub and Matrix, must have a **responsible person in the loop** who is accountable for that contribution and reviews it before submission, and must **transparently disclose** any non‐trivial use of automation to produce it, including but not limited to LLM‐based AI tools."

> "As the inner workings of LLM‐based AI tools cannot be sufficiently understood at present, only the latter two options are available when those are used; vibe coding without review is not permitted."

> "In general, and subject to the exemptions below, prose in comments, issues, pull request descriptions, and reviews, as well as in commit message bodies (after the first line), must not contain LLM output."

> "In the case of LLM‐based AI tooling used for commits, this **must** be in the form of an `Assisted-by:` Git commit trailer, including at least the tool name and the primary model name and version used for the contribution."

> "If a contribution is clearly in violation of the policy (e.g. the contributor admits it was not followed, or there are AI tool attributions that do not meet our required format), it can be closed or hidden, preferably after informing the contributor of the policy and giving them a chance to address the violations."

## Notes
The v0.1 schema cannot express most of what makes this policy distinctive. It regulates automation generally, not just AI: LLM-based tools and hand-written scripts share one regime, with LLMs singled out only where their opacity blocks the trust-the-tooling-logic path. Its disclosure mechanism is unusually specific, a mandatory `Assisted-by:` trailer with the model version, and the schema has no field for mechanism detail beyond a boolean. The stance is split in a way the schema's per-artifact rows do not capture: automation-assisted code is fine if reviewed and disclosed, while LLM output in prose is banned outright even when reviewed, with fine-grained exemptions (machine translation, commit subject lines, draft PRs, LLM-triggered reviews the author summarises in their own words). The scope also extends beyond the repository to Matrix and Discourse venues, which the schema does not model. Finally, the explicit note that `Co-authored-by:` does not satisfy disclosure is a direct response to how git trailers are used in practice, and worth a dedicated mechanism enum in v0.2.
