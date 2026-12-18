# Principles from Chelsea Finn: "This is the State of the Art in Robotics"

## 1. Combine General-Purpose Models With Real-World Reliability
- **Two Pillars of Physical Intelligence**: Building impactful robotics requires both (1) **general-purpose foundation models** that enable any robot to do any task in any environment, and (2) **bringing those models into the real world** with >90–99%+ reliability on workflows people actually care about (beyond impressive demo videos) [1, 2, 3, 4].
- **Measure Throughput, Not Just Demos**: Videos don't show everything—evaluate real-world performance quantitatively using **throughput**, which couples both **success rate** and **speed** (e.g., cardboard boxes constructed, labeled, and stacked per hour) [10, 11].

## 2. Scale Real-World Reinforcement Learning (RL) Without 700-Robot-Day Costs
- **Automate Iteration Beyond Manual Tuning**: Collecting data, training, and manually relabeling edge cases improves models initially, but humans get tired and cannot manually tune systems to 99%+ reliability. Systems must iterate autonomously on failures via RL [3, 4].
- **Adapt LLM RL Recipes for Physical Hardware**: Language-model RL algorithms (like PPO and GRPO) rely on 1M–10M+ cheap compute rollouts; running 1M one-minute robot attempts in the physical world would take ~700 robot days [4, 5].
- **Two Unlocks for Sample-Efficient Physical RL**:
  1. **Terminate Dead-End Trajectories Early**: Use human interventions when needed to stop hopeless rollouts (e.g., trying to fold two cardboard boxes stuck flush together) so the robot doesn't waste physical time or learn useless trajectories [6, 8].
  2. **Train an Amortized General-Purpose Value Function**: Instead of rolling out 10–50 attempts per single prompt, train a general value model across diverse robot videos to predict time-to-success and recognize forward vs. negative progress (e.g., accidentally unfolding a shirt or retrieving an item from a fridge) [7, 8].
- **RL Post-Training Delivers 2x Throughput**: Combining foundation model pre-training, SFT, and RL post-training achieved **~2x higher throughput** than SFT and **>90% success** on complex, timing-sensitive tasks like making espresso/lattes [9, 11].

## 3. Add Memory & Context for Long-Horizon Autonomy
- **Move Beyond Stateless Sensor-to-Action**: Most state-of-the-art robot foundation models have zero memory and only react to current camera readings—which works for short repetitive motor skills, but fails on multi-step, 10–15 minute autonomous workflows (like cleaning a kitchen) that require tracking completed steps [12, 13, 14].
- **Solve the Video-Token Context Bottleneck**: Naively feeding 10 seconds of 4-camera video at 50 Hz (256 tokens/image) generates ~500,000 tokens in real time, making compact memory mechanisms essential [13].

## 4. Push Robotics From "BERT-Era Fine-Tuning" to "GPT / DALL-E Era" Generalization
- **Goal 1 — Out-of-the-Box Generalists (No Per-Task Fine-Tuning)**: Just as NLP moved from BERT (requiring task-specific fine-tuning) to GPT (working out of the box), a single pre-trained model ($\pi_{0.7}$) should match or outperform fine-tuned SFT and RL specialists across tasks like coffee making, box building, shirt folding, screw assembly, and trash bag replacement [15, 16, 17, 21, 22].
- **Goal 2 — Compositional Generalization**: Like DALL-E combining "avocado" + "chair," robots must recombine known concepts, objects, and skills in novel ways without needing every combination in training data [15, 17, 18]:
  - *Novel appliances/objects*: Operating a rare air fryer with a sweet potato despite no intentional air-fryer training data [23].
  - *Cross-embodiment transfer*: Folding shirts out of the box on a completely different, much larger industrial robot arm with different link lengths and joint configurations [24, 25].
  - *Emergent equivariance*: Automatically transferring a task (pinwheel assembly) from the right hand to the left hand after an unexpected error, even when never seen in pre-training or post-training [37, 38].

## 5. Leverage All Heterogeneous Data—Unlocked by Metadata Prompting
- **Train on Every Available Modality**: Combine diverse robot demonstrations (including low-quality data), RL rollout attempts, human videos, and web data into a sufficiently large model [19].
- **Respect Train-to-Test Alignment**: Web data and human videos help with high-level reasoning and semantic context, but watching Roger Federer doesn't teach you to play tennis—robots still need real-world embodied experience on their own platforms (teleoperation first, scaling toward autonomous real-world rollouts) [30, 31, 32].
- **Prompt With Context & Metadata**: Conditioning the model on memory, task instruction, immediate **subtask instructions** (from a high-level policy), **metadata** (episode quality and length), and optional **subgoal images** (from a world model) unlocks heterogeneous data [20, 21]. Without metadata prompting, adding low-quality data (80% → 100%) degrades performance; *with* metadata prompting, even low-quality data improves performance [26].

## 6. Focus on True Bottlenecks & Test Design Choices Empirically
- **Don't Over-Optimize Non-Bottlenecks**: Both joint-space control and 3D gripper control work well (while direct motor voltages/torques offer stiffness control trade-offs)—focus engineering effort on actual bottlenecks [33].
- **Test "Imagination" Empirically**: Predicting future subgoal images via a world model improves performance (e.g., on shirt folding), though strong models also perform surprisingly well without it—use a strong dataset to test architectural choices directly [34, 35].
- **Surpass Human Teleop Speed**: Because human teleoperators are often slow, use RL (and techniques like RL tokens) to learn policies faster than human demonstrations, or speed up data collection itself [36].

## 7. Build Reliable On-Robot Software & Embrace Frontier Uncertainty
- **Full-Stack Execution Matters**: Deploying physical AI across diverse embodiments (bimanual arms, drones/quadcopters, surgical robots, warehouse packaging, laundry) requires reliable **on-robot software infrastructure**, not just ML research [28, 29].
- **Learn to Operate Under Uncertainty**: At the frontier of AI and startups, no one knows the exact best path over 6-month, 2-year, or 10-year horizons—learning to navigate uncertainty is a core advantage [29].
