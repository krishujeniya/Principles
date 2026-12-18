# Principles from Jared Kaplan: "Scaling and the Road to Human-Level AI"

## 1. Understand the Two Phases of AI Training & Their Scaling Laws
- **Pre-Training + Reinforcement Learning (RL)**: Contemporary AI models (like Claude and ChatGPT) rely on two fundamental training phases:
  1. **Pre-Training**: Learning correlations and predicting the next token across massive corpora of human text and multimodal data.
  2. **Reinforcement Learning (RL)**: Reinforcing helpful, honest, and harmless behaviors and useful task execution through feedback signals.
- **Scaling Laws Govern Both Phases**: Both pre-training (compute, dataset size, and model size over many orders of magnitude) and RL (e.g., ELO scores on games like Hex) follow precise, predictable scaling trends—meaning AI progress is driven systematically by "turning the crank" on compute in both phases.

## 2. Track AI Progress Along Two Axes: Flexibility & Task Time Horizon
- **Flexibility / Modalities (Y-Axis)**: Move from narrow, single-domain systems (like AlphaGo) to broad models that handle all human modalities—from text to multimodal inputs and eventually robotics.
- **Task Time Horizon (X-Axis)**: Measure how long it would take a human to complete the tasks AI can perform. Empirical benchmarks (METR) show this time horizon **doubling roughly every 7 months** (reaching hours-long software tasks and trending toward days, weeks, months, or years—eventually enabling many AI models working together to match whole human organizations or scientific communities).
- **Self-Correction Unlocks Exponential Horizon Growth**: Modest improvements in a model's ability to notice mistakes when plans hit reality and self-correct can roughly double how far it gets before getting stuck.

## 3. Build the Four Remaining Ingredients for Human-Level AI
- **Organizational Knowledge**: Train models that don't start as a blank slate, but operate with the accumulated context of someone who has worked inside a specific company, organization, or government for years.
- **Persistent Memory**: Separate memory from general knowledge—enable models to save, store, and retrieve files/records so they can track progress across long-horizon tasks and multiple context windows (e.g., as introduced in Claude 4).
- **Nuanced Oversight & Supervision**: Move beyond crisp, binary verification (passing unit tests or math problems) to AI-assisted nuanced reward signals that teach models fuzzy skills (good jokes, good poems, good research taste) and provide step-by-step feedback on long-horizon tasks rather than sparse end-of-task pass/fail.
- **Expanded Modalities & Complexity**: Continue scaling from text to multimodal models and physical robotics.

## 4. Build at the Frontier & Leverage AI for AI Integration
- **Build Things That Don't Quite Work Yet**: Because models improve rapidly, build ambitious products at the bleeding edge (even if current models like Claude 4 fall slightly short), knowing the next model generation (e.g., Claude 5) will unlock their full value.
- **Use AI to Accelerate AI Integration**: AI is advancing faster than humans can integrate it into products, companies, and science—use AI itself to speed up integration.
- **Look Beyond Coding for Rapid Adoption**: Software engineering was an obvious early fit; a major opportunity for builders is discovering which fields beyond coding can adopt AI just as fast.
- **Target 70–80% Reliability Use Cases & Human–AI Collaboration**: While some domains require 99.9% accuracy, building where 70–80% is good enough lets you operate right at the frontier. For advanced tasks, focus on **human–AI collaboration** (humans in the loop), as AI can be brilliant while still making basic mistakes.
- **Exploit AI's Cross-Disciplinary Breadth**: Because pre-training absorbs human civilization's knowledge, there is major untapped value in fields (like biology or history) that require synthesizing insights across many disciplines that no single human expert holds.
- **Prefer Frontier Capabilities Over Orchestrating Weak Models**: End-to-end capable frontier models are often far more convenient than forcing humans to slice complex tasks into tiny pieces for weaker models.

## 5. Apply a Physicist's Mindset to Research & Scaling Diagnostics
- **Ask "Dumb," Macro Questions & Make Trends Precise**: Look for the biggest macro trends and quantify them rigorously (e.g., asking whether convergence is a power law, quadratic, or exponential). Finding a steeper slope on a scaling law is the "holy grail" because it compounds your compute advantage.
- **Use Large-Scale Limits & Simple Foundations**: Treat massive neural networks (billions/trillions of parameters) using large-matrix limit approximations rather than forcing overly specific physics analogies—and remember current AI training is only ~10–15 years old, so basic questions remain wide open.
- **Use Scaling Laws as a Diagnostic Tool**: When scaling appears to break, assume first that something is broken in training (architecture, training bottleneck, or numerical precision) rather than assuming scaling laws have failed.
- **Treat Interpretability Like Neuroscience (With Full Observability)**: Reverse-engineering how AI models work resembles biology/neuroscience, with the massive advantage that in AI you can measure every neuron and synapse.

## 6. Career & Ecosystem Principles
- **Follow Fast-Moving Frontiers & Great People**: Leave slow-moving areas when progress stalls, stay open-minded despite early skepticism, and surround yourself with deep, curious people (like future co-founders).
- **Stay Relevant by Mastering Frontier Integration**: As models become vastly more capable, the highest-leverage skills are deeply understanding how they work, efficiently leveraging and integrating them, and building at the frontier.
