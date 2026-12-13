# python/cpython — AI-contribution policy (catalogue entry)

- **Project:** [python/cpython](https://github.com/python/cpython)
- **Policy location:** [getting-started/ai-tools.rst](https://github.com/python/devguide/blob/52ba058bb7eabd43da9814c4c28d02fde8153c02/getting-started/ai-tools.rst) in python/devguide, pinned to `52ba058` (10 December)
- **Captured on:** 2026-12-13

**In one sentence:** Disclosure of AI use is appreciated but not required; `easy` issues are reserved for human-only contributors, and all submissions must be reviewable and explainable in the contributor's own words.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | restricted — disclosure is only "appreciated, while not required"; AI assistance is allowed for other contributions when reviewed and explainable in the author's own words, but `easy` issues are reserved for contributors working without AI assistance |
| stance (documentation) | restricted — same review and explainability requirement and `easy` carve-out (which covers documentation); "supplementing contributor knowledge for code, tests, and documentation" is listed as an acceptable use |
| stance (translations) | unstated — the policy does not state a translations stance; instead it lists "assistance with writing comments, especially in a non-native language" as an acceptable use |
| stance (media) | unstated — the policy does not address media |
| disclosure required? mechanism? | appreciated (not required); be prepared to explain how the tool was used and what changes it made |
| attestations required | understood-change and reviewed-output: contributor must review AI output in detail and be able to explain proposed changes in their own words |
| enforcement | Specified process: maintainers may apply `AI-needs-explanation` (the issue or PR stays open; the author replies in their own words explaining the change or issue and how they checked it is correct) or `AI-guidelines-not-met` (the issue or PR is closed; the author may reply if they think the maintainers misunderstood); maintainers close AI-assisted PRs addressing `easy` issues, may close unproductive issues and PRs without explanation, and may block contributors who repeatedly open unproductive issues or PRs. For other contributions, AI use alone does not warrant labeling or closure |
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
> "Assistance with writing comments, especially in a non-native language"
>
> "Maintainers may close issues and PRs that are not useful or productive, without explanation, regardless of whether AI tools were used or not."
>
> "If a contributor repeatedly opens unproductive issues or PRs, they may be blocked from contributing to the project because it is disruptive and disrespectful of the maintainers time."
>
> ":gh-label:\`AI-needs-explanation\`: the issue or PR stays open. Reply in your own words: explain what the change does or what the issue is about, and describe how you checked that it is correct."
>
> ":gh-label:\`AI-guidelines-not-met\`: the issue or PR is closed. If you think we misunderstood your contribution, reply on the issue or PR."
>
> — Guidelines for using AI tools, Python Developer's Guide (getting-started/ai-tools.rst), pinned to `52ba058`

## Notes
The policy ties disclosure to explainability rather than declaration — code and documentation are restricted (disclosure is only appreciated, not required, and `easy` issues are carved out), while translations and media are unstated as stances; the acceptable-use quote about writing comments in a non-native language is not a translations stance. Key v0.2 signals: (1) **explainability as the compliance mechanism** rather than mandatory disclosure; (2) **`easy` issue carve-out** reserving beginner labels for human-only contributions; (3) responsibility rests on the submitter regardless of AI use; and (4) a specified label-and-close enforcement process (`AI-needs-explanation` stays open, `AI-guidelines-not-met` closes), plus closing unproductive issues/PRs and blocking repeat cases. The policy's emphasis on the contributor's ability to explain changes in their own words is a distinct governance approach from disclosure-required schemas.
