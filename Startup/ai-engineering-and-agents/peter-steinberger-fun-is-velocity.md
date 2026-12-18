# Principles from Peter Steinberger: "Fun Is Velocity"

## 1. Fun Is Velocity (The Ultimate Driver of Great Building)
- **Don't Stop Having Fun**: Fun is the ultimate driver for getting the best ideas and shipping great software. The weeks Steinberger enjoyed building, the product visibly improved; the weeks it became a heavy responsibility, he shipped config bloat and stopped using his own product.
- **Be User Number One**: Build something you genuinely want to use yourself, with friends as users 2–20. If you aren't excited about what you're building, it probably won't make sense—never stop using your own product just to build for everyone else.
- **Love Building, Not Just Coding**: Programming is a means to an end; the lasting spark comes from *building*.

## 2. Follow Annoyance, Trust Your Gut, & Live in the Future
- **Use Annoyance as Your Source of Inspiration**: Fix the things that annoy you (like wanting to prompt a coding agent on your Mac from your phone while raiding the kitchen)—a personal annoyance can turn into the next big thing.
- **Make Complexity Melt Away & Add Personality**: Great AI products feel magical when complexity disappears (no worrying about which model, context size, or session resets) and the agent is proactive and feels like a friend rather than a cold terminal.
- **Trust Your Gut & Stay Focused**: Listen to your gut on big decisions, focus on shipping rather than doing another podcast, live in the future, build what's missing, and keep shipping—especially when critics write your obituary.

## 3. Seek Real Pull & Pick "Hard and Boring" Problems
- **Look for Strong Emotional Reactions**: When showing early prototypes (even to non-technical friends in group chats), pay attention when people have strong reactions—especially getting mad when you tell them it isn't ready for them yet.
- **Choose "Hard and Boring" Over "Fun" Startup Categories**: Because AI lets anyone prompt simple or fun apps into existence, getting eyeballs is now harder than building the tech, software, or hiring. Picking a **hard and boring** category makes it much easier to find users who truly appreciate having their problem solved.
- **Build in the Open**: Putting an agent in a live Discord room where people can watch you build and interact with it (even trying to hack it) creates immediate understanding and viral momentum.

## 4. Invest in Your Personal Brand Early
- **Your Name Cannot Be Forked**: Everything you build can be forked or cloned, but your personal name cannot. Start building your personal brand and visibility before you need it, because attention ("eyeballs") is the most expensive currency.
- **Prepare for the Cost of Virality**: Hype is like the weather—you can't control it. Extreme attention brings relentless press, leaked personal details, harsh criticism, and burnout.

## 5. Protect Against Platform Dependency, Feature Bloat, & Unbounded Scope
- **Your Dependency's Business Model Is Your Business Model**: Never over-optimize your harness around a single model provider's subscription or rules—getting 24 hours' notice that a provider is disabling subscriptions can derail a project if alternatives aren't ready.
- **Features Are Cheap; Maintenance Is Expensive**: With AI, every new feature is just a prompt away, but the real cost comes afterward. Adding a config option for every feature to avoid breaking setups led to ~9,500 configuration options—making exhaustive testing impossible and the codebase infinitely harder to evolve.
- **Enforce Direction With a `vision.md` & Say No**: Write a `vision.md` file defining what an open-source project is and where it is going, and say no to popular PRs that pull it off course—merging code neither you nor the contributor fully understands creates permanent maintenance debt.
- **Define Clear Security Boundaries Early**: When flooded with automated, clout-chasing security reports, clearly state what your project guarantees and what sits outside your security boundary—and ask for help early instead of burning months alone.

## 6. Agentic Engineering & Development Workflows
- **Debug Your Setup Before Blaming the Model**: When an agent gets something wrong, ask: *Did I design the loop wrong? Did I give it everything needed to verify its work? Is there an error in my thinking, or am I asking for impossible things?*
- **Treat Code Review as Risk Management**: Not all code needs equal scrutiny. Read critical/scary systems closely, glance over UI that looks right, and use intuition for how long a change *should* take (e.g., if a tiny drag tweak takes 3 hours, investigate). Calibrate rigor to context (solo open-source vs. production systems like OpenAI).
- **Show Working Prototypes Instead of Pitching Ideas**: Don't bring raw feature ideas to teammates—discuss the idea with an agent, build it, take screenshots, and let others play with it. Most bad ideas reveal themselves before anyone else wastes time.
- **Use Sub-Agents + Browser/Computer Use for QA**: Spin up parallel sub-agents to break down features, stress-test them, and review code alongside browser/computer use—while still doing manual clickthroughs to feel the UX.
- **Give Agents Their Own Machine & Optimize Token Loops**: Run agents on a dedicated remote machine (e.g., screen-sharing into a Mac Studio) so they don't hijack your mouse or drain your laptop battery. Keep sessions as ongoing topics rather than wiping useful context, and design proactive triggers carefully so periodic heartbeats don't resend 600,000 tokens after a KV cache clears.

## 7. Build Toward Always-On, Multimodal, Local-First Agents
- **Move Beyond Terminals**: The future moves past keeping laptops open for terminal sessions toward voice/multimodal agents (e.g., FaceTiming your agent), shared team servers where agents see each other's sessions and coordinate work, and open-source, model-agnostic local agents where your data never leaves your device (*"Your agent, your machine, your life"*).
