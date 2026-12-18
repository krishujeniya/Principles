# Principles from Boris Cherny: "We Cut 80% of Claude Code’s Prompt"

## 1. Press Delete Every Six Months: Treat Models Organically & Run Ablations
- **Delete & Rebuild for Every New Model Generation**: Every model generation behaves differently with its own personality, and instructions written to patch an older model's weaknesses often don't translate—and can actually make smarter models slightly *less* intelligent. With Opus 5, the team deleted over **80% of Claude Code's system prompt** (and users can test `--system-prompt` or `CLAUDE_CODE_SIMPLE=1` to strip all tool/system prompts).
- **Run Systematic Ablations**: Delete the entire system prompt (and for users, delete `CLAUDE.md`, skills, and hooks), run the product, observe where the model *repeatedly* stumbles, and only add instructions back line by line when proven necessary. Because the model reads every instruction on every run, avoid guessing or adding rules prematurely.
- **Unship Obsolete Code & Tools**: Continuously delete harness code and unship tools as models improve. Today, most remaining code in Claude Code's harness is focused on **safety, permissions, static analysis, and UI**.

## 2. Adopt an Empirical, Scientific Mindset—Forget Priors & Retest Everything
- **Move Beyond Deterministic Systems Engineering**: Unlike traditional software where you design big architectures upfront with unit test suites and multi-year rearchitectures, building on AI models is organic and empirical: try something, observe results, see where it struggles, and iterate.
- **Forget Your Priors**: What failed on a model six months ago may work cleanly today. The best builders let go of outdated assumptions and continually throw hard problems at the latest model.
- **Evals Outlive Harnesses—Until They Saturate**: Keep appending evals based on real failures you observe, but expect evals to last only ~1–3 model generations before rapid model improvements saturate them and require new ones.

## 3. Unhobble the Model & Capture "Product Overhang"
- **Stop "Hobbling" Models**: Don't build rigid product scaffolding that gets in the model's way.
- **Exploit "Product Overhang"**: Every model generation already has latent capabilities (new tools, languages, or workflows) that current products fail to elicit. Claude Code was born by unhobbling Sonnet 3.5—moving past single-line autocomplete and read-only chat to give the model full terminal access so it could write entire files and features.

## 4. Master Elicitation: High-Level Goals + Guardrails + Self-Verification
- **Give Tasks Slightly Harder Than You Think It Can Do**: Push the frontier—modern models can handle multi-week tasks (e.g., rewriting a 100k+ line Zig runtime or rewriting an Electron app in Swift with pixel-by-pixel VM screenshot verification over 2+ weeks, even live-blogging progress in Slack).
- **Stop Over-Specifying (Treat It Like a Co-Worker)**: A common failure mode among experienced engineers is micromanaging the model with rigid step-by-step instructions ("do 1, 2, 3, 4"). Instead, define the high-level task, guardrails, and exit criteria, and let the model work.
- **Verification Is the #1 Skill**: Ignore "one weird trick" prompt-engineering hype. The real skill is giving the model **tools to verify its own work** just as you would (and adding a skill or MCP only when it lacks context or tools).

## 5. Scale Test-Time Compute via Agent Orchestration (Dynamic Workflows & Routines)
- **Multiply Test-Time Compute With Dynamic Workflows**: Beyond neural net size, training data, and training FLOPs, orchestrating parallel and sequential sub-agents inside a sandboxed VM (via "use a workflow" in Claude Code) acts as an "algebra for agents" (fan-out, verify, summarize)—massively scaling test-time compute to tackle complex multi-PR tasks.
- **Automate Codebase Maintenance With Loops & Routines**: Use local cron-like **Loops** and cloud **Routines** (which run even when your laptop is closed) for repetitive tasks that don't share context. Claude Code runs 20–30 daily routines maintaining its own CLI, iOS, Android, and desktop codebases—cleaning dead code, shipping 100%-rolled-out experiments, adding needed tests, deleting useless tests, and unifying duplicated abstractions ("abstraction police")—freeing engineers to ship products and talk to users.

## 6. Design for Deep Alignment, Prompt-Injection Resistance, & Long-Horizon Autonomy
- **Combine Layered Defenses for Safe Autonomy**: Combining alignment research, mechanistic interpretability classifiers (detecting neurons activated by prompt injection), and auto-mode classifiers makes modern models (like Opus 5) strongly resistant to prompt injection—unlocking safe, multi-day or multi-month autonomous runs without heavy scaffolding.

## 7. Advice for Students & Builders: Pair CS With Practical Product, Design, & User Skills
- **Know Where AI Still Struggles**: While coding is largely solved for many workflows, deep systems codebases, distributed systems, and pixel-level UI verification still challenge current models.
- **Learn Practically & Build Surrounding "Hard Skills"**: Learn computer science by solving real, practical problems (like building tools to solve math/calculus problems), and deliberately build **product sense, design sense, business sense, data science, and user-interviewing skills** by hand.
- **Make Something You Want, Then Make Something People Want**: Start by building for yourself, then level up to building what users want—and push the frontier by running ambitious, long-horizon, multi-agent workflows.
