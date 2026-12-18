# Principles from Michael Truell: "Building Cursor At 23, Taking On GitHub Copilot & Advice To Engineering Students"

## 1. Follow Genuine Excitement Over "Armchair MBA" Strategy
- **Avoid Choosing Markets Just Because They Look Uncompetitive**: Truell and his co-founders initially spent months building a CAD copilot for mechanical engineers (SolidWorks, Fusion 360) because it seemed "boring, sleepy, and uncompetitive"—an "armchair MBA" choice that failed because none of them were mechanical engineers and the underlying science wasn't ready.
- **Don't Confuse Technical Impressiveness with Market Pull**: Another early project—an end-to-end encrypted messaging app hiding *who* talks to *whom*—was technically impressive, but suffered from scalability trade-offs and failed to gain consumer or B2B traction.
- **Pivot to What You Inherently Care About**: Even when GitHub Copilot was already making ~$100M+ in revenue and coding seemed "too competitive," pivoting to the future of coding unlocked real conviction because they were genuinely excited about it.

## 2. Aim for the End State of a Paradigm Shift, Not Incremental Tweaks
- **Build for Where the World Is Going**: Seeing GitHub Copilot and scaling laws convinced the team that within 5 years, all of coding would change and all software development would flow through models. Rather than making existing tools slightly better, aim for the world where coding as we know it is transformed.
- **Take the "Middle Road" Bet**: Reject both extremes—skeptics who think AI is just hype, and AGI-absolutists who think all application work will be obsolete in 1–2 years. AI will be deeply transformative, but reaching the end state will take a couple of decades of industry-wide work across many independent capabilities.

## 3. Code Isn't Everything—Ship Early and Value Real User Demand
- **Technical Complexity ≠ Viral Value**: In high school, Truell's painstakingly handcrafted game engine didn't take off, whereas a technically simple app for spoofing mobile game high scores went viral—teaching him early that "the code isn't everything."
- **Ship Fast and Crude**: After pivoting to Cursor at the end of 2022, they built a daily driver in ~4 weeks, shipped to beta testers ~4 weeks later, and launched publicly ~4 weeks after that (~3 months total), despite the product still being crude.

## 4. Don't Reinvent Commodity Foundations—Focus on Your Core Differentiator
- **Build on Proven Platforms (Fork VS Code)**: After initially building their own code editor from scratch (using open-source primitives like CodeMirror and language servers), they realized VS Code represented 12+ years of work. Just as browsers build on Chromium, they switched to basing Cursor on VS Code so they could spend all their time on the AI layer.
- **Be Pragmatic About Custom Models**: After getting burned by heavy scraping and training infrastructure in their CAD attempt, they started Cursor using off-the-shelf API models. Only in 2023+, once they had scale and product data, did they invest in custom models where it created a real product lever (such as Tab / next-edit prediction).

## 5. Design Controllable Form Factors for Today's Tech
- **Avoid Over-Automated "Universal Remote" UIs Early On**: Cursor's first prototype used a single key command where the AI tried to guess whether you wanted chat, a code suggestion, codebase search, or a long-running task—leaving users with too little control given late-2022 model limits.
- **Iterate Form Factors Around Real Workflows**: Through dogfooding and beta feedback, they shaped distinct, controllable features and progressively added codebase awareness, faster/more ambitious next-edit sequence predictions, and autonomous actions.

## 6. Protect Product Focus Against Loud Distractions
- **Resist Being Pulled Off-Strategy by Vocal Segments**: During 2023's slow early growth ("wandering the desert"), following every loud user request would have pulled Cursor toward non-coders or single-tech-stack tools rather than staying a horizontal tool for professional engineers.
- **Product Quality Beats Premature Growth Engineering**: A two-month "growth engineering" sprint in 2023 washed away compared to simply making the core product better; they chose to "live like monks" and focus relentlessly on product quality.

## 7. Let Product Quality Compound Into Word-of-Mouth Growth
- **Compound Small Product Wins**: In a market where end-user preferences matter, making the product meaningfully better (codebase awareness, accuracy, speed, sequence prediction, agentic actions) shows up immediately in adoption—compounding Cursor from ~$1M in 2023 to ~$100M in 2024 (~10% week-over-week growth) and ~80% adoption in YC batches.
- **Pair Deep Technical Evangelism with Substance**: Early on, a co-founder built a niche following on X/Twitter by reading AI papers deeply and sharing thoughtful analysis (e.g., on Flan-T5), paired with a "movie magic" waitlist demo to seed initial users before word-of-mouth took over.

## 8. Stay Lean Early & Expect a "Long Messy Middle"
- **Leverage a Strong Co-Founding Team Before Hiring**: Four strong engineering co-founders allowed them to end 2023 with fewer than 10 people (though Truell notes they were likely too slow to hire early on and made early hiring missteps).
- **Code Still Matters in the "Messy Middle"**: As AI becomes more like a colleague or an advanced compiler that hides some code, professional engineers will still need to read, review, and edit the logic.

## 9. Advice to Engineering Students & Young Builders
- **Treat Programming & CS as Enduring General Education**: Like math, programming builds durable mental models that won't disappear; in fast-moving fields, the specific facts you study in school matter less than learning *how to learn* along the way (and building strong fundamentals early prevents gaps later).
- **Build Things You Care About With People You Respect**: Resist simply "checking boxes" in school—focus deeply on building something up over time with collaborators you enjoy being around and respect.
