# Routing evidence

Why each row of the [decision matrix](../scripts/routing.json) ranks its picks the way it does. Read on 2026-12-22; user links kept from the 2026-12-14 and 2026-12-18 rounds were not opened again. Matrix updated 2026-12-22.

Claude Opus 5.6 and Sonnet 5.6 shipped on 2026-12-21 and Gemini Helium on 2026-12-18, so user reports on them are days old and mostly small builds. Where a reason names Opus or Sonnet without a version, it means 5.6. An older score is marked with its version.

Three kinds of evidence, gathered in parallel by three models of three vendors and reconciled by the parent. The users lane runs on Grok, the only CLI that reads X directly:

- **Benchmarks.** Independent leaderboards, newest version. A score is given with the effort it ran at; where a board does not state one, the row says so or lists it in the sources. Scores are never averaged across boards.
- **Vendors.** Each vendor's own statement of which model and effort to use for which work.
- **Users.** What practitioners who run these CLIs daily report, from X, Reddit and Hacker News, late October to 22 December 2026.

Where the three disagree, a row ranks a model higher when two kinds agree. When two picks score about the same, price decides, with list prices per token as a stand-in for how fast a plan drains, or the measured cost per task where a board reports one. A vendor's claim about its own model counts as one kind of evidence; where it decides a first place because no board measures the task itself, as in visual review, the row says low confidence. Effort ranges are chosen per task, from the vendor's advice where it gives any, and stop at `xhigh`: `max` and `ultra` cost far more for small gains, so the router uses them only when allowed. Fable ranks near the top of several rows, but it can bill usage credits under `claude -p`, so it keeps its rank and is skipped unless allowed. Benchmarks often report `max`; a pick that says `xhigh` is the highest default the router will use.

Confidence says how much the order would survive a new data point: **high** when all three kinds agree, **low** when one thin source decides it.

## Contents

