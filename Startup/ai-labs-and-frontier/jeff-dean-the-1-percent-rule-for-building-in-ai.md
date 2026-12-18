# Principles from Jeff Dean: "The 1% Rule for Building in AI"

## 1. Apply the "1% Rule" for Startup Selection (Pick 0–1% AI Success Domains)
- **Test General Models First**: Before committing to a startup idea, test what general frontier models can already do in that domain [21, 22].
- **Avoid the 20% Trap—Target 0% or 1%**: If a general model already succeeds ~20% of the time, the capability is emerging and will likely be solved by more data and scale within 6–12 months. Look for problems where general models succeed **0% or 1%** of the time (things they likely won't solve for 2–3+ years) [20, 22].
- **Two Durable Startup Paths**:
  1. **Private/Personal Data Visibility**: Build products with access to private or personal information general models cannot see (e.g., organizing personal information rather than the world's information) [22, 23].
  2. **Affordable Niche Models**: Gather the right training data to train a specialized, highly accurate model for a hard problem without massive compute [23].
- **Win Through Passion & Focus**: Big labs focus on general models and hardware; a 2–3 person team can win by combining genuine excitement with a delightful, high-accuracy surface, specialized skills, or niche models [19, 20, 21].

## 2. Use First Principles & "Napkin Math" to Spot 10x–100x Bottlenecks
- **Do Back-of-the-Envelope Calculations**: Use napkin math to foresee scaling cliffs early—such as realizing in 2001 that Google's search index would fit in RAM across the fleet, or calculating in 2013 that 3 minutes/day of deep-learning speech recognition per user would require doubling Google's server fleet (sparking the TPU) [3, 6, 7].
- **Squint at Problems From First Principles**: Don't anchor on how a problem is solved today; look at bottlenecks and ask if a radically different solution yields **1–2 orders of magnitude (10x–100x)** improvement [9].
- **Specialize Just Enough, Not Too Narrowly**: Build general-purpose linear algebra hardware (like TPUs for low-precision dense linear algebra, delivering 30–80x energy efficiency and 20–30x lower latency) rather than over-specializing for one algorithm—so it survives architectural shifts like the invention of Transformers [7, 8].

## 3. Master Hardware & Energy Reality ("Energy & Data IO Decide AI Products")
- **Think in Energy & Data Movement, Not Just FLOPs**: Moving data from HBM to the processor takes **~1,000x more energy** than performing a math operation (~1 picojoule). Many problems founders call "model problems" (like large batch sizes and epochs) are actually **systems and data-IO problems** required to amortize that 1,000x data-movement cost [11, 12].
- **Know the 2026 AI Latency & Bandwidth Numbers**: Update "latency numbers every engineer should know" for AI: accelerator main-memory-to-on-chip bandwidth, energy per multiply, inter-chip interconnect bandwidth, chip-connectivity limits, and network bandwidth falloff at 10,000 chips vs. 500 chips [9, 10].
- **Bet on Specialized, Low-Latency Inference Hardware**: Inference is the key to making agents ubiquitous, and waiting on models hurts UX. Specializing inference hardware (minimizing data movement and supporting only needed low precisions) is today's "fits in memory" moment—potentially unlocking **50x lower latency** [3, 4, 13].

## 4. Harness Context Engineering, Skills, & Inference-Time Search for Agents
- **Progress Is Now Everything *Around* the Model**: Leverage has shifted beyond model size/parameters to **context engineering**—retrieval, tools, memory, problem decomposition into tool calls, and multi-agent orchestration. Anyone with an API can compete here without huge GPU clusters [14, 15].
- **Encode Expert Workflows as "Skills"**: Give base models structured "skills" (e.g., internal tooling instructions or summarized *Performance Hints*) so they can run iterative benchmark → code change → measure loops and use proprietary workflows they weren't trained on [16, 17, 18, 19].
- **Expect Multi-Day/Multi-Week Agent Runs**: Few people realize agents backed by capable models can already run for days or weeks on complex tasks (such as rewriting software in safer, faster programming languages) [4, 5].
- **Fix Step-30/50 Drift With Inference-Time Search**: Because open-loop agents often go off the rails around step 30–50, use **inference-time compute to search** across multiple plausible solution paths, keeping promising branches and discarding dead ends [17, 18].

## 5. Write Crisp Specs & Cultivate "Taste" as the Scarce Human Skill
- **Manage Agent Fleets With Crisp Design Docs**: Managing 50–100 agents requires specifying goals, guidelines, and rules clearly upfront; vague specs force agents to guess and diverge from your intent [24, 25].
- **Taste Is the Scarce Skill When Code Is Abundant**: When agents write the code, the decisive edge is **taste**—high-level wisdom on *which problem* is worth spending your time and AI compute on, rather than executing a boring problem well [25, 26].
- **Three Ways to Build Taste**:
  1. **Accumulate Experience**: Work on diverse problems to recognize what is just barely possible by combining past approaches [26].
  2. **Keep a 12-Month Prediction Log**: Write down what you think will matter in the next 12 months, pick one to build, and review the list a year later to calibrate your judgment [26, 27].
  3. **Run Crazy Thought Experiments**: Question assumptions everyone takes for granted (e.g., questioning 60 years of shrinking silicon transistors, or squinting at computations to invent MapReduce's checkpointing abstraction) [27, 28].

## 6. Automate the Scientific Method & Recursive AI Self-Improvement
- **Close the Automated Experimentation Loop**: The next wave (2027+) is automating ML itself and other measurable domains of science and engineering: orchestrators break objectives into subproblems, and low-latency automated loops propose, implement, run, and evaluate experiments (like AlphaChip and AlphaEvolve), potentially using learned validation models for fast approximations [2, 3, 28, 29, 30].
- **Optimize Discoveries Per Unit of Compute**: Automating small-scale experiment loops and integrating winning ideas into larger runs accelerates discovery across science, chip design, and model architecture [30, 31].

## 7. Persist Through Rejection & Build Meaningful Impact With Low-Ego Teams
- **Don't Let Gatekeepers Stop Useful Work**: When Dean, Hinton, and Vinyals' 2014 distillation paper was rejected by NeurIPS ("unlikely to have significant impact"), they published it on arXiv anyway—and today distillation powers industry-wide models like Gemini Flash. Even if rejected, keep going [31, 32, 33].
- **Optimize for Positive Impact & Excitement**: Whether joining a frontier lab (structure, great colleagues, immediate impact platform) or starting a small startup (high risk, high reward), work on things you genuinely care about and ask: *If the best possible outcome happens, will the world be meaningfully better—not just "kind of cool"?* [34, 35, 36]
- **Build Low-Ego, Complementary Teams & Grow Your Tool Belt**: Seek teammates with strong skills you lack whom you *delight* being around—low ego and team-oriented. Treat your career as a growing **tool belt of techniques** so you can solve future problems requiring four specialized tools instead of three [36, 37].
- **Chase Radical Frontier Problems**: Huge open opportunities include radically new inference hardware and algorithms **1,000x more data-efficient** (matching how an 18-year-old human outperforms or rivals models trained on 1,000x more data) [38].
