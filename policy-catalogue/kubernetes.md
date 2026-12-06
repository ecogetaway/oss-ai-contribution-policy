# kubernetes/kubernetes — AI-contribution policy (catalogue entry)

- **Project:** [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)
- **Policy location:** [kubernetes.dev — Contributing to Kubernetes § AI Guidance](https://www.kubernetes.dev/docs/guide/contributing/#ai-guidance) ([source](https://github.com/kubernetes/community/blob/33d9c7d9aed35934c37be265f41ea5d240173ab8/contributors/guide/contributing.md#ai-guidance)); until 2026-12-03 it was in the [pull request guide](https://www.kubernetes.dev/docs/guide/pull-requests/#ai-guidance), which now links to it
- **Captured on:** 2026-07-16 · **re-verified:** 2026-12-06 (pinned to [`33d9c7d`](https://github.com/kubernetes/community/blob/33d9c7d9aed35934c37be265f41ea5d240173ab8/contributors/guide/contributing.md))
- **Compared with other projects:** [AI contribution policies compared](https://oss-infrastructure-initiative.netlify.app/ai-contribution-policies-compared)

**In one sentence:** AI help is allowed for pull requests and issues if you say so in the description, but AI co-author trailers, AI-written commit messages and large AI-generated PRs are not, and you must answer reviewers yourself.

> **Update, 2026-12-06 (re-verified at source).** On 2026-12-03 Kubernetes moved its AI guidance from the pull request guide to the main contributing page ([kubernetes/community#9262](https://github.com/kubernetes/community/pull/9262)), so that it is "scoped wider than pull requests or issues". Three changes in substance: (1) the rules now cover **issues** as well as pull requests, with an example disclosure line for issues; (2) the review rule is softer: responses must be written "without relying **solely** on AI tools" (previously "without relying on AI tools"), and it now covers issue comments too; (3) a PR *or issue* is closed if the author does not engage directly with reviewers. The trailer ban, the commit-message ban and the large-PR ban are unchanged.
>
> **A correction to this entry.** The enforcement row previously said that undisclosed AI use found in review is grounds for closure. The policy has never said that. It closes a PR when the author cannot explain a change, or does not engage directly with reviewers. The row now says only that.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code, pull requests) | disclosed-allowed — "Using AI tools to help write your pull request or issue is acceptable," subject to disclosure and author accountability |
| stance (issues) | disclosed-allowed since 2026-12-03, same disclosure rule as pull requests |
| stance (commit messages) | prohibited — "Large AI generated PRs and AI generated commit messages are not allowed" |
| stance (review and issue comments) | restricted — responses must be written "without relying solely on AI tools" (since 2026-12-03; before, "without relying on AI tools") |
| disclosure required? mechanism? | Yes: a plain statement in the PR or issue description, e.g. "This PR was written in part with the assistance of generative AI." Commit trailers are **not** an accepted mechanism: `assisted-by`, `co-developed` and AI co-authors are banned |
| attestations required | Authorship in substance: the author must verify the changes before submitting and be able to explain every change when asked |
| enforcement | Closure: "if you cannot explain why a change was made, the PR will be closed"; "If you do not engage directly with reviewers, the PR or issue will be closed" |
| first-time contributors | No separate gate; the first-contribution guide links to the same guidance |

## Verbatim excerpt
> "Using AI tools to help write your pull request or issue is acceptable, but as the author, you are responsible for understanding and explaining your changes and interacting with reviewers. If you used AI tools in preparing your PR or issue, you must disclose this in the description of your PR or issue."
>
> "Listing AI tooling as a co-author, co-signing commits using an AI tool, or using the `assisted-by`, `co-developed` or similar commit trailer is not allowed."
>
> "When responding to review or issue comments, you must do so without relying solely on AI tools. Reviewers want to engage directly with you, not with generated responses. If you do not engage directly with reviewers, the PR or issue will be closed."

### Superseded wording (until 2026-12-03)
> "Using AI tools to help write your PR is acceptable, but as the author, you are responsible for understanding every change. If you used AI tools in preparing your PR, you must disclose this in the description of your PR."
>
> "When responding to review comments, you must do so without relying on AI tools."

## Notes
Kubernetes explicitly bans the commit-trailer disclosure pattern (`assisted-by`/`co-developed`) that Fedora's policy explicitly recommends, and that LLVM and llama.cpp ask for: direct evidence that "how to disclose" is unsettled across the ecosystem, not just "whether to disclose." The policy also reaches past the PR itself to the review conversation, which the v0.1 schema doesn't capture (it models the contribution artifact, not the ongoing review conversation): a strong v0.2 signal for a `review-interaction` stance field, separate from `code`/`docs`. **Added 2026-12-06:** (1) the move from "without relying on AI tools" to "without relying *solely* on AI tools" shows that a review-interaction rule needs degrees, not a yes/no; (2) issues joined pull requests as a covered contribution type, the same widening LLVM made on 2026-12-04.
