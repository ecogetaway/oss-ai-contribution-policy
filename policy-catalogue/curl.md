# curl/curl — AI-contribution policy (catalogue entry)

- **Project:** [curl/curl](https://github.com/curl/curl)
- **Policy location:** [docs/CONTRIBUTE.md § "On AI use in curl"](https://github.com/curl/curl/blob/master/docs/CONTRIBUTE.md) (added 2025-05-15; [pinned copy](https://github.com/curl/curl/blob/7e1001bcd69967707cf6fee9e71fc10dd244d509/docs/CONTRIBUTE.md)); [docs/BUG-BOUNTY.md](https://github.com/curl/curl/blob/master/docs/BUG-BOUNTY.md) ([pinned copy](https://github.com/curl/curl/blob/ed7bf43a08e250e1946acfc66ff1e1437b26c218/docs/BUG-BOUNTY.md))
- **Captured on:** 2026-07-11 · **re-verified:** 2026-12-06 (no change since the capture: CONTRIBUTE.md last changed 2026-05-27, BUG-BOUNTY.md 2026-03-10)
- **Compared with other projects:** [AI contribution policies compared](https://oss-infrastructure-initiative.netlify.app/ai-contribution-policies-compared)

**In one sentence:** AI-assisted code is accepted if it meets every normal requirement, but anyone who used AI to find a problem must say so in the report and verify it themselves first, and people who submit made-up reports are banned.

> **Update, 2026-12-06 (re-verified at source).** The policy text has not changed since this entry was captured. Re-reading it in full showed this entry was incomplete and, in two places, stronger than the source. Corrected: (1) **disclosure** is required for security reports and other issues found with an AI tool, **not** for pull requests; (2) curl says it is "*rarely* a good idea" to paste an AI-generated report and asks reporters to write it themselves, which is advice, not a rule that the write-up "must be human-authored"; (3) added the immediate ban for fabricated reports, the pull request guidance, and the section on translation tools, all of which were in the policy at capture.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | unrestricted (no disclosure expected) — "We can accept code written with the help of AI," if it meets coding standards, documentation, test and all normal requirements. No disclosure rule for pull requests; instead: "if someone can spot that the contribution was made with the help of AI, you have more work to do" |
| stance (security reports and other issues) | disclosed-allowed with a heightened duty: AI-assisted findings must be disclosed and verified by the reporter before submission |
| stance (translation) | unrestricted, and encouraged — translation services that help people write in a non-native language are welcomed; mentioning the tool is suggested, not required |
| disclosure required? mechanism? | For reports and issues only: "you **must** make sure to reveal this fact in your report." For translations: optional ("you may want to consider mentioning that you used such a tool") |
| attestations required | Manual verification, in substance: "double-check the findings carefully … validate that the issues are indeed existing"; for pull requests, the author confirms they may distribute the content, "independent if AI is used or not" |
| enforcement | "We ban users immediately who submit made up fake reports to the project." The bug bounty ended at the end of January 2026, to remove the incentive to "find and make up 'problems' in bad faith" |
| first-time contributors | No special gate documented |

## Verbatim excerpt
> "If you asked an AI tool to find problems in curl, you **must** make sure to reveal this fact in your report." — CONTRIBUTE.md
>
> "We can accept code written with the help of AI into the project, but the code must still follow coding standards, be written clearly, be documented, feature test cases and adhere to all the normal requirements we have." — CONTRIBUTE.md
>
> "Translation services help users write reports, texts and documentation in non-native languages and we encourage and welcome such contributors and contributions." — CONTRIBUTE.md
>
> "The curl project does not offer any rewards for reported bugs or vulnerabilities. […] A bug bounty gives people too strong incentives to find and make up 'problems' in bad faith that cause overload and abuse." — BUG-BOUNTY.md

## Notes
The policy distinguishes **security reports** from code contributions, an asset class the v0.1 schema doesn't have (its classes are code/docs/translations/media). Strong v0.2 signal: `reports` (or `issues`) should be a first-class stance target, since for curl that's where the flood hit. Full case study: [../case-studies/curl-bug-bounty-closure.md](../case-studies/curl-bug-bounty-closure.md). **Added 2026-12-06:** (1) curl's disclosure rule is scoped by contribution type (reports yes, pull requests no), so a single `disclosure: required` flag would misdescribe it; (2) curl is one of the few policies that **welcomes machine translation** and explains why a translator might mention the tool: so that maintainers don't "wrongly dismiss translated texts as AI slop". That matters for contributors writing in a second language.
