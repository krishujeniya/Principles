# Principles from Andrew Ng: "Building Faster with AI"

## 1. Execution Speed Predicts Startup Success
- **Speed Correlates with Success**: A strong predictor of a startup's odds of success is its execution speed.
- **Stay Current**: New AI technology enables startups to move much faster, with best practices still changing every 2–3 months.

## 2. Focus on the Application & Agentic Orchestration Layers
- **The AI Stack**: Semiconductors → Cloud/Hyperscalers → Foundation Models → Agentic Orchestration Layer → Application Layer.
- **Biggest Opportunities Are at the Application Layer**: Almost by definition, the application layer must generate the most value and revenue so it can afford to pay for the foundation models, cloud, and semiconductor layers underneath.

## 3. Adopt Agentic AI Workflows (Iterative Over Linear)
- **Move Beyond One-Shot Prompting**: Standard LLM prompting forces a model to write linearly from first word to last without using backspace.
- **Use Iterative Agentic Loops**: Have the AI write an outline, do web research/fetch context, write a first draft, critique it, and revise in a loop. Although slower per run, agentic workflows produce dramatically better work and are often the difference between an application working or failing.

## 4. Work Only on Concrete Ideas ("Concreteness Buys Speed")
- **Specify Enough Detail to Build**: A concrete idea is defined in enough detail that an engineer can go build it immediately (e.g., online MRI slot booking or a specific Gmail automation), whereas vague ideas ("use AI to optimize healthcare assets") cannot be built quickly.
- **Beware the "Vague Idea Trap"**: Vague ideas get lots of praise because when you're vague, you're almost always right. Concrete ideas may be right or wrong, but you can build and validate or falsify them fast.
- **Leverage Subject Matter Experts (SMEs)**: Good concrete ideas usually come from someone who has thought deeply about a domain ("wandering the idea maze"). An SME's gut can make rapid, high-quality decisions much faster than waiting to collect data.

## 5. Pursue One Clear Hypothesis—Then Pivot on a Dime
- **Commit Without Hedging**: Startups don't have the resources to hedge across 10 ideas at once. Pick one clear hypothesis, pursue it doggedly, and if data shows you're wrong, pivot on a dime to a different concrete idea.
- **Watch for Weak Domain Knowledge**: If every new piece of customer feedback causes you to pivot, your starting knowledge base in that sector is probably too weak—find someone with deeper domain expertise.

## 6. Accelerate the Build–Feedback Loop with AI Coding Assistants
- **Overcome Customer Acceptance Risk**: Most application startups fail not because they can't build the software, but because they build something nobody cares about.
- **10x+ Faster Prototyping**: While AI coding tools speed up production/legacy code by ~30–50%, they make quick-and-dirty standalone prototypes **10x+ faster**. Build 20 cheap prototypes to test what works, and don't worry if most proofs of concept never ship.
- **Write "Insecure" Prototype Code Locally—Secure Before Shipping**: When testing a prototype locally on your laptop, reliability, scalability, and security requirements are much lower. Always make winning prototypes secure and scalable before shipping to users (never leak PII or sensitive data).
- **"Move Fast and Be Responsible"**: Don't stop moving fast out of fear of "move fast and break things"—move fast while being responsible.
- **Use the Latest Agentic Coding Tools**: Being even half a generation behind (from autocomplete → AI IDEs like Cursor/Windsurf → highly agentic tools like Claude Code/Codex) creates a meaningful speed disadvantage.

## 7. Rethink "One-Way Doors" vs. "Two-Way Doors"
- **Code Is Less Precious**: Because AI coding tools have driven down the cost of engineering, code is no longer as scarce an artifact—teams can rebuild a codebase or switch schemas multiple times in a month.
- **Reversible Architecture**: Tech stack and architecture choices that used to be **one-way doors** (costly to reverse) are increasingly **two-way doors** (cheap to reverse).

## 8. Everyone Should Learn to Code
- **Reject "Don't Learn to Code" Advice**: Just as moving from punch cards to COBOL to modern IDEs made coding easier and expanded who coded, AI coding tools mean *more* people should learn to code—not fewer.
- **Code in Every Role**: Everyone across job functions (CFO, talent, recruiters, front desk) should learn to code so they can precisely tell a computer what they want and steer AI effectively.

## 9. Adapt to the Shifting Product Management Bottleneck
- **PM & Design Are the New Bottleneck**: Because engineering has sped up dramatically while product management and design have not, deciding *what* to build is increasingly the bottleneck—shifting traditional ratios (e.g., 1 PM to 4–7 engineers) toward far more PMs relative to engineers.
- **Hybrid Talent Wins**: PMs who can code and engineers with strong product instincts perform best.

## 10. Use a Portfolio of Rapid Product Feedback Tactics
- **Fastest to Slowest Feedback Menu**:
  1. **Your Own Gut** (fastest; effective if you're an SME).
  2. **3 Friends or Teammates**.
  3. **3–10 Strangers** in high-foot-traffic spots like coffee shops or hotel lobbies (asked respectfully).
  4. **100+ Testers** with prototypes.
  5. **A/B Testing** (often one of the *slowest* tactics because it takes time to ship and collect enough data).
- **Use Data to Sharpen Your Gut**: Don't just use A/B tests to pick A vs. B—sit down and analyze *why* your intuition was wrong so you update your mental model and make faster gut decisions in the future.

## 11. Build Technical AI Judgment to Avoid "Blind Alleys"
- **AI Knowledge Isn't Widely Diffused Yet**: Unlike mature fields (marketing, HR, sales, legal), AI best practices change rapidly and aren't widely diffused.
- **1 Bit of Judgment Saves 10x Time**: Making the wrong architectural choice (e.g., prompting vs. fine-tuning vs. agentic workflows, or voice latency design) doesn't just slow you down 2x—in practice it can send a team down a blind alley for 3 months instead of solving it in a couple of days.

## 12. Master Modular GenAI "Building Blocks"
- **Combinatorial Innovation**: Learning new GenAI building blocks (prompting, workflows, evals, guardrails, RAG, voice, async programming, ETL, embeddings, fine-tuning, graph DBs, etc.) gives you "Lego bricks" that combine **combinatorially/exponentially** to unlock brand-new applications.

## 13. Architect for Low Switching Costs Using Evals
- **Keep Foundation Models Swappable**: Architect software so switching between model providers is easy (e.g., using open-source tools like AI Suite) and use **evals** to benchmark new models as they release and switch automatically when a better model appears.

## 14. Build What Users Want First (Moats Come Later)
- **Product-Market Fit Before Moats**: Until you solve whether users really want your product, nothing else matters. Moats are often overhyped early on—most businesses start with a strong product and evolve a moat over time (via momentum, consumer brand, or hard-to-reach enterprise channels).

## 15. Learn to Use AI Tools to Remain Essential
- **Commanding Computers Is the Core Skill**: Because AGI is overhyped, humans will remain essential for a long time—and the people who know how to use AI tools to make computers do exactly what they want will be far more powerful than those who don't.
