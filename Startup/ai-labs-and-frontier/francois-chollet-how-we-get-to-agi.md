# Principles from François Chollet: "How We Get To AGI"

## 1. Scaling Pre-Training Alone Does Not Produce AGI (Static Inference vs. Test-Time Adaptation)
- **Compute Costs Drop Predictably, But Pre-Training Hits a Wall**: Compute costs have fallen by two orders of magnitude per decade since 1940, fueling deep learning and LLM pre-training scaling laws. However, a ~50,000x scale-up of pre-trained base LLMs only raised ARC-AGI-1 accuracy from 0% to ~10% (compared to >95% for humans).
- **Fluid Intelligence Requires Test-Time Adaptation (TTA)**: True fluid intelligence does not emerge from cramming more data into static pre-trained models. Models must dynamically modify their own state and behavior at inference time (via test-time training, program synthesis, or chain-of-thought synthesis) to handle novel problems on the fly.

## 2. Define Intelligence as an Adaptive Process, Not Static Skill
- **McCarthy View vs. Minsky View**: Reject defining AI solely as performing human-like tasks (which leads to automation, e.g., 80% of economically valuable tasks). Adopt the McCarthy view: AI is about handling novel problems you have *not* been prepared for.
- **Avoid the "Category Error" (Process vs. Output)**: Intelligence is a process, and skill is merely its output. Confusing crystallized skill programs with intelligence is like confusing a **road network** (fixed A-to-B routes) with a **road-building company** (blazing new trails as needs evolve).
- **Formal Definition of Intelligence**: Intelligence is the conversion efficiency between past information (experience plus developer-imparted priors) and your operational area across novel, uncertain future situations.
- **Three Dimensions to Measure Intelligence**:
  1. **Static Skills vs. Fluid Intelligence**: The spectrum between fetching pre-recorded programs and synthesizing brand-new programs on the fly.
  2. **Operational Area**: Broad generalization across varied contexts (e.g., driving in any city) versus narrow, geofenced competence.
  3. **Information Efficiency**: How little data and practice are required to acquire a skill.

## 3. Avoid the "Shortcut Rule" by Measuring What Actually Matters
- **Engineers Can Only Build What They Measure**: How you define and measure intelligence shapes the questions you ask, the feedback signals you optimize, and the systems you build.
- **Beware the Shortcut Rule**: Optimizing a single flawed metric achieves the target at the expense of everything uncaptured ("hitting the target but missing the point"—e.g., the Netflix Prize winning model being too complex for production, or Deep Blue beating Kasparov without teaching us about general intelligence).
- **Exam-Style Benchmarks Mislead on AI**: Human exams assume test-takers haven't memorized all the questions and answers beforehand, an assumption that breaks down for LLMs.
- **Target Autonomous Invention, Not Just Automation**: Chasing task-specific skill yields economic automation; targeting fluid intelligence unlocks autonomous invention and accelerates scientific discovery.

## 4. Use Benchmarks as Diagnostic "Arrows" Built on Core Knowledge Priors
- **Make Priors Explicit and Minimal**: Build benchmarks on **Core Knowledge priors** mastered by any 4-year-old (objectness, elementary physics, basic geometry, topology, counting) so tasks cannot be crammed or hacked through memorization.
- **Look for the "Big Red Flashing Light"**: When an ordinary human or child easily solves a task that the most advanced AI fails, it signals that fundamental ideas are still missing.
- **ARC Is an Arrow, Not the Destination**: Benchmarks like ARC-AGI are tools to direct research toward unsolved bottlenecks—not a final proof of AGI.
- **Evolve Benchmarks as Paradigms Shift**:
  - **ARC-AGI-1 (2019)**: Challenged static deep learning; saturated rapidly once TTA arrived (acting as a binary test of nonzero fluid intelligence).
  - **ARC-AGI-2 (2025)**: Challenges reasoning/TTA systems on **compositional generalization** and deliberate thinking—feasible for ordinary people, hard to brute-force.
  - **ARC-AGI-3 (2026)**: Assesses **agency**—interactive exploration, discovering unknown controls, goals, and mechanics on the fly, and matching human **action efficiency**.
- **The AGI Litmus Test**: As long as it remains easy to invent tasks that are simple for ordinary humans but unsolvable by AI regardless of compute, we do not have AGI yet.

## 5. The Kaleidoscope Hypothesis: Abstraction Acquisition + On-the-Fly Recombination
- **The Universe Is Built from Isomorphisms**: Nothing is truly novel—complex reality is a recombination of a relatively small set of reusable "atoms of meaning" (**abstractions** such as invariants, structure, and repeated principles).
- **Two Core Operations of Intelligence**:
  1. **Abstraction Acquisition**: Efficiently mining reusable abstractions from experience.
  2. **On-the-Fly Recombination**: Efficiently selecting and recombining those abstractions into a new model adapted to the current situation.
- **Efficiency Matters in Both Data and Compute**: Current systems fall short on both—gradient descent requires 3–4 orders of magnitude more data than humans, and state-of-the-art TTA still burns thousands of dollars of compute on ARC-1 without scaling to ARC-2.

## 6. Combine Type 1 (Value-Centric) and Type 2 (Program-Centric) Abstraction
- **Two Complementary Forms of Abstraction**: Both compare instances and drop irrelevant details via analogy, but over different domains:
  - **Type 1 (Value-Centric / Continuous)**: Compares things via continuous distance functions; powers perception, pattern recognition, intuition, and deep learning / transformers.
  - **Type 2 (Program-Centric / Discrete)**: Compares discrete programs/graphs via exact structure matching and subgraph isomorphisms; powers explicit step-by-step reasoning, planning, rigor, and software refactoring.
- **Transformers Excel at Type 1, Struggle at Type 2**: Deep learning struggles with simple discrete algorithmic tasks like sorting a list or adding digits as token sequences.
- **Deep Learning Automates; Discrete Search Invents**: Every known AI system capable of genuine creativity or invention (e.g., evolutionary antenna design, AlphaGo Move 37, AlphaEvolve) relies on **discrete program search** over a domain-specific language (DSL).
- **Inverse Trade-Offs**: Machine learning (gradient descent) is compute-efficient but data-hungry; program synthesis (combinatorial search) is extremely data-efficient (fitting from 2–3 examples) but hits a combinatorial explosion wall.

## 7. Merge System 1 & System 2 via Deep-Learning-Guided Program Search
- **Use Intuition to Tame Combinatorial Explosion**: Like human chess players using Type 1 pattern-recognition intuition to narrow down candidate moves before doing Type 2 step-by-step calculation, AI must embed discrete program objects into a continuous latent space (like drawing a subway map) so fast, approximate distance judgments guide discrete search.
- **Build "Programmer-Like Meta-Learners"**: Future AI systems (the approach pursued at Chollet's lab, Ndea) will act like software engineers—synthesizing task-specific programs on the fly that blend deep-learning submodules (for Type 1 perception) with algorithmic modules (for Type 2 reasoning).
- **Maintain a Self-Improving Global Abstraction Library**: Search an evolving library of reusable building blocks (analogous to GitHub) to assemble models for new problems, upload newly synthesized abstractions back into the library, and continuously refine intuition over program space to unlock independent scientific discovery.
