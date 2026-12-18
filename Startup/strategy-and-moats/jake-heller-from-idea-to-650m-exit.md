# Principles from Jake Heller: "From Idea to $650M Exit: Lessons in Building AI Startups"

## 1. Pick Ideas Based on What People Already Pay Humans to Do
Instead of guessing what people want, look at where money is already being spent on human labor across three categories:
- **Assist Existing Work**: Help professionals work faster and better (e.g., customer support, insurance adjusters, paralegals).
- **Replace the Work Altogether**: Offer the full AI-powered service directly (e.g., an AI-powered law firm, accountant, financial expert, or physical therapist).
- **Do the "Previously Unthinkable"**: Automate tasks that were economically impossible with human labor (e.g., having thousands of LLM instances read, categorize, summarize, and index hundreds of millions of documents).
- **1,000x Larger TAM**: Traditional SaaS captures ~$20/month per seat. AI taps into the combined salaries companies already pay people ($5,000–$20,000/month per role), expanding the addressable market dramatically.
- **Go After the Biggest Solvable Problem**: Focus on the largest problem you can solve with your technology and skill set—moving from incremental workflow tweaks to massive, life-changing impact.

## 2. How to Choose a Market (Ignore Competitors)
- **Don't Worry About Competitors**: Trillion-dollar knowledge-work markets won't be winner-take-all. Competitors often look scarier before you start building; once you build, you'll frequently out-execute them.
- **Target Already-Outsourced Roles**: Look for tasks companies already outsource (e.g., offshore) rather than core identity functions they insist on keeping in-house (e.g., Pixar storytelling).
- **Seek Widespread Pain & Domain Access**: Target big markets with a shared pain point across many companies where you have—or can acquire—deep domain knowledge.

## 3. Build Reliable AI Grounded in Domain Expertise
- **Know What Professionals Actually Do**: Don't fly blind or guess how an industry works. Either have domain experts on the team (30–40% of Casetext's staff, including engineers, were lawyers), go "undercover" to observe practitioners, talk to lots of customers, or pair technical founders with a domain-expert co-founder.
- **Work Backwards from the Best Practitioner**: Ask how the best person in that field would do the job if they had unlimited time and 1,000 simultaneous AIs, then map out their exact steps.
- **Keep Orchestration Simple**: For predictable 6–7 step workflows, plain Python functions passing outputs sequentially beat heavy frameworks (like LangChain). Only introduce agentic branching when the expert's approach genuinely depends on dynamic circumstances.

## 4. Obsess Over Evaluations (Evals) to Bridge the Demo-to-Production Gap
- **Demos ≠ Products**: Cool demos hit ~60–70% accuracy—enough to raise VC or sign pilots—but fail in production because LLMs are inconsistent.
- **Define "What Good Looks Like"**: Use domain expertise to define success criteria for both the overall task and every microtask (e.g., good vs. bad search queries, required document citations and page numbers).
- **Grind Through the 60% → 97% Curve**: Most teams quit at 60–61% accuracy. Spend weeks relentlessly tweaking prompts and adding evals until you reach ~97% (where the remaining 3% are human-like judgment calls).
- **Beta Readiness Bar**: Aim for at least 100 tests per prompt and 100 tests for the overall task (passing ~99/100) before launching a beta—or 1,000+ if possible.
- **Turn Real Customer Failures Into Evals**: Ship to beta with clear expectations, capture real (often messy) user inputs, and convert every customer failure into a permanent eval test.
- **Iterate Daily & Benchmark New Models**: Refine prompts continuously (even a single word can add 1% accuracy, which matters in law, medicine, and finance) and use eval frameworks (e.g., Promptfoo) to test new models as soon as they release.

## 5. Defeat the "GPT Wrapper" Fear by Building Deeply
- **Execution Creates Defensibility**: Don't be deterred by fears of building a "GPT wrapper." Once you build all the data integrations, verification checks, fine-tuned prompts, and model routing over two years, you will have built a system that competitors cannot easily replicate.

## 6. Stay Product-Obsessed at Every Stage (Seed to Series C)
- **An Awesome Product Is the #1 Sales & Marketing Engine**: Push back on investors who claim sales/marketing matter more than product. When Casetext had an okay product, sales was hard; when they shipped an exceptional LLM product, word of mouth and press flooded in and salespeople became "order takers."
- **Product-Market Fit First at Every Stage**: From Seed through Series A, B, and C, keep building a great product that achieves PMF as the primary goal. Treat HR, recruiting, culture, fundraising, and sales strictly as *means* to support the product—not ends in themselves.

## 7. Pricing & Packaging for AI Services
- **Price to Value, Not $20/Month SaaS**: When delivering end-to-end outcomes (e.g., reviewing a contract for $500 instead of a $1,000 law firm bill), anchor pricing on the value created (e.g., 10–20% of the savings or cost replaced).
- **Ask Customers How They Want to Pay**: Even when usage-based pricing makes sense in theory, enterprise buyers often prefer predictable budgeting (e.g., $6,000/seat/year or $500/month). Listen and give them the billing model they want.
- **Expect Long-Term Price Compression**: Competition will eventually drive AI service prices down to pennies on the dollar—tougher for margins unless defensible, but transformative for society.

## 8. Close the Trust Gap & Avoid "Pilot Extinction"
- **Prove Reliability Side-by-Side**: Enterprise buyers trust humans because they know how to train and manage them, whereas AI feels unfamiliar and risky. Build trust through head-to-head comparisons against their existing law firm or accountant, structured studies, and pilots.
- **Beware "Pilot Recurring Revenue" (PRR)**: Don't confuse temporary pilot revenue with durable ARR; many AI startups face a "mass extinction event" when pilots fail to convert.
- **Product = Pixels + Human Support ("Forward-Deployed Engineers")**: Your product isn't just the UI—it includes onboarding, training, customer success, and "boots on the ground" sitting next to customers to ensure real adoption and value.

## 9. Play the Long Game & Pivot Boldly on Platform Shifts
- **Startups Take Time**: Casetext was founded in 2013 and exited ~10 years later—prepare for a long journey.
- **Bet the Company When a True Shift Arrives**: Even at $20M revenue with 100 employees, getting early access to GPT-4 in summer 2022 led Casetext to stop everything and build CoCounsel from scratch.
