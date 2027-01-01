# torvalds/linux — AI-contribution policy (catalogue entry)

- **Project:** [torvalds/linux](https://github.com/torvalds/linux)
- **Policy location:** [Documentation/process/coding-assistants.rst](https://github.com/torvalds/linux/blob/1e035297ffdadf2184c3c773b8c098e372324aaf/Documentation/process/coding-assistants.rst) and [Documentation/process/generated-content.rst](https://github.com/torvalds/linux/blob/1e035297ffdadf2184c3c773b8c098e372324aaf/Documentation/process/generated-content.rst)
- **Captured on:** 2026-12-20, pinned to [`1e035297ffda`](https://github.com/torvalds/linux/commit/1e035297ffdadf2184c3c773b8c098e372324aaf)

**In one sentence:** AI assistance is permitted with transparency in cover letters and changelogs, but only humans may sign off the DCO, the human submitter is fully responsible for reviewing and defending all AI-generated code, and AI assistants must follow a prescribed bug-finding-and-fixing procedure.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | disclosed-allowed — no prohibition on AI-generated code, but transparency about tool origin is required and the human submitter takes full responsibility |
| stance (docs / translations / media) | disclosed-allowed — generated changelogs and translations are explicitly listed as in-scope examples requiring disclosure; trivial tweaks (grammar fixes, identifier completion, reformatting) are out of scope |
| disclosure required? mechanism? | Yes — free-form transparency in cover letters and changelogs (what tools, what inputs/prompts, which portions affected, how tested). There is no fixed tag: the `Assisted-by` trailer was added 2025-12-23, simplified 2026-07-01, and removed on 2026-10-13 ([`1e035297ffda`](https://github.com/torvalds/linux/commit/1e035297ffdadf2184c3c773b8c098e372324aaf)) after the 2026 Maintainers Summit |
| attestations required | understands-change and reviewed-output in substance, enforced through the DCO: only humans may add Signed-off-by, and the submitter must review all AI-generated code and "be able to defend everything you submit" |
| enforcement on non-disclosure | Maintainer discretion: treat normally, reject outright, demand extra testing or scrutiny, or deprioritize; "maintainers are entitled to reject your series without detailed review" if the submitter cannot defend the code |
| first-time contributors | Unstated — no special provisions; AI tools must follow the standard development process like everyone |

## Verbatim excerpt
> "AI agents MUST NOT add Signed-off-by tags. Only humans can legally certify the Developer Certificate of Origin (DCO). The human submitter is responsible for: Reviewing all AI-generated code / Ensuring compliance with licensing requirements / Adding their own Signed-off-by tag to certify the DCO / Taking full responsibility for the contribution"
> — coding-assistants.rst

> "Second, when making a contribution, be transparent about the origin of content in cover letters and changelogs. […] You are expected to understand and to be able to defend everything you submit. If you are unable to do so, then do not submit the resulting changes. If you do so anyway, maintainers are entitled to reject your series without detailed review."
> — generated-content.rst

## Notes
The kernel is unusual in writing documentation addressed directly at the AI tools themselves (a nine-step mandatory procedure for bug finding and fixing, including "the assistant must never send anything itself"), rather than only at human contributors — the schema has no field for policy-as-agent-instructions. The removal of the `Assisted-by` tag in October 2026 is a v0.2 signal: a disclosure mechanism was tried, found noisy (per the removal commit, roughly 10% of non-merge commits carried it), and dropped in favour of free-form narrative disclosure in cover letters. Also unexpressible in v0.1: explicit scope carve-outs by triviality of tool use (spellcheck, boilerplate completion, clang-format exempt), and detection/testing of the bug by a tool being part of what must be disclosed, not just code authorship.
