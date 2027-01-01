# Policy Catalogue

The empirical base of the standard: existing per-project AI-contribution policies, mapped into one comparable shape. Target: **60+ entries.**

Each entry is one file per project, from [`TEMPLATE.md`](TEMPLATE.md). Adding an entry is the smallest useful contribution to this repository (~15 minutes) and is deliberately structured as a single-file PR — see [CONTRIBUTING.md](../CONTRIBUTING.md).

Why this matters: schema v0.2 keeps only the fields this catalogue proves projects actually need. A field that no real policy expresses is a field we remove. The catalogue is also the honest record of how fragmented the current landscape is — dozens of incompatible, hand-rolled defenses is the problem statement, in data.

**The first 21 in one table** (stance, disclosure rule, verification date, sources): [AI contribution policies compared](https://oss-infrastructure-initiative.netlify.app/ai-contribution-policies-compared).

## Current entries (23 of 60+)

| Project | Stance (code) | Distinctive feature |
| --- | --- | --- |
| [Ghostty](ghostty.md) | disclosed-allowed | Vouch system for first-timers; public denouncement list; media prohibited |
| [LLVM](llvm.md) | disclosed-allowed; PR descriptions human-written only (since 2026-12-04) | `Assisted-by:` trailer; autonomous agents banned; good-first-issue carve-out; since 2026-12-04 other AI-assisted text (issues, comments, RFCs) must be labelled and kept separate, with translation and proofreading exempt |
| [curl](curl.md) | unrestricted for code; disclosed-allowed for security reports | Problems found with AI must be disclosed and verified, and fabricated reports bring an immediate ban; no disclosure rule for pull requests; machine translation welcomed; bug bounty ended Jan 2026 |
| [Godot](godot.md) | restricted; autonomous agents prohibited | Adopted 2026-08-26 (announced 2026-06-30): AI may not author code beyond completion; no AI text in human communication and no AI user-facing media; machine translation allowed; disclose in the PR description |
| [Kubernetes](kubernetes.md) | disclosed-allowed (per-asset split) | AI-assisted PRs and (since 2026-12-03) issues allowed with disclosure; AI-generated commit messages banned; replies to reviewers must not rely solely on AI; explicitly bans the commit-trailer disclosure pattern Fedora recommends |
| [Fedora](fedora.md) | disclosed-allowed | Restricts AI from governance decision-making (Council-approved 2025-10-22). *Corrected 2026-09-25:* the translation encouragement was in the proposal only; the adopted policy (v1.0) exempts grammar and clarity help from disclosure |
| [NetBSD](netbsd.md) | prohibited-unless-escalated | LLM output "presumed tainted"; exception via written core approval |
| [QEMU](qemu.md) | prohibited | Ban derived from DCO/copyright provenance, not quality |
| [servo](servo.md) | prohibited, with exceptions (since 2026-11-18) | Four argued rationales; covers issues and comments; explicit revisit clause; since 2026-11-18 allows minimized test cases, literal translation of your own comment, and private AI review with nothing posted |
| [Gentoo](gentoo.md) | prohibited | Council-voted (2024-04-14); carve-out for packaging AI software |
| [tldraw](tldraw.md) | closed to external PRs | Total pathway closure, AI-pressure-driven, framed as temporary |
| [Rust](rust.md) | adopted 2026-08-05 — ban on creation, experimental tier with disclosure | Now covers six rust-lang repositories (re-verified 2026-09-25); `llm-assisted` label; first quantitative circuit-breaker enforcement rule in the catalogue |
| [llama.cpp](llama-cpp.md) | disclosed-allowed | Two loosenings: AI-generated code allowed (2026-07-22, rationale: model quality); since 2026-11-28 agent-written PR descriptions, issues and comments allowed if they end with a `_Written with <assistant>_` footer; `Assisted-by:` trailer, never `Co-authored-by:`; instructs autonomous agents to remove the project from their own target list |
| [Home Assistant](home-assistant.md) | disclosed-allowed; autonomous agents prohibited | First policy to disclose the **project's own** AI use (BentoBox, added 2026-12-05, also does); bypassing the issue or PR template is the observable proxy for autonomy; org-level, inherited by member repositories |
| [Mesa](mesa.md) | disclosed-allowed; autonomous agents prohibited; since 2026-09-02 no AI-generated comments or commit messages | Only graduated disclosure vocabulary in the catalogue — `Assisted-by: LLM` vs `Generated-by: LLM`, required since 2026-10-22, and naming the model is now forbidden — while banning `Co-authored-by:` for tools; third project to legislate on commit trailers, and incompatible with both Fedora and Kubernetes |
| [OpenStreetMap](openstreetmap.md) | disclosed-allowed in effect, disclosure never requested | The only permissive policy that asks for no disclosure at all: it enforces on the **absence of understanding** rather than the presence of AI — verification-over-detection, arrived at independently |
| [FreeBSD](freebsd.md) | restricted by channel rather than banned | Only policy protecting the project **as training data** ("or use pull request interactions to train AI or LLM systems"); its AI clause is a routing rule — wrong channel — rather than a stance |
| [Bevy](bevy.md) | **revised 2026-08-11:** disclosed-allowed (restricted) — no AI media, prose, communication or commit authorship; entry below predates the revision | Only policy that reasons about its own enforceability, exempting trivial LLM completions because they are "by definition not detectable"; retroactive removal as a sanction; ships its own detection heuristics |
| [Zig](zig.md) | prohibited, including paraphrase | Strictest in the catalogue and the only one reaching upstream of the artifact — bans LLM brainstorming and discussion of LLM services; bans LLM **translation** where three other adopted policies (Bevy, Home Assistant, Rust) permit it (corrected 2026-09-25) |
| [Asahi Linux](asahi-linux.md) | prohibited (policy rewritten and moved to asahilinux.org/llm-policy; re-verified 2026-09-25) | The only stance **derived from a pre-existing rule** rather than written fresh: its existing ban on leaked Apple material is extended to model output; one warning then permanent ban; first to cite environmental cost |
| [BentoBox](bentobox.md) | unrestricted (code); translations from native speakers only | Most permissive entry: no restriction on AI use and disclosure optional, because maintainers assume AI use; only policy in the catalogue that accepts translation PRs from native speakers alone; names the maintainers' own AI tools |
| [Linux kernel](linux-kernel.md) | disclosed-allowed | Only policy written partly *for the AI tools themselves* (a mandatory nine-step bug-fixing procedure for assistants); AI agents forbidden from adding Signed-off-by; tried an `Assisted-by` tag, then removed it in October 2026 in favour of free-form disclosure in cover letters |
| [Nixpkgs](nixpkgs.md) | disclosed-allowed (code); LLM-written prose prohibited in comments, issues, PR descriptions and reviews, with exemptions | Covers all automation, not only AI; commits made with LLM tools need an `Assisted-by:` trailer naming the tool and model version, and `Co-authored-by:` does not count; machine translation is exempt from the prose ban; also applies to Matrix and Discourse |

All 23 entries record adopted policies (Rust's was a proposal when first captured and was adopted on 2026-08-05). All sources were checked for changes on 2026-09-25; Asahi Linux, Bevy, Mesa and Rust had changed, and their entries carry a dated update note. Fedora's entry was captured from the proposal; its update note records how the adopted text differs.

Every entry verified against the linked primary source on its capture date.

**Kept current automatically.** A weekly check ([`freshness/`](../freshness/), run by `.github/workflows/source-freshness.yml`) looks for new commits or wiki edits to every source above, and for key sentences that have disappeared. When something changes it opens a `source-changed` issue for review. A policy that changes is updated here with a dated note, never silently.
