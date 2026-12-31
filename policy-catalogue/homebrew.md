# Homebrew/brew - AI-contribution policy (catalogue entry)

- **Project:** [Homebrew/brew](https://github.com/Homebrew/brew)
- **Policy location:** [Responsible AI Usage](https://github.com/Homebrew/brew/blob/f7e800df2575f5e94ab797195355b99e613769f1/docs/Responsible-AI-Usage.md) ([rendered guide](https://docs.brew.sh/Responsible-AI-Usage)), the operative rules in [CONTRIBUTING.md](https://github.com/Homebrew/brew/blob/f7e800df2575f5e94ab797195355b99e613769f1/CONTRIBUTING.md#artificial-intelligencelarge-language-model-aillm-usage), the [pull request template](https://github.com/Homebrew/brew/blob/f7e800df2575f5e94ab797195355b99e613769f1/.github/PULL_REQUEST_TEMPLATE.md), and the repeated rules in [How to Open a Homebrew Pull Request](https://github.com/Homebrew/brew/blob/b9c72fa85fa69cdb9a20f36c7d931b8da61d3aa2/docs/How-To-Open-a-Homebrew-Pull-Request.md#artificial-intelligencelarge-language-model-aillm-usage)
- **Agent guidance:** [AGENTS.md](https://github.com/Homebrew/brew/blob/3fce8992e241fda7ffd67a57592b91bcfe198ce8/AGENTS.md)
- **Captured on:** 2026-12-31 (sources pinned to the last commits touching each file: `f7e800d` for the policy, guide and PR template; `b9c72fa` for the PR walkthrough; `3fce899` for agent guidance)

**In one sentence:** AI/LLM help is allowed for issues and pull requests when it is disclosed and personally reviewed; every commit must retain a human author or co-author, maintainer questions must be answered without AI, and non-maintainers may keep only one AI-assisted PR open.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | disclosed-allowed, with conditions: AI/LLM-assisted issues and PRs must be disclosed and personally reviewed; every commit must retain a human author or `Co-authored-by`, and the review conversation must be handled personally |
| stance (documentation) | same as code: "AI/LLM generated code, prose, etc. content" must be reviewed before requesting Homebrew review |
| stance (translations) | unstated |
| stance (media) | unstated |
| stance (issues and PR communication) | initial issues and PRs may be AI/LLM-assisted with disclosure; after that, answers to maintainer questions and PR review comments must come from the contributor without AI/LLM |
| disclosure required? mechanism? | Yes. The initial issue or PR must disclose that AI/LLM was used and name the tool/model/etc.; for a PR, the template asks how AI was used and how the changes were verified. This is a PR-template/body declaration, not a commit-trailer requirement. AI attribution is allowed alongside a human author or human `Co-authored-by`, never as the only attribution |
| attestations required | `reviewed-output`, `understands-change`, `manual-verification` and `ran-tests` in substance: read, run and test the AI output, make sure you understand it, run `brew lgtm`, and answer maintainer questions without AI |
| enforcement | The `Commit Style` workflow runs `Homebrew/actions/check-commit-format`, which fails commits whose author and every `Co-authored-by` match its AI-identity pattern. AI-only commits are rejected. PRs for hypothetical edge-case fixes are closed. Non-maintainers may have only one AI-assisted/generated PR open. Contributors who become unable or unwilling to meet the conditions are told to close their issue or PR |
| first-time contributors | No dedicated prohibition; the one-open-AI-assisted-PR limit applies to non-maintainers. The Responsible guide says an `AGENTS.md` update is acceptable in a third or later PR, not a first PR |
| agent-specific rules | `AGENTS.md` tells coding agents to inspect the diff, run Homebrew verification, fill the PR template, and never add `Co-Authored-By` or other AI attribution trailers. Its attribution rule conflicts with the human-facing policy below |

## Verbatim excerpt

> We allow you to create issues and pull requests with AI/LLM with the following requirements (see [Responsible AI Usage](https://docs.brew.sh/Responsible-AI-Usage) for the principles behind them):
>
> * You must disclose in the initial issue or pull request that you used AI/LLM and what tool/model/etc. you used.
> * You must review all AI/LLM generated code, prose, etc. content before you ask anyone in Homebrew to review it for you.
> * You must attribute every commit to at least one human author or `Co-authored-by` co-author; attribution to AI/LLM is only allowed alongside them.
> * You must answer all maintainer questions and pull request review comments yourself, without using AI/LLM.
> * Unless you are a maintainer, you may only have one AI-assisted/generated pull request open at a time.
> * If you reach the point where you feel unwilling or unable to do the above, please close your issue or pull request.
>
> -- `CONTRIBUTING.md`, lines 41-48

> AI is not responsible for its output: you are responsible for the output of the AI tools you use.
> A pull request with your name on it is your work regardless of how much of it an AI wrote.
> Every commit must have a human author or `Co-authored-by` co-author: commits attributed only to AI tools are rejected.
> You may credit an AI tool alongside them but must still disclose its involvement in the pull request description.
>
> Verify AI output for correctness as you would that of an avatarless GitHub user with no previous contributions.
> Read it, run it, test it and make sure you understand it.
>
> Do not ask other humans to review your AI-generated code until you have reviewed it yourself.
> This is already a requirement in our [Contributing guide](https://github.com/Homebrew/brew/blob/HEAD/CONTRIBUTING.md#artificial-intelligencelarge-language-model-aillm-usage): you must review all AI/LLM-generated content before asking anyone in Homebrew to review it.
>
> Answer maintainer questions and pull request review comments yourself without using AI/LLM.
> Reviewers need to engage directly with the person responsible for the contribution.
>
> -- `docs/Responsible-AI-Usage.md`, lines 29-41

> Don't ask an AI tool to "find a bug and fix it" in `Homebrew/brew`.
> Use it to help fix a bug you encountered or that another user reported.
> Do not use `brew ruby` in your reproduction steps.
>
> We close pull requests for hypothetical edge cases because reviewing and maintaining those changes takes time away from fixing bugs that affect users.
>
> -- `docs/Responsible-AI-Usage.md`, lines 16-19

## Notes

Homebrew provides a concrete automated mechanism for enforcing human-anchored commit attribution. The [Commit Style workflow](https://github.com/Homebrew/brew/blob/d8f33de5f9154d5bb83cf06fe96b4e83f6bb8263/.github/workflows/commit-style.yml) calls [Homebrew/actions/check-commit-format](https://github.com/Homebrew/actions/blob/adc387859055a3361ce97cd8b835d79563269a3f/check-commit-format/main.mts); the pinned action reads each commit author and every `Co-authored-by` line, tests them against an AI-identity pattern, and fails the commit when every attribution is AI. Its tests explicitly allow an AI co-author alongside a human author. This makes one clause mechanically checkable without deciding whether AI was used, while the truth of disclosure and the contributor's understanding remain attestations.

Four v0.1 schema gaps are visible here: (1) a review-interaction rule ("answer ... yourself without AI/LLM"), separate from the contribution artifact; (2) a per-contributor concurrency limit of one open AI-assisted PR for non-maintainers; (3) a contribution-origin restriction limiting fixes to observed bugs rather than hypothetical AI-discovered edge cases; and (4) audience-scoped precedence. On the last point, `CONTRIBUTING.md` and the Responsible guide allow AI credit alongside a human, and the automated check explicitly accepts that arrangement. The agent-facing `AGENTS.md` nevertheless says, "Never add `Co-Authored-By` or other AI attribution trailers to commits or pull requests." The agent instruction is stricter than the human policy, and the schema cannot say which audience a rule targets or which document wins when they differ.
