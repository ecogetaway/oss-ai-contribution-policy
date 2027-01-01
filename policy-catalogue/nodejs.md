# nodejs/node — AI-contribution policy (catalogue entry)

- **Project:** [nodejs/node](https://github.com/nodejs/node)
- **Policy location:** [doc/contributing/ai-guidelines.md](https://github.com/nodejs/node/blob/4215cc35e25c44f9f4fea5a4541afc862db7ef0a/doc/contributing/ai-guidelines.md) (referenced from [CONTRIBUTING.md](https://github.com/nodejs/node/blob/4215cc35e25c44f9f4fea5a4541afc862db7ef0a/CONTRIBUTING.md#ai-use-policy-and-guidelines) and [AGENTS.md](https://github.com/nodejs/node/blob/33204a0e3e6205ed9946e14d9e5712a88c95db8a/AGENTS.md); AGENTS.md adds agent-specific rules)
- **Captured on:** 2026-12-31

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | disclosed-allowed: AI tools are not prohibited, but AI-generated contributions must be disclosed and personally verified by the contributor |
| stance (docs / translations / media) | general policy applies to contributions and communications; grammar/spell-check tools are acceptable; AI-generated communication text must not be pasted as-is |
| disclosure required? mechanism? | yes (when contribution is AI-generated): disclose use of such tools and what the contributor did to personally verify the generated output; no fixed template/mechanism stated |
| attestations required | contributor must take full responsibility, understand/test/verify the work, and be able to explain value proposition and implementation during review; disclosure is not a disclaimer; commits must be signed off by the human user (DCO); agent sign-off/co-author is prohibited |
| enforcement on non-disclosure | not separately spelled out; AI-generated code not personally understood/tested/verified is subject to closure without additional review; repeated low-quality or dishonest automated assistance may lead to blocking; agent-rule violations may lead to immediate PR closure, tool/account blocking, and reports to platforms |
| first-time contributors | new Node.js contributors should avoid using AI agents to interact with the project; "good first issue" fixes must not be automated with AI |

## Verbatim excerpt
> "The Node.js project does not prohibit the use of AI tools in contributions, but when the contribution is generated with AI, the contributor should disclose the use of such tools, and what the contributor does to personally verify the generated output. The changes submitted to the Node.js code base must still satisfy the project's [Developer's Certificate of Origin][] and licensing requirements."
>
> "Contributors who choose to submit changes generated with AI must be able to explain the value proposition and the implementation of their contributions during the review process. Disclosure about the use of AI does not serve as a disclaimer of this responsibility. Pull requests with AI-generated code that the contributor has not personally understood, tested, and verified waste collaborator time and will be subject to closure without additional review."
>
> "Pull requests must not be opened by automated tooling, unless specifically approved in advance by the project."
>
> "It's prohibited to use AI to automate fixes to issues marked as \"good first issue\". These issues are meant to help new human contributors, not an AI, learn about the code base and the contribution processes."

## Notes
Node.js splits policy across `ai-guidelines.md` (general contribution/communication rules) and `AGENTS.md` (agent/automation rules). The schema can express the main disclosure/attestation/enforcement points, but it does not cleanly capture: "approved-in-advance" automation exceptions, the "good first issue" AI ban, or the agent-specific prohibition on unsupervised PRs/issues/comments. Also the disclosure duty is clear ("should disclose") but there is no required PR template field/mechanism.
