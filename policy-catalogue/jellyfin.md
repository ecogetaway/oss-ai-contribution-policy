# Jellyfin — AI-contribution policy (catalogue entry)

- **Project:** [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin) — the policy applies to "all of our official projects and community spaces"
- **Policy location:** [Jellyfin docs — LLM/"AI" Policies](https://jellyfin.org/docs/general/contributing/llm-policies/) ([source](https://github.com/jellyfin/jellyfin.org/blob/bef6e2d2f360557a221d7d8382156e4b62bf2d2b/docs/general/contributing/llm-policies.md), pinned to [`bef6e2d`](https://github.com/jellyfin/jellyfin.org/commit/bef6e2d2f360557a221d7d8382156e4b62bf2d2b)), added 2026-01-19 in [jellyfin/jellyfin.org#1729](https://github.com/jellyfin/jellyfin.org/pull/1729) and last edited 2026-01-23 (typo fix)
- **Captured on:** 2026-12-13 (live page and `master` source both match the pinned commit)

**In one sentence:** AI must not write anything posted as project communication, except a disclosed LLM-assisted translation; LLM-assisted code is allowed only under quality gates that leave the contributor responsible for understanding, testing and defending it.

## Policy substance (mapped to schema fields)

| Schema field | This project's position |
| --- | --- |
| stance (code) | restricted — LLM assistance is allowed, but "pure 'vibe coding' will be rejected", "you are responsible for what you commit", and the change must be explainable and testable by the contributor |
| stance (documentation) | not stated separately; documentation changes fall under the code-contribution rules and the communication prohibition for PR bodies |
| stance (direct communication: issues, feature requests, PR bodies and comments, forum/chat) | prohibited — "LLM output is expressly prohibited for any direct communication"; the output must be the contributor's "own words", "not a verbatim dump of an LLM's output" |
| stance (translations) | allowed with disclosure — the sole stated exception, for "LLM-assisted translations" when conveying intent in English is difficult; the contributor must note it explicitly and, if possible, post the original language too |
| stance (media) | not addressed |
| stance (community-shared tools and clients) | unrestricted to build, but "Any primarily-LLM-developed projects should be **clearly marked as such**" when shared; community members are told not to report them "on that basis alone" |
| disclosure required? mechanism? | Per-asset, not uniform. Translation: an explicit note in the post, with a suggested sentence ("I have translated this from MyLanguage with an LLM"). Shared third-party tools: a clear marker. Code: no tool/role disclosure; instead the PR body must explain "what is being changed and why" in the contributor's own words |
| attestations required | understands-change, reviewed-output and ran-tests in substance: "You must review the output", be able to explain it, test the changed functionality, and implement or discuss review feedback yourself |
| enforcement | Closure/deletion of offending posts; code rejected when it "looks terrible" or cannot be explained; "The final discretion always lies with the reviewers"; license or attribution abuse can bring a ban from the organisation and community |
| first-time contributors | No separate AI-specific gate documented |

## Verbatim excerpt

> "LLM output is **expressly prohibited** for any direct communication, including the following:
> * issues or comments
> * feature requests or comments
> * pull request bodies or comments
> * forum/chat/etc. posts or comments"

> "In short, if you are posting **any** of those things, the output must be your own words, explanation, description, etc., not a verbatim dump of an LLM's output. We expect you to understand what you're posting. Violating this rule will result in closure/deletion of the offending item(s)."

> "An exception will be made for **LLM-assisted translations** if you are having trouble accurately conveying your intent in English. Please explicitly note this ("I have translated this from MyLanguage with an LLM") and, if possible, post in your original language as well."

> "LLM code contributions are subject to more granularity below, but the general principle is that "pure 'vibe coding' will be rejected" and "you are responsible for what you commit"."

> "You must **review the output** and be able to **explain** in the PR body - **without** LLM output as noted above - **what is being changed and why**."

> "If **you can't explain** what the LLM did, we are **not interested** in the change."

> "The **final discretion always lies with the reviewers**. If your PR is not capable of being reasonably reviewed, for any reason (over-complexity, size, squashed commits, etc.) it will be rejected, and this goes just as much for non-LLM-assisted PRs as it does for LLM-assisted PRs."

## Notes

**The communication rule regulates authorship, not tool use.** The prohibition is on LLM output standing in for the contributor's own words, and the policy's test is whether the contributor understands what they posted. That is closer to the schema's `understands-change` attestation than to a binary disclosure field, and the one sanctioned LLM-written post is translation, disclosed in a prescribed form. The v0.1 schema has no way to express "AI text allowed only as a labeled translation of your own intent", nor a per-venue split where PR bodies are prohibited but code is merely restricted.

**Code is governed by a quality-gate list rather than a stance.** Concise scope, small commits, no LLM metafiles, clean formatting, tested changes, ability to absorb review feedback, and in-depth understanding for features or refactors are all review criteria. They are process obligations the schema cannot express, and they attach to the PR as a whole, not to whether AI touched it. The policy explicitly says the same rejection applies to non-LLM-assisted PRs.

**Third-party projects are in scope.** The policy also regulates how community members share LLM-developed tools and clients, including a disclosure marker for primarily-LLM-developed projects and a rule against anti-LLM "witch hunts". This extends the policy beyond contributions to official repositories, a scope distinction no schema field captures.
