# zulip/zulip - AI-contribution policy (catalogue entry)

- **Project:** [zulip/zulip](https://github.com/zulip/zulip)
- **Policy location:** [CONTRIBUTING.md § "AI use policy and guidelines"](https://github.com/zulip/zulip/blob/main/CONTRIBUTING.md#ai-use-policy-and-guidelines) ([pinned at `58e0e8b`](https://github.com/zulip/zulip/blob/58e0e8b51864649630a5bbc5d26137645b1ad67f/CONTRIBUTING.md#ai-use-policy-and-guidelines), the last commit to touch the file, 2026-10-02). The issue's starting point, `docs/contributing/contributing.md`, is now a one-line stub that links to `CONTRIBUTING.md`.
- **Captured on:** 2026-12-13

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | restricted in practice, no disclosure requested: AI tools are explicitly allowed ("You can use any tools that help you understand the Zulip codebase and write good code, including AI tools"), conditioned on the contributor understanding, explaining and testing the change. AI-generated PRs not personally understood and tested are closed without review. |
| stance (documentation) | same as code, with AI-generated code comments discouraged: use an LLM for comments only with a specific prompt, and edit the result. |
| stance (translations) | allowed and encouraged as an aid: spelling, grammar and translation help is explicitly fine, with no disclosure requested. |
| stance (media) | unstated |
| stance (communication / community chat) | AI-generated messages in the Zulip development community are prohibited; LLM-written PR descriptions and review replies are allowed only if the author has read and owns the text. |
| disclosure required? mechanism? | No. The policy asks for no statement that AI was used. The PR template adds a checklist item to confirm the policy was followed, which is a compliance attestation, not a disclosure of tool or role. |
| attestations required | understands-change and manual-verification in substance: "Do not submit an AI-generated PR you haven't personally understood and tested". The PR template also asks for a self-review checklist, a testing description, and coherent commits. |
| enforcement | Closure without review on appearance of violation: "PRs that appear to violate this guideline will be closed without review." A PR closed without review is answered by "Slow down and take time to read through the project's documentation." |
| first-time contributors | Welcome, with a workflow limit unrelated to AI: Zulipbot lets a new contributor claim one issue until their first PRs are merged. No separate AI gate. |

## Verbatim excerpt
> "You can use any tools that help you understand the Zulip codebase and write good code, including AI tools. However, as noted above, you always need to understand and explain the changes you're proposing to make, whether or not you used an LLM as part of your process to produce them."

> "Do not submit an AI-generated PR you haven't personally understood and tested, as this wastes maintainers' time. PRs that appear to violate this guideline will be closed without review."

> "Do not post AI-generated messages in the Zulip development community -- we want to read your own genuine expression of your thoughts. It's fine to use whatever tools you like for help with spelling, grammar, or translation."

## Notes
The policy regulates the quality and ownership of the output, not the provenance of the tools, and the v0.1 schema has no way to say that: there is no disclosure field to leave empty because Zulip never asks the question. Its most distinctive rule targets a channel the schema does not model at all, AI-generated messages in the project's own chat community, and it is stricter there than for code. The PR template's "Followed the AI use policy" checkbox is also a different mechanism from a disclosure line: it attests to compliance rather than naming a tool. A field distinguishing "AI permitted, no disclosure" from "AI permitted if disclosed" would let Zulip and OpenStreetMap sit apart from Ghostty and LLVM.
