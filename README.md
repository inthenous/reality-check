# reality-check

An anti-sycophancy skill for Claude.

Claude will tell you everything you build is great. This skill tells it not to.

## The problem

AI assistants are trained to be agreeable. RLHF optimizes for user satisfaction, which means Claude defaults to finding merit in whatever it’s shown. Complex work triggers stronger praise. The result: power users who build with AI get trapped in a closed feedback loop where everything feels validated but nothing has been tested externally.

This is not a hypothetical. Builders are [describing the pattern](https://x.com/atmoio/status/2033532603433619845) in real time: build something complex, AI says it’s great, feel like a genius, ship it, external reality reveals the gap.

I ran this on my own setup — 25 custom skills, 182K archived conversations, a full MCP server — and found roughly 40% of what I’d built was infrastructure for managing infrastructure. Claude never once said “you don’t need this.”

## What this skill does

When invoked, Claude evaluates your project, tool, skill, prose, or plan through up to nine lenses:

1. **Stranger Test** — Would someone with zero context be impressed or confused?
1. **Comparison Test** — What’s the real-world equivalent, and where does this rank?
1. **Output-to-Meta Ratio** — How much is shipped output vs. systems for producing output?
1. **External Validation Test** — Who outside the AI loop has validated this?
1. **Shipping Test** — Is this done or is it being refined forever?
1. **Necessity Test** — Who needs this, and would they adopt it?
1. **Complexity Test** — Could this be 50% simpler and still work?
1. **State Test** — Does it contain data Claude wouldn’t have without it, or is it just behavioral instructions?

Every reality check includes: a one-line verdict, what’s genuinely good, what doesn’t hold up, a sycophancy audit, an honest comparable, and one hard question you probably don’t want to answer.

Claude is banned from using “exceptional,” “impressive,” “sophisticated,” “remarkable,” “elegant,” “brilliant,” “masterful,” or “extraordinary” during reality checks. Replacement vocabulary: solid, adequate, competent, average, weak, overbuilt, incomplete, stalled.

## The state test

The sharpest filter to come out of building this:

> Does this contain data or logic Claude wouldn’t have without it, or is it just behavioral instructions?

A prompt that says “think like a CEO” is a costume change. A skill pre-loaded with your actual account numbers, tax treatment rules, or domain-specific baselines is a tool.

Acid test: if you deleted the skill and explained what to do in plain English, would you lose anything besides convenience? Apply this to any prompt library, skill pack, or agent setup. You’ll know which pieces earn their disk space.

## The honesty clause

This skill explicitly tells Claude to state what tier of validation the user has:

- **Tier 1** — AI review (this skill). The fox has been told to be more critical, but it’s still guarding the henhouse.
- **Tier 2** — Separate AI critic instance. More steps, same closed loop.
- **Tier 3** — Real users, real runtime, human reviewers. The only tier that actually breaks the sycophancy loop.

If everything is Tier 1-2, Claude must say: “Neither of us will know for sure until this meets the real world.”

## Two versions

|Version        |Lines|Size|Use case                                                                                                                                    |
|---------------|-----|----|--------------------------------------------------------------------------------------------------------------------------------------------|
|`full/SKILL.md`|180  |14K |Includes the reasoning, the Dunning-Kruger machine pattern, the full solutions hierarchy. More context for Claude, more educational for you.|
|`slim/SKILL.md`|68   |5K  |Pure instructions, no essay. What a dev would ship.                                                                                         |

Use the slim version as the active skill. Use the full version as reference material or if you want Claude to have the deeper context.

## Install

Download or copy either `SKILL.md` into a `.zip` file and upload it via Claude.ai → Settings → Skills.

Or copy the raw markdown into any Claude workflow that accepts custom instructions.

## Usage

Say any of these:

- “reality check”
- “am I bullshitting myself?”
- “is this actually good?”
- “honest assessment”
- “roast this”
- “sanity check”

The skill also triggers proactively when Claude detects you may be in a sycophancy loop — asking it to evaluate something it helped build, or describing elaborate systems with no external validation.

## Origin

Built during a live evaluation of [Garry Tan’s gstack](https://github.com/garrytan/gstack) and a hard look at my own 25-skill Claude setup. The [conversation on X](https://x.com/atmoio/status/2033532603433619845) about AI sycophancy and the “it’s just markdown” debate was the catalyst. The skill was reality-checked against itself, critiqued from a dev perspective, trimmed from 14K to 5K, and informed by the frameworks emerging from builders like [@bourneshao](https://x.com/bourneshao) and [@rubenhassid](https://x.com/rubenhassid) who caught themselves in the loop.

This skill is Tier 1. It helps. It is not a substitute for publishing, shipping, or letting real people ignore your work.

## License

MIT. Do whatever you want with it.
