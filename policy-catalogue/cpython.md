# python/cpython — AI-contribution policy (catalogue entry)

- **Project:** [python/cpython](https://github.com/python/cpython)
- **Policy location:** [getting-started/ai-tools.rst](https://github.com/python/devguide/blob/main/getting-started/ai-tools.rst) in python/devguide
- **Captured on:** 2026-12-13

**In one sentence:** AI use is appreciated but not required to disclose; `easy` issues are reserved for human-only contributors, and all submissions must be reviewable and explainable in the contributor's own words.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | disclosed-allowed — "discretion, good judgment, and critical thinking are the foundation of all good contributions"; AI code accepted if reviewed |
| stance (documentation) | disclosed-allowed — same review requirement as code |
| stance (translations) | disclosed-allowed — "assistance with writing comments, especially in a non-native language" is explicitly acceptable |
| stance (media) | unrestricted |
| disclosure required? mechanism? | appreciated (not required); be prepared to explain how the tool was used and what changes it made |
| attestations required | understood-change and reviewed-output: contributor must review AI output in detail and be able to explain proposed changes in their own words |
| enforcement | Not specified as a sanction; framed as review-worthiness and accountability; AI-assisted PRs on `easy` issues are closed |
| first-time contributors | Welcome, but `easy` issues reserved for contributors working without AI assistance |

## Verbatim excerpt
> "The person submitting an issue or PR is responsible for its content, regardless of whether AI tools were used in its creation."
>
> "Authors must review the work done by AI tooling in detail to ensure it actually makes sense before proposing it as a PR or filing it as an issue."
>
> "We expect PR authors and those filing issues to be able to explain their proposed changes in their own words."
>
> "Disclosure of the use of AI tools in the PR description is appreciated, while not required. Be prepared to explain how the tool was used and what changes it made."
>
> "Issues labeled :gh-label:\`easy\` are reserved for contributors working without AI assistance."
>
> — Guidelines for using AI tools, Python Developer's Guide (getting-started/ai-tools.rst)

## Notes
The policy ties disclosure to explainability rather than declaration — a single stance for all asset classes with "appreciated, not required" disclosure. Key v0.2 signals: (1) **explainability as the compliance mechanism** rather than mandatory disclosure; (2) **`easy` issue carve-out** reserving beginner labels for human-only contributions; (3) responsibility rests on the submitter regardless of AI use. The policy's emphasis on the contributor's ability to explain changes in their own words is a distinct governance approach from disclosure-required schemas.
