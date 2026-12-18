# Principles from Chelsea Finn: "Building Robots That Can Do Anything"

## 1. Build General-Purpose Foundation Models Instead of Vertical-by-Vertical Companies
- **Escape the "One Company Per Application" Trap**: Traditionally, solving a robotics application (logistics, wet lab automation, kitchens, surgery) requires building an entire company from scratch—custom hardware, custom software, movement primitives, and edge-case handling.
- **Train a Generalist Physical Intelligence Model**: Just as coding assistants build on general foundation models rather than code-only models, develop a single general-purpose model (e.g., $\pi_0$) that enables any robot to perform any task in any environment.

## 2. Scale Is Necessary, But Not Sufficient—Real-Robot Diversity Matters
- **Know the Limits of Alternative Data Sources**:
  - *Industrial automation data* has massive scale but lacks behavioral diversity (it won't teach robots to enter disaster zones, make a sandwich, or bag groceries).
  - *YouTube / human video* has massive scale but suffers from an embodiment gap (we don't become expert tennis players just by watching Wimbledon).
  - *Simulation data* has massive scale but lacks realism (sim-to-real gap).
- **Invest in Large-Scale Real-Robot Data**: Real-world teleoperated robot data is irreplaceable for open-world generalization, though scale alone is subordinate to solving the core problem.

## 3. Start Simple, Then Make the Problem Incrementally Harder
- **Decompose Daunting Long-Horizon Tasks**: Before tackling a 10-minute, failure-prone task like unloading a dryer and folding crumpled laundry, start with the simplest version: folding and dynamically flattening a single-size, single-brand shirt on a flat table (e.g., 100M-parameter imitation learning at 50 Hz).
- **Ramp Difficulty Step by Step**: Only after mastering the simple case should you introduce harder variability (starting from crumpled piles, novel garments, and full bin/dryer unloading).

## 4. Adopt the Pre-Training + Curated Post-Training Recipe
- **Pre-Train Broadly, Post-Train Narrowly**: Inspired by language models, pre-train on *all* available robot data across tasks and embodiments, then post-train (fine-tune) on a **highly curated, consistent, high-quality** demonstration dataset.
- **Don't Start From Scratch for New Robots or Tasks**: Pre-training across diverse data allows rapid adaptation—even fine-tuning on a robot you've never seen in person (e.g., making coffee) or spinning up a brand-new mobile manipulator whose data is only **2.4%** of the pre-training mixture.

## 5. Scale VLM Backbones While Protecting Their Language Capabilities
- **Build on Pre-Trained Vision-Language Models (VLMs)**: Moving from small 100M–300M policies to a 3B VLM backbone (PaliGemma) with a flow-matching/diffusion action head improves execution speed, fold consistency, and zero-shot generalization to unseen items.
- **Prevent Gradient Deterioration**: Randomly initialized diffusion action heads can degrade the VLM's pre-trained language-following ability. Using **tokenized action prediction** and **stopping the gradient** from the diffusion head preserves VLM knowledge—boosting language-following accuracy from ~20% to ~80%.

## 6. Collect Diverse Environment Data to Close the Generalization Gap
- **Train Across Many Environments**: Collecting mobile manipulation data across 100+ unique rooms (real homes and mock kitchens/bedrooms) enables robots to succeed in completely unseen environments (e.g., brand-new Airbnbs) at nearly the same performance as target-environment training.
- **Shift Focus to the Next Bottlenecks**: Once diverse data closes the environment generalization gap (~80% success), the primary bottlenecks become higher reliability, execution speed, partial observability, and long-term planning.

## 7. Use Hierarchical VLAs & Synthetic Prompt Labeling for Open-Ended Control
- **Separate High-Level Planning from Low-Level Control**: Use a **hierarchical vision-language-action (VLA)** architecture where a high-level policy breaks open-ended human prompts and interjections into atomic subtask commands, and a low-level policy outputs target joint angles.
- **Synthetically Relabel Existing Robot Data**: Because collecting massive open-ended human-robot dialogue with real robots is hard to scale, use VLMs to generate hypothetical human prompts for existing robot trajectories—outperforming off-the-shelf frontier models that lack physical-world visual grounding.

## 8. Use Online Reinforcement Learning (RL) for Post-Training & Simulation for Evals
- **Define High-Quality Post-Training Data**: Post-training data depends on **consistency**, **efficient task completion**, and a **reliable strategy**.
- **RL Is the Robotics Analog of LLM Self-Generated Synthetic Data**: Online RL—where robots attempt tasks and learn from their own rollouts—will play a major role in post-training to achieve higher success rates and faster execution than imitation learning alone.
- **Use Simulation & Synthetic Data for Scalable Evaluation**: While simulation cannot replace real robot training data, it is uniquely valuable for evaluating generalization across 10+ new environments without physically transporting robots.

## 9. Invest in Real-Time On-Robot Infrastructure & Open-Source Ecosystems
- **Hit Real-Time Control Frequencies Without Lag**: Deploying foundation models on physical hardware requires low-latency, fast inference on the robot (e.g., maintaining 50 Hz control) alongside large-scale ML infrastructure for multimodal data ingestion and training.
- **Build Where Few Are Looking**: Major opportunities exist for builders in **on-robot software infrastructure** and **open-source robotics** (data collection, open models, bug fixes, and fine-tuning recipes).

## 10. Balance Compute Constraints Against Scale Discipline
- **Respect Both Academic and Industry Strengths**: Academia has less data-collection throughput, eval throughput, and compute—creating strong incentives for sharp algorithmic breakthroughs. Industry/startups excel at scaling data and large models, though abundant compute can lead to less careful, more wasteful experimentation if teams aren't disciplined.
- **Start with Tractable Real-World Tasks**: Begin with approachable applications (such as domestic chores alongside industrial tasks like inserting Ethernet cables and constructing cardboard boxes) to mature physical intelligence for broad real-world impact.