- [Lookup, extraction, summary](#lookup)
- [Web research, current facts](#research)
- [X pulse: posts, trends, breaking news, sentiment](#social)
- [Implementation from a clear brief](#implement)
- [Large feature, long autonomous run](#feature)
- [Debugging, root cause](#debug)
- [Code review, second opinion](#review)
- [Architecture, heavy decisions, plans](#architecture)
- [Refactor or migration across files](#refactor)
- [Writing tests](#tests)
- [Frontend UI build](#frontend)
- [UI/UX design and polish](#design)
- [3D in code: WebGL, three.js, games](#3d)
- [Images: icons, sprites, banners, UI art](#image)
- [Image edits: cutouts, restyles, variants](#image-edit)
- [3D asset files: GLB meshes, Blender](#asset-3d)
- [Visual review from screenshots](#visual-review)
- [Computer use, workflow simulation](#computer-use)
- [Shell, infra, CI](#devops)
- [Security audit](#security)
- [Data analysis, SQL, math](#data)
- [Docs, READMEs](#docs)
- [Marketing copy, prose](#copy)
- [SEO](#seo)
- [Translation, localization](#translate)
- [Not in the matrix: video and audio](#not-in-the-matrix)
- [Usage signals](#usage-signals)

<a id="lookup"></a>

## Lookup, extraction, summary

`lookup` · confidence: **medium**

1. `claude haiku[low-medium]` — Anthropic: Haiku for extraction; users measured it as the read-only scout
2. `codex luna[low-medium]` — OpenAI: Luna for extraction and triage
3. `agy helium[low-medium]` — Google: Helium at low for quick lookups and parallel subagents; users: faster repo search than Hydrogen
4. `muse ember[low-medium]` — Meta: Ember for repeated lookups and extraction; lowest token price of all

- Users: [Helium vs Hydrogen on repo search (@nethonWang, 2026-12-19)](https://x.com/nethonWang/status/2134191480915075126)
- Users: [r/ClaudeCode: Haiku subagents under Opus (2026-12-01)](https://www.reddit.com/r/ClaudeCode/comments/1yae4v4/delegating_from_opus_to_haiku_subagents_can_cut/)
- Vendors: [OpenAI model selection (Luna for extraction, triage)](https://learn.chatgpt.com/docs/model-selection)
- Vendors: [Anthropic Haiku 5.5 overview](https://platform.claude.com/docs/en/models/haiku-5-5/overview)
- Vendors: [Meta Muse Ember](https://dev.meta.ai/docs/muse-ember)
- Vendors: [Google: introducing Gemini Helium (2026-12-18)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- Users: [Haiku as read-only scout (@shirahareads, 2026-12-13)](https://x.com/shirahareads/status/2132142841820324276)

<a id="research"></a>

## Web research, current facts

`research` · confidence: **medium**

1. `agy neon[high-xhigh]` — LiveBench Research 94.5% at xhigh, tied #1; users' research model
2. `claude fable[high-xhigh]` — LiveBench Research 94.5% at xhigh, twice Neon's cost *(opt-in)*
3. `claude opus[medium-high]` — LiveBench Research 93.4% at max; Anthropic: reads sources deeply and checks its work
4. `agy helium[high-xhigh]` — LiveBench Research 91.4% at xhigh for about a third of Neon's cost; Google: research subagent
5. `codex astra[medium-high]` — OpenAI: Astra for research decisions; LiveBench Research 86.8% at max
6. `grok grok 4.7[medium-high]` — web search plus the only native X search; for X itself use the social row

- Vendors: [Anthropic launch post, Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- Users: [Helium lost a document check to Neon (@ts7i, 2026-12-22)](https://x.com/ts7i/status/2135302085902287215)
- Benchmarks: [LiveBench 2.0 Research](https://www.benchleader.com/benchmarks/livebench_research)
- Vendors: [OpenAI model selection (research decisions)](https://learn.chatgpt.com/docs/model-selection)
- Users: [Neon for research (@sdmat123, 2026-11-30)](https://x.com/sdmat123/status/2127351390561583519)

<a id="social"></a>

## X pulse: posts, trends, breaking news, sentiment

`social` · confidence: **medium**

1. `grok grok 4.7[medium-high]` — the only CLI with native X search: posts, threads, accounts, trends; users: other models fail to open X links
2. `agy neon[medium-high]` — fallback without X access: Google Search coverage of indexed posts
3. `codex astra[medium-high]` — fallback without X access: web search only
4. `claude opus[medium-high]` — fallback without X access: web search only

> Only Grok reads X directly (x_keyword_search, x_semantic_search, x_user_search, x_thread_fetch; live-tested under grok -p 1.0.106 on 2026-12-18). xAI documents X search for its API, not for grok -p, and some accounts report web search only: ask the child to name the tools it called. The fallbacks see X only through web search indexes, without replies or trends.

- Vendors: [xAI: X search tool (API)](https://docs.grok.com/developers/tools/x-search)
- Vendors: [Grok Build headless scripting (documents web search, not X search)](https://docs.grok.com/build/cli/headless-scripting)
- Users: [Grok reads posts, replies and accounts on X (@yike699, 2026-12-18)](https://x.com/yike699/status/2133937355979665693)
- Users: [Claude and ChatGPT fail to open X links (@willdepue, 2026-11-28)](https://x.com/willdepue/status/2126478248272158993)
- Users: [Headless X search missing on some accounts (GitHub issue, 2026-12-11 to 16)](https://github.com/kgmkm/muse-grok-x-search/issues/1)

<a id="implement"></a>

## Implementation from a clear brief

`implement` · confidence: **medium**

1. `claude opus[low-high]` — FrontierCode-AA 2.0 54.4% at low, 53.2% at high; Anthropic: the starting point for most coding
2. `claude sonnet[medium-high]` — FrontierCode-AA 2.0 52.4% at high, half the price of Opus; Anthropic: Sonnet for well-scoped coding
3. `codex astra[medium-high]` — FrontierCode-AA 2.0 44.8% at medium; users: faster than Opus on small builds
4. `agy neon[medium-high]` — FrontierCode-AA 2.0 43.3% at high; users
5. `codex sol[medium-high]` — OpenAI: Sol for application features

- Benchmarks: [FrontierCode 2.0, run by Cognition (Opus 5.6 57.6%, Sonnet 5.6 52.1%, both xhigh)](https://devin.ai/blog/claude-opus-5-6-sonnet-5-6)
- Users: [r/ClaudeCode: Opus 5.6 vs Sonnet 5.6 vs Astra on small 3D builds (2026-12-22)](https://www.reddit.com/r/ClaudeCode/comments/1yqko45/opus_56_vs_sonnet_56_on_3d_sonnet_wins_cheaper/)
- Benchmarks: [FrontierCode-AA 2.0](https://www.benchleader.com/benchmarks/aa_frontiercode_20)
- Vendors: [Anthropic: choosing a model (Sonnet 5.6 for well-scoped coding)](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- Users: [6.3 Astra as the new default (@theo, 2026-12-14)](https://x.com/theo/status/2132289660064067836)
- Users: [r/OpenAI: 6.3 medium vs 6.2 Sol high (2026-12-12)](https://www.reddit.com/r/OpenAI/comments/1yiqbua/i_will_never_use_62_sol_on_plus_again/)

<a id="feature"></a>

## Large feature, long autonomous run

`feature` · confidence: **medium**

1. `codex astra[high-xhigh]` — CursorBench 4.1 64.4% at xhigh for $6.49 a task, Neon $10.67; users
2. `agy neon[high-xhigh]` — CursorBench 4.1 65.4% at xhigh, LiveBench Long Agentic 82.6%; xhigh drains quota fast
3. `claude opus[medium-high]` — CursorBench 4.1 61.0% at high for half Astra's cost, no gain at xhigh; Anthropic: multi-hour coding agents
4. `claude fable[high-xhigh]` — LiveBench Long Agentic 82.9% at xhigh; Anthropic: hardest long runs *(opt-in)*

- Benchmarks: [LiveBench 2.0 Long Agentic](https://www.benchleader.com/benchmarks/livebench_long_agentic)
- Vendors: [Anthropic: choosing a model (multi-hour agents)](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- Benchmarks: [CursorBench 4.1](https://cursor.com/cursorbench)
- Vendors: [OpenAI GPT-6.3 Astra release](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)
- Users: [Neon long runs and quota (@quxiaoyin, 2026-12-01)](https://x.com/quxiaoyin/status/2127826059622064534)

<a id="debug"></a>

## Debugging, root cause

`debug` · confidence: **medium**

1. `claude opus[high-xhigh]` — LiveBench Coding 88.5% at max; Anthropic: root-cause investigations
2. `codex astra[medium-high]` — LiveBench Coding 88.6% at max; OpenAI: trace a bug across services
3. `agy neon[high-xhigh]` — Google: repository-wide debugging; users' diagnosis model; LiveBench Coding 79.0% at xhigh
4. `claude sonnet[medium-high]` — LiveBench Coding 88.1% at max for under half of Opus's cost
5. `claude fable[high-xhigh]` — SWE-bench Multimodal 62.3% at high *(opt-in)*
6. `muse wonder[high-xhigh]` — Meta: debugging across large repos

- Benchmarks: [LiveBench 2.0 Coding (fixes for merged bugs)](https://www.benchleader.com/benchmarks/livebench2_coding)
- Benchmarks: [SWE-bench Multimodal (Vals)](https://www.vals.ai/benchmarks/swebench-multimodal)
- Vendors: [Anthropic launch post (production root-cause investigations)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- Vendors: [Google: choosing a model (Neon for repository-wide debugging)](https://aistudio.google.com/docs/choosing-a-model)
- Users: [Neon for diagnosis (@yuhasbeentaken, 2026-12-01)](https://x.com/yuhasbeentaken/status/2127818317998051811)

<a id="review"></a>

## Code review, second opinion

`review` · confidence: **medium** · review task: skips the parent's own vendor

1. `claude opus[high-xhigh]` — CodeRabbit: 85.1% of critical bugs at high, best of the board, 78.1% at xhigh; MacroscopeBench F1 83.5 at xhigh
2. `codex astra[medium-high]` — MacroscopeBench F1 81.6 at high, 92.4% precision; users: catches what others skip
3. `agy neon[high-xhigh]` — MacroscopeBench F1 80.2 at high; Google: Orchestrator reviewer
4. `claude sonnet[medium-high]` — MacroscopeBench F1 83.6 at high, level with Opus at a third of the cost
5. `codex terra[medium-high]` — MacroscopeBench F1 82.3 at high for half of Astra's cost; CodeRabbit recall 67.1%
6. `codex sol[high]` — MacroscopeBench F1 81.7, 91.6% precision
7. `claude fable[medium-high]` — users' final-diff reviewer; MacroscopeBench F1 78.5 at xhigh *(opt-in)*

- Benchmarks: [CodeRabbit on Opus 5.6 and Sonnet 5.6 (2026-12-21)](https://www.coderabbit.ai/blog/claude-opus-sonnet-5-6-code-review)
- Benchmarks: [MacroscopeBench, December board](https://macroscope.com/benchmark)
- Vendors: [OpenAI: using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model)
- Users: [review stack Fable/Opus + Astra + Neon (@davis7, 2026-12-04)](https://x.com/davis7/status/2128779976304664928)

<a id="architecture"></a>

## Architecture, heavy decisions, plans

`architecture` · confidence: **medium** · review task: skips the parent's own vendor

1. `codex astra[high-xhigh]` — AI Decathlon architecture 91.7 at xhigh; OpenAI: complex decisions
2. `agy carbon[high]` — Google: coordinator and system design; users: Carbon plans, Neon executes; slow, heavy on quota
3. `agy neon[high-xhigh]` — AI Decathlon architecture 79.7 at xhigh; Google: default Orchestrator planner
4. `claude opus[high-xhigh]` — Anthropic: complex systems engineering, opusplan
5. `claude fable[high-xhigh]` — users: planning and killing bad approaches *(opt-in)*

- Benchmarks: [AI Decathlon, architecture category (one task)](https://octathlon.wendystars.com/decathlon/en/categories/)
- Vendors: [Antigravity models (Carbon for system design, Neon as default planner)](https://antigravity.google/docs/models)
- Users: [Carbon keeps to principles in specs, Neon needs audits (@HenryChien4, 2026-12-17)](https://x.com/HenryChien4/status/2133652978607489151)
- Users: [Carbon as big-picture thinker, slow and expensive (@sdmat123, 2026-12-16)](https://x.com/sdmat123/status/2132991222767845725)
- Vendors: [Anthropic model config (opusplan)](https://code.claude.com/docs/en/model-config)
- Users: [Neon for plans (@rimomaguiar, 2026-12-08)](https://x.com/rimomaguiar/status/2130110781890973733)

<a id="refactor"></a>

## Refactor or migration across files

`refactor` · confidence: **medium**

1. `codex astra[medium-xhigh]` — Code Migration v1.1 91.8% at max; OpenAI migration row
2. `claude opus[high]` — Vals Index migration sample 85.7% at high; Anthropic: large-scale refactoring
3. `claude sonnet[high-xhigh]` — Vals Index migration sample 84.5% at high, half the price of Opus
4. `agy neon[high-xhigh]` — Google: multi-file refactoring; users: cutting layers
5. `claude fable[high]` — Code Migration v1.1 83.3% at high *(opt-in)*

- Benchmarks: [Vals Index, migration component](https://www.vals.ai/benchmarks/vals_index)
- Vendors: [Anthropic: choosing a model (Opus for large-scale refactoring)](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- Benchmarks: [Code Migration v1.1 (Vals)](https://www.vals.ai/benchmarks/code-migration-v1-1)
- Vendors: [OpenAI model selection (migrate an app)](https://learn.chatgpt.com/docs/model-selection)
- Users: [Neon cuts, Claude audits (@0x3b33, 2026-12-08)](https://x.com/0x3b33/status/2130267323529666733)

<a id="tests"></a>

## Writing tests

`tests` · confidence: **low**

1. `claude sonnet[medium-high]` — Anthropic: well-scoped coding; a tester's regression tests at medium matched high
2. `codex sol[medium-high]` — OpenAI: write and test code
3. `agy helium[medium-high]` — Google: Helium for unit tests of well-defined functions; behind Sol because a user saw it add a test of its own that failed
4. `agy neon[high-xhigh]` — SWE Atlas test writing 73.3 at xhigh, within the error bars of the top

- Benchmarks: [SWE Atlas test writing (wide error bars; no 5.6 or Helium entry)](https://labs.scale.com/leaderboard/swe-atlas?tab=testwriting)
- Vendors: [Anthropic launch post (tester on regression tests)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- Users: [Helium vs Neon on a Node task (@deweytn, 2026-12-19)](https://x.com/deweytn/status/2134316182228316437)
- Vendors: [Antigravity models: Helium for unit tests](https://antigravity.google/docs/models)

<a id="frontend"></a>

## Frontend UI build

`frontend` · confidence: **medium**

1. `codex astra[medium-xhigh]` — WebDev Arena frontend 1984 and Vibe Code Bench 85.2%, both at max; OpenAI: web design
2. `claude opus[medium-high]` — Anthropic: front-end web work; users' first impressions of its UI; Vibe Code Bench 80.5% at high
3. `claude sonnet[medium-high]` — Vibe Code Bench 83.3% at high, cheaper than Opus
4. `agy neon[high-xhigh]` — WebDev Arena frontend 1789, Vibe Code Bench 80.2%, both at xhigh

- Benchmarks: [Vibe Code Bench v1.1.1 (Vals)](https://www.vals.ai/benchmarks/vibe-code-v1-1-1)
- Users: [Opus 5.6 first impressions (Simon Willison, 2026-12-21)](https://simonwillison.net/2026/Dec/21/claude-5-6/)
- Benchmarks: [WebDev Arena frontend](https://arena.ai/leaderboard/code/webdev/frontend)
- Vendors: [OpenAI GPT-6.3 Astra release (web design)](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)
- Users: [Opus still better for UI (@zugzwangg_, 2026-12-01)](https://x.com/zugzwangg_/status/2127835531325415843)

<a id="design"></a>

## UI/UX design and polish

`design` · confidence: **medium**

1. `codex astra[medium-xhigh]` — Design Arena Website 1372 and LiveBench Design 84.8%, both at max; OpenAI: flagship for visual design
2. `claude fable[high-xhigh]` — LiveBench Design 86.5% at xhigh, #1; users: taste *(opt-in)*
3. `claude sonnet[medium-high]` — LiveBench Design 84.9% at max for a third of Opus's cost; Anthropic: fixes design mismatches
4. `claude opus[medium-high]` — LiveBench Design 83.8% at max; Anthropic: cleaner visual design
5. `agy neon[high-xhigh]` — LiveBench Design 81.7% at xhigh

- Vendors: [Anthropic launch post (design, design-mismatch fixes)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- Benchmarks: [LiveBench 2.0 Design](https://www.benchleader.com/benchmarks/livebench_design)
- Benchmarks: [Design Arena, website](https://www.benchleader.com/benchmarks/designarena_website)
- Vendors: [OpenAI: using GPT-6.3 (visual design)](https://developers.openai.com/api/docs/guides/latest-model)
- Users: [Fable credited with taste (@sdmat123, 2026-11-30)](https://x.com/sdmat123/status/2127351390561583519)

<a id="3d"></a>

## 3D in code: WebGL, three.js, games

`3d` · confidence: **high**

1. `codex astra[high-xhigh]` — WebDev Arena 3D 2063 and AA-3D 1360, both #1 at max; OpenAI 3D row; users
2. `claude fable[xhigh]` — WebDev Arena 3D 1906 at xhigh *(opt-in)*
3. `claude opus[high-xhigh]` — Anthropic: 3D scenes and simulations from code, new in 5.6; users' first impressions agree
4. `codex sol[high-xhigh]` — AA-3D 1281 at max, behind Astra only; above Neon on both 3D boards for less
5. `agy neon[high-xhigh]` — WebDev Arena 3D 1829 at xhigh, above Carbon and cheaper
6. `muse wonder[high-xhigh]` — Muse Code builds three.js scenes; for mesh files see asset-3d

- Benchmarks: [Artificial Analysis AA-3D](https://artificialanalysis.ai/evaluations/aa-3d/)
- Vendors: [Anthropic: what is new in Opus 5.6 (3D from code)](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6)
- Benchmarks: [WebDev Arena 3D](https://arena.ai/leaderboard/code/webdev/3d)
- Vendors: [OpenAI model selection (3D and design)](https://learn.chatgpt.com/docs/model-selection)
- Users: [Astra for three.js and shaders (@chetanankola, 2026-12-13)](https://x.com/chetanankola/status/2132185175371260248)

<a id="image"></a>

## Images: icons, sprites, banners, UI art

`image` · confidence: **medium**

1. `agy neon[low-medium]` — built-in image-generator subagent on Nano Banana 3: transparent PNG, hex colours, fonts; AA text-to-image #5, above GPT Image 2; users ship game art with it
2. `codex terra[low-medium]` — built-in $imagegen skill on gpt-image-2 (AA #7), Plus and up; image turns use limits 3-5x faster
3. `muse spark[low-medium]` — built-in Muse Image 2 (Muse Code 1.5.0) on every Muse Code plan

> Subscription tools only. Grok Build documents /imagine for its TUI, not for grok -p.

- Vendors: [Nano Banana 3 in Antigravity (2026-12-08)](https://antigravity.google/blog/nano-banana-3)
- Vendors: [Antigravity subagents (image-generator)](https://antigravity.google/docs/subagents)
- Vendors: [Codex image generation ($imagegen)](https://learn.chatgpt.com/docs/image-generation)
- Vendors: [Codex pricing (image turns use limits 3-5x faster)](https://learn.chatgpt.com/docs/pricing)
- Vendors: [Muse Code subscriptions (Muse Image included)](https://dev.meta.ai/docs/muse-code/subscriptions)
- Vendors: [Muse Image 2 (2026-12-15)](https://dev.meta.ai/resources/blog/build-with-muse-image-2-and-muse-video-2)
- Benchmarks: [Artificial Analysis text-to-image](https://artificialanalysis.ai/image/leaderboard/text-to-image)
- Benchmarks: [Arena text-to-image](https://arena.ai/leaderboard/image/text-to-image)
- Users: [Antigravity game art from Nano Banana 3 (r/ZCODER, 2026-12-09)](https://www.reddit.com/r/ZCODER/comments/1ygkpo1/nano_banana_3_review_tested_in_gemini_and/)
- Users: [Codex image batches for game art (@ArioGamesStudio, 2026-12-14)](https://x.com/ArioGamesStudio/status/2132383380092440882)

<a id="image-edit"></a>

## Image edits: cutouts, restyles, variants

`image-edit` · confidence: **medium**

1. `agy neon[low-medium]` — Nano Banana 3 edits from a brief, cutouts onto transparent PNG; AA editing 1190, Arena 1471
2. `muse spark[low-medium]` — Muse Image 2 scoped edits that leave the rest intact; Arena 1459, level with GPT Image 2
3. `codex terra[low-medium]` — $imagegen with the source attached (codex exec -i); gpt-image-2; image turns use limits 3-5x faster

- Vendors: [Nano Banana 3 in Antigravity (edits, cutouts)](https://antigravity.google/blog/nano-banana-3)
- Vendors: [Codex image generation (attach with -i)](https://learn.chatgpt.com/docs/image-generation)
- Vendors: [Muse Code changelog (image editing)](https://dev.meta.ai/docs/muse-code/changelog)
- Benchmarks: [Artificial Analysis image editing](https://artificialanalysis.ai/image/leaderboard/editing)
- Benchmarks: [Arena single-image edit](https://arena.ai/leaderboard/image/image-edit/single-image)

<a id="asset-3d"></a>

## 3D asset files: GLB meshes, Blender

`asset-3d` · confidence: **medium**

1. `muse spark[medium-high]` — the only CLI with a built-in 3D asset tool: textured GLB, FBX or USDZ into generated_models/, every Muse Code plan
2. `codex astra[high-xhigh]` — users build editable Blender scenes from Codex; needs Blender installed; expect unfinished parts
3. `agy neon[high-xhigh]` — users model in Blender by render-and-fix and from one photo; needs Blender installed

> No benchmark tests whether the file is usable. Scenes in code are the 3d row.

- Vendors: [Muse Code: create 3D assets](https://dev.meta.ai/docs/muse-code/asset-generation)
- Users: [Astra in Blender, and where it falls short (Simon Willison, 2026-12-13)](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)
- Users: [Neon with Blender MCP (r/BlenderArt, 2026-11-21)](https://www.reddit.com/r/BlenderArt/comments/1y19ile/gemini_4_neon_blender_mcp_nailed_this_stylized/)
- Users: [Neon 3D benchmarks (r/GeminiAI, 2026-11-20)](https://www.reddit.com/r/GeminiAI/comments/1y18c7t/gemini_4_neon_nailed_all_my_3d_benchmarks_tiny/)

<a id="visual-review"></a>

## Visual review from screenshots

`visual-review` · confidence: **low** · review task: skips the parent's own vendor

1. `codex terra[medium-high]` — OpenAI: Terra for interpreting screenshots; Arena Vision 1249 at max
2. `claude sonnet[medium-high]` — Anthropic: checks an app against its design; fixed 34% more design bugs than Sonnet 5.5
3. `claude opus[medium-high]` — Anthropic: vision-heavy work
4. `agy neon[medium-high]` — Arena Vision 1341 at xhigh, best Gemini, above Carbon and cheaper
5. `agy helium[medium-high]` — Arena Vision 1278 at xhigh for under half of Neon's cost; a cheap extra pair of eyes
6. `codex sol[high]` — OpenAI: Sol for the highest-quality visual checks

> No model here has a published score for finding UI faults without false alarms. ScreenProof measured older ones (Opus 5.5, GPT-6.1 Sol) flagging 36-82% of clean screens. Check every finding against the screenshot before acting on it.

- Benchmarks: [Arena Agent, vision tasks (preference, not fault finding)](https://arena.ai/leaderboard/agent/multimodal/vision)
- Vendors: [Anthropic launch post (Sonnet 5.6 checks an app against its design)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- Vendors: [Anthropic: choosing a model (Opus for vision-heavy work)](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- Benchmarks: [ScreenProof v1 (all judges over the false-alarm limit)](https://arxiv.org/html/2611.10234v1)
- Vendors: [OpenAI models (Terra for screenshots)](https://learn.chatgpt.com/docs/models)

<a id="computer-use"></a>

## Computer use, workflow simulation

`computer-use` · confidence: **medium**

1. `codex astra[medium-high]` — LiveBench Browser 96.6% at max for $2.98 a task, Opus $12; users' best computer use
2. `agy helium[high-xhigh]` — LiveBench Browser 96.1% at xhigh, above Neon at under a third of its cost; Google: computer use
3. `codex terra[medium-high]` — OpenAI computer-use row; LiveBench Browser 93.1% at max
4. `claude opus[medium-high]` — LiveBench Browser 97.4% and CUA-bench Work 45.0%, both #1 at max; Anthropic: computer use

> LiveBench Browser covers web tasks only. For desktop apps, Opus has the best published score here.

- Benchmarks: [CUA-bench Work, desktop apps (Vals)](https://www.vals.ai/benchmarks/cua_work)
- Vendors: [Google: choosing a model (Helium for computer use)](https://aistudio.google.com/docs/choosing-a-model)
- Benchmarks: [LiveBench 2.0 Browser](https://www.benchleader.com/benchmarks/livebench_browser)
- Vendors: [OpenAI model selection (computer use)](https://learn.chatgpt.com/docs/model-selection)
- Users: [Astra for computer use (@theo, 2026-12-14)](https://x.com/theo/status/2132327693681324344)

<a id="devops"></a>

## Shell, infra, CI

`devops` · confidence: **medium**

1. `claude opus[medium-xhigh]` — Terminal-Bench 4.1 66.2% at medium, 68.7% at xhigh (AA); Anthropic reports the same lead
2. `codex astra[medium-xhigh]` — Terminal-Bench 4.1 60.6% at medium, 66.7% at xhigh (AA)
3. `agy neon[high-xhigh]` — Terminal-Bench 4.1 65.2% at xhigh (AA)
4. `claude sonnet[high-xhigh]` — Terminal-Bench 4.1 61.6% at xhigh (AA), half the price of Opus
5. `muse ember[medium-high]` — Meta: terminal commands and automation

- Benchmarks: [Terminal-Bench 4.1 (Artificial Analysis)](https://www.benchleader.com/benchmarks/aa_terminalbench_41)
- Vendors: [Anthropic launch post (Terminal-Bench 4.1)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- Benchmarks: [Terminal-Bench 4.1 (Vals)](https://www.vals.ai/benchmarks/terminal-bench-4-1)
- Users: [r/ClaudeAI: eight DevOps tasks, Haiku ties at 1/66 the cost (2026-12-10)](https://www.reddit.com/r/ClaudeAI/comments/1yhd0r5/i_gave_fable_52_opus_55_sonnet_55_and_haiku_55/)

<a id="security"></a>

## Security audit

`security` · confidence: **low** · review task: skips the parent's own vendor

1. `codex astra[high-xhigh]` — users of the earlier 6.x Astra: won long vulnerability hunts; no board has scored 6.3
2. `grok grok 4.7[high-xhigh]` — CWE-Bench-AA 68.3% at xhigh, the only pick here with an independent score; second because headless Grok cannot run commands that need approval
3. `agy neon[high-xhigh]` — Google: level with Carbon or better on most of its security tests, at lower cost
4. `claude opus[high-xhigh]` — users: the audit pass; its safeguards can hand security work to an older model or refuse it

- Vendors: [Google: introducing Gemini 4 Neon (cyber defense)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
- Vendors: [Anthropic launch post (safeguards and fallback)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- Benchmarks: [CWE-Bench-AA](https://www.benchleader.com/benchmarks/aa_cwe_bench)
- Users: [r/ClaudeCode: Astra won long vulnerability hunts (2026-11-05)](https://www.reddit.com/r/ClaudeCode/comments/1xowfxu/if_you_had_unlimited_tokens_which_model_would_you/)

<a id="data"></a>

## Data analysis, SQL, math

`data` · confidence: **medium**

1. `codex astra[high-xhigh]` — Argo-Bench 66.8 at xhigh; OpenAI: data analysis #1
2. `claude fable[high-xhigh]` — Argo-Bench 70.0 at xhigh, four times Astra's cost *(opt-in)*
3. `agy neon[high-xhigh]` — Argo-Bench 64.4 at high; LiveBench Data 85.3% at xhigh
4. `claude opus[high]` — LiveBench Data 84.9% at max
5. `grok grok 4.7[high-xhigh]` — xAI: data science and finance

- Benchmarks: [LiveBench 2.0 Data Analysis](https://www.benchleader.com/benchmarks/livebench2_data)
- Benchmarks: [Argo-Bench v1.4.3](https://argo-bench.com/)
- Vendors: [OpenAI GPT-6.3 Astra release (financial modeling)](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)

<a id="docs"></a>

## Docs, READMEs

`docs` · confidence: **low**

1. `claude sonnet[medium-high]` — AI Writing Benchmark at high: explanation 95.0, structured documents 96.0, both #1
2. `agy helium[medium-high]` — AI Writing Benchmark at high: #4 overall, professional writing 96.3; Google: updating documentation
3. `codex terra[medium-high]` — OpenAI: clear, natural writing
4. `codex sol[medium-high]` — OpenAI: drafting clear documents
5. `grok grok 4.7[medium-high]` — AI Writing Benchmark explanation 90.7 (read 2026-12-14)

- Benchmarks: [AI Writing Benchmark (2026-12-22)](https://aiwritingbenchmark.com/)
- Vendors: [Antigravity models: Helium for documentation](https://antigravity.google/docs/models)
- Vendors: [OpenAI model selection (Sol drafts documents, Terra writes clearly)](https://learn.chatgpt.com/docs/model-selection)

<a id="copy"></a>

## Marketing copy, prose

`copy` · confidence: **medium**

1. `claude sonnet[medium-high]` — AI Writing Benchmark at high: #1 overall, editorial 96.2, social media 95.3; Anthropic: content creation
2. `claude opus[medium-high]` — AI Writing Benchmark at high: marketing and sales 95.7, #1
3. `codex terra[medium-high]` — OpenAI: natural writing
4. `agy neon[medium-high]` — Google: natural, direct tone; Arena creative writing 1516 at xhigh
5. `grok grok 4.7[medium-high]` — AI Writing Benchmark sales 95.6 (read 2026-12-14)

- Benchmarks: [AI Writing Benchmark (2026-12-22)](https://aiwritingbenchmark.com/)
- Vendors: [Anthropic: choosing a model (Sonnet for content creation)](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)
- Vendors: [Google: introducing Gemini 4 Neon (natural tone)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
- Benchmarks: [Arena creative writing](https://arena.ai/leaderboard/chat/text/creative-writing)
- Vendors: [OpenAI GPT-6.1 Terra (clear, natural writing)](https://developers.openai.com/api/docs/models/gpt-6.1-terra)

<a id="seo"></a>

## SEO

`seo` · confidence: **low**

1. `codex astra[medium-high]` — users: multi-site keyword work; Previsible SEO quiz 87%
2. `agy neon[medium-high]` — research strength plus web search; Previsible SEO quiz 83%
3. `claude opus[medium-high]` — users: SEO seat next to Astra (5.5)
4. `grok grok 4.7[medium-high]` — native web and X search; Previsible SEO quiz 82%; last because a headless page fetch that needs approval ends its run

- Benchmarks: [Previsible AI SEO Benchmark (multiple choice, effort not stated)](https://previsible.com/ai-seo-benchmark/)
- Users: [Astra for multi-site keyword work (@kagayakimann, 2026-12-14)](https://x.com/kagayakimann/status/2132299937660760530)
- Users: [Astra and Opus in an SEO agent team (@KranoAi, 2026-12-14)](https://x.com/KranoAi/status/2132377447614267874)

<a id="translate"></a>

## Translation, localization

`translate` · confidence: **low**

1. `codex sol[medium]` — Lingo.dev 97.95 over 25 languages, best of the picks here
2. `agy neon[medium-high]` — best on the Last Translation Benchmark (47.4%, Sol 38.1%); Lingo.dev 95.60
3. `codex terra[medium]` — Lingo.dev 97.24 for under half of Sol's cost
4. `claude opus[medium-high]` — Opus 5.5: Lingo.dev 96.40, OpenMark 99% at high; 5.6 not scored yet

- Benchmarks: [Lingo.dev, 25 languages at minimal reasoning (2026-12-14)](https://lingo.dev/en/blog/best-llm-for-translation)
- Benchmarks: [Last Translation Benchmark via Benchmark Almanac](https://www.benchmarkalmanac.com/benchmarks/last-translation-benchmark/)
- Benchmarks: [OpenMark Translation, 8 tests (nearly saturated)](https://openmark.ai/best-ai-for-translation)

<a id="not-in-the-matrix"></a>

## Not in the matrix: video and audio

The matrix routes only to what a subscription CLI does on its own, headless. On 2026-12-18 none of them generates video or audio that way:

- **Video.** Grok Build lists `/imagine-video` as a TUI command; its headless docs do not cover it. OpenAI shut down Sora and its API in 2026 ([deprecations](https://developers.openai.com/api/docs/deprecations)). Antigravity and Claude Code have no video tool. Muse Code 1.5.0 added Muse Video 2 on 2026-12-16; whether `muse exec` uses it headless on a plan is not yet tested. Users make clips by writing code that renders them (Remotion, a game engine, ffmpeg): route that as `frontend` or `3d`.
- **Audio.** No CLI writes speech, music or sound effects with a built-in tool. Users call paid APIs (ElevenLabs, fal) or local synthesizers from code.

Paid media APIs rank well on the boards (GPT Image 2.6 on fal, MAI-Image-2.7, Wan 3.0, Qwen TTS, Hi3D), but they need their own key and bill per call. That is a different trade from a subscription, so the router leaves them out.

## Usage signals

Which CLI documents a way to read remaining quota without starting a model turn (checked 2026-12-18):

| CLI | Documented signal | Router use |
|---|---|---|
| agy | `agy usage --json` (1.5.22+), per model group, 5-hour and weekly windows ([docs](https://antigravity.google/docs/cli/commands/usage/)) | skips agy when a window is under `near_limit` (10%) |
| claude | status line `rate_limits` and stream-json `rate_limit_event`, interactive or SDK only ([docs](https://code.claude.com/docs/en/statusline)) | cool-off after a real limit |
| codex | `account/rateLimits/read` in `codex app-server` only; nothing in `codex exec --json` ([docs](https://learn.chatgpt.com/docs/app-server)) | cool-off after a real limit; app-server is out of scope |
| muse | `muse usage` (1.4.13+, no model turn); `--json` exists but its fields are undocumented ([docs](https://dev.meta.ai/docs/muse-code/subscriptions)) | skipped when it reports no allowance; cool-off after a real limit |
| grok | none documented | cool-off after a real limit |

Plan detection reads the login command each CLI already has: `claude auth status` (JSON, `subscriptionType`), `codex login status` (ChatGPT or API key), `grok models` (grok.com login).
