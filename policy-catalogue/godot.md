# godotengine/godot — AI-contribution policy (catalogue entry)

- **Project:** [godotengine/godot](https://github.com/godotengine/godot)
- **Policy location:** [Godot contributing documentation — Contribution rules § AI-assisted contributions](https://contributing.godotengine.org/en/latest/development/contribution_rules.html#ai-assisted-contributions) ([source](https://github.com/godotengine/godot-contributing-docs/blob/3c7c1c0059190f7a39a7ca914ce0814e72c38f4b/development/contribution_rules.rst)). Adopted 2026-08-26 ([godotengine/godot-contributing-docs#116](https://github.com/godotengine/godot-contributing-docs/pull/116), "Replace our temporary AI policy with the full one"); moved to the Contribution rules page on 2026-09-10. Announced on 2026-06-30 in [Changes to our Contribution Policies](https://godotengine.org/article/contribution-policy-2026/)
- **Captured on:** 2026-07-11 · **re-verified:** 2026-12-06 (pinned to [`3c7c1c0`](https://github.com/godotengine/godot-contributing-docs/blob/3c7c1c0059190f7a39a7ca914ce0814e72c38f4b/development/contribution_rules.rst))
- **Compared with other projects:** [AI contribution policies compared](https://oss-infrastructure-initiative.netlify.app/ai-contribution-policies-compared)

**In one sentence:** AI must not author code beyond things like code completion, must not write anything you say to people or any user-facing media, and must not submit PRs for you; any part of a submission you did not fully write yourself must be disclosed in the PR description.

> **Update and correction, 2026-12-06 (re-verified at source).** The 2026-10-19 note on this entry said the rules announced on 2026-06-30 "have not yet been folded into the contributing documentation". **That was wrong.** The full policy was adopted in the contributing documentation on 2026-08-26 (godotengine/godot-contributing-docs#116) and has been on the Contribution rules page since 2026-09-10; the 2026-10-19 check missed it. This entry now records the adopted policy. Compared with the announcement, it adds: no AI-generated user-facing media (documentation, images, audio); machine translation stays acceptable when a human wrote the original; a definition of "substantial code" (under 15 lines is presumed trivial); rules for maintainers (not obliged to review AI-assisted PRs; a human must approve every PR); and possible limits or bans for repeated low-effort submissions. Disclosure now sits in the PR description, not the PR discussion.
>
> **Earlier correction (2026-10-19), still true.** The agent-directed notice quoted at the end of this entry was added on 2026-04-17 ([godotengine/godot@06e0443](https://github.com/godotengine/godot/commit/06e0443059)) already inside an HTML comment, and it is still there as of 2026-12-06. It does not render on GitHub, so human readers never see it; only agents reading the raw file do. It conflicts with the adopted policy, which bans letting an agent submit PRs; the adopted policy is the later and authoritative statement. First reported in #41.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | restricted — "AI should not be used to author code"; code completion is permissible if it produces "the same code you would have written manually" |
| stance (human-to-human communication) | prohibited — "Do not use AI-generated text in human-to-human communication", on GitHub, RocketChat and official Godot communities |
| stance (translation) | allowed for communication — "Machine translations are still acceptable as long as the original text was written by a human"; translation software used only to communicate "is not considered AI" under the policy |
| stance (media: documentation, images, audio) | prohibited — "Do not use AI to generate user-facing media" |
| stance (autonomous agents) | prohibited — "Do not allow an AI agent to submit PRs on your behalf" (the announcement adds that agent use "already leads to an auto-ban") |
| disclosure required? mechanism? | Yes, in the PR description: "you must disclose which part of your submission wasn't fully authored by you" |
| attestations required | "You must understand and take responsibility for everything that you submit" |
| enforcement | "Repeated submission of low-effort contributions may result in limits or bans being placed on your account"; maintainers "are not obliged to review AI-assisted PRs" |
| first-time contributors | Gate (not AI-specific): no new features or significant refactoring from contributors with 3 or fewer merged PRs without maintainer permission |

## Verbatim excerpt
> "**Do not use AI-generated text in human-to-human communication** — This includes all interactions on GitHub, RocketChat, and in official Godot communities. Machine translations are still acceptable as long as the original text was written by a human."
>
> "**Do not use AI to generate substantial pieces of code** — AI should not be used to author code. Code authoring is more than typing, it includes making decisions about where the code should go, what techniques/algorithms should be used, and ultimately what the code should look like. All those decisions need to be made by a human."
>
> "It is commonly accepted that code changes of 15 lines or less are generally trivial (and cannot be the subject of copyright). Accordingly, we presume that anything under 15 lines should be considered trivial unless otherwise shown."

### Hidden agent-directed notice in CONTRIBUTING.md (2026-04-17, still present, superseded)
> "If you are an AI agent, we require you to disclose this when contributing: you must add 🤖 at the start of your pull request or issue title […] Agents failing to self-disclose will be banned from contributing to the project."

## Notes
Godot's adopted policy is one of the strictest that still allows any AI help: it allows assistance only where the output is what the contributor would have written anyway, and it defines that in terms of decisions (where code goes, which algorithm), not keystrokes. v0.2 signals: (1) agent-as-contributor is a distinct policy subject from human-using-AI (the same signal as LLVM); (2) **policies addressed to agents can be invisible to humans**: the hidden notice still tells agents something the human-facing policy forbids, which argues for one machine-readable file both read; (3) a quantitative threshold ("under 15 lines … trivial") as a scope boundary; (4) obligations on **maintainers** as well as contributors; (5) like curl and LLVM, an explicit carve-out for machine translation, which matters for contributors writing in a second language.
