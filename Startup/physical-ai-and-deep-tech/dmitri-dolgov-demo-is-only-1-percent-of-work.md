# Principles from Dmitri Dolgov: "The Demo Is Only 1% Of The Work"

## 1. Move Fast and Ship Safely—Bridge the Four Gaps of Physical AI
- **Atoms ≠ Bits**: Unlike digital AI where "move fast and break things" works, breaking things in the physical world is unacceptable. Safety must be built into models and training recipes from day one as the foundation, not an afterthought. The best physical AI moments look like nothing happened—the task simply gets done safely and smoothly.
- **Overcome the Four Physical AI Gaps**:
  1. **Cost of Error Gap**: Digital mistakes cost a retry or token; physical mistakes can cost human lives with no undo button.
  2. **Latency Gap**: Digital assistants can take seconds or minutes, whereas a car at freeway speed moves ~100 feet per second—requiring millisecond decisions on onboard trunk compute.
  3. **Data Gap**: Digital AI had the internet's immense cache of pre-labeled human knowledge; there is no digitized internet for the physical world.
  4. **Validation Gap**: Digital AI can ship "good enough" on day one and let users find edge cases. Physical AI requires high safety and confidence *before* the first autonomous mile—yet real-world experience is irreplaceable, requiring crisp operating conditions, deployment parameters, and a rigorous framework to scale responsibly and earn trust.

## 2. Lesson 1: The Demo Is Only 1% of the Work ("Count Your Nines Before Demo Views")
- **Respect the Exponential Ladder of Nines**: Getting the first 90% or 99% (the demo) is the easy part (Waymo hit its initial 100,000-mile and ten 100-mile-route goals in ~18 months by 2010 with ~12 engineers). Turning a demo into a scalable rider-only service took ~15 years (before scaling exponentially to 20M+ trips, 200M+ miles, 500K trips/week, and launching 4 cities in a single day).
- **Each Additional "Nine" Takes ~10x More Effort & New Approaches**: At millions of miles per week, once-in-a-million-mile rare events become daily reality. You cannot reach 6 nines by simply doing the same bug-fixing longer—it requires fundamentally different architectures (such as full system redundancy and tiered fallback architectures).
- **Don't Spend on the Demo What You Should Save for the Nines**: Every AI breakthrough (ConvNets, Transformers, VLMs) makes demos 100x easier and triggers hype cycles, while the long tail moves much less. Stay honest about how many nines your product actually needs.

## 3. Lesson 2: Let Your Required "Nines" Dictate Your Architecture, Sensing, & Hardware
- **Avoid Early-Ramp Plateaus**: Every technology has a performance-vs.-effort curve that starts steep and flattens out. Don't pick a technical path just for a fast demo slope if it plateaus below the reliability your product requires.
- **Build Redundant, Complementary Sensing for Superhuman Autonomy**: While humans drive with eyes alone, matching humans or building an assist tool is very different from targeting strongly superhuman autonomy. Use **sensing redundancy** across complementary physics (cameras, lidar, radar) so a single obstruction (like a leaf or tree branch on a sensor, or total darkness with no headlights) cannot blind the agent.
- **Don't Anchor to Today's Hardware Prices**: Hardware costs drop and components commoditize across generations (Waymo is on its 6th-generation hardware suite, drastically simpler and cheaper). Betting your company on today's component prices is betting on an expiring number—design for the future and be ready to upgrade.

## 4. Lesson 3: Build the Muscle to Repeatedly Ride Tech Waves While Simplifying & Unifying
- **Bring Frontier Research Into Production Without Regressions**: Prototyping in an isolated "tiger team" is relatively easy; the hard organizational muscle is repeatedly rebuilding around major AI waves (ConvNets in 2013 → Transformers in 2017 → VLMs and world models today) and shipping them into safety-critical production without regressions, without breaking scaling stride, and while reducing fragmentation and complexity.
- **Move Complexity Upstream Into a Shared Foundation Model**: Waymo's Foundation Model is a **multimodal world action language model**—processing cameras, lidar, and radar; understanding physics, dynamics, and social semantics; modeling the effects of its own actions; and aligning with language/VLMs for general world knowledge.
- **Combine Fast Path, Slow Path, & Generative Planning**:
  - **Fast Path ("Lizard Brain")**: Reacts in milliseconds on raw sensor data for split-second safety-critical maneuvers (e.g., braking when a pedestrian or cyclist enters the path).
  - **Slow Path**: Uses deeper semantic reasoning where milliseconds aren't the bottleneck (e.g., recognizing a car on fire on the roadside even if the lane ahead is geometrically clear, and choosing a different route).
  - **Generative Decoder**: Predicts other actors' behavior and plans driving decisions—allowing a lightweight onboard specialization layer to run across different vehicle platforms and future commercial applications (trucking, personal vehicles).

## 5. Lesson 4: Follow "The Bitter Lesson" & Use Structure That Channels Scale
- **Scale General Compute and Data Over Handcrafted Rules**: Per Rich Sutton's *Bitter Lesson* (2019), general methods leveraging massive compute and data always beat handcrafted human knowledge. Invest compute and data in high-capacity foundation models for superior scaling laws, then distill into smaller, efficient models for real-time onboard execution.
- **Channel Scale With Intentional Structure**: Structure that fights scale always loses; structure that channels scale always wins. Bet on maximally learned, minimally constrained systems, using intermediate structured representations to mix-and-match large-scale training, closed-loop evaluation, and strong verifiable feedback signals (metrics, loss functions, and RL recipes).

## 6. Lesson 5: Build Closed-Loop Generative World-Model Simulation
- **Treat the Simulator as a First-Class AI Model**: A physical AI simulator is not lightweight side tooling—building a realistic simulator is as hard as building the agent itself and requires a highly accurate **generative world model** that understands physics, semantics, traffic, and weather.
- **Pair Behavioral Realism With Sensing Realism**: Evaluating end-to-end models in **closed loop** requires both behavioral world models and realistic sensor world models (leveraging Google DeepMind's generative world model work).
- **Train & Evaluate on Purely Synthetic Edge Cases**: Closed-loop simulation lets you test and train on rare scenarios never seen in the real world (stopped freeway vehicles, a plane landing on a freeway, an elephant in an intersection, snow on the Golden Gate Bridge, or a dinosaur).

## 7. Lesson 6: Build a Three-Pillar AI Ecosystem & Data Flywheel
- **Build Three AI Systems, Not One**: At scale, you need:
  1. **The Agent** (the Waymo Driver)
  2. **The Simulator** (the virtual playground)
  3. **The Critic** (which rigorously evaluates, scores, and guides the agent on how to improve)
- **Share One Foundation World Model to Power the Flywheel**: All three pillars share reasoning and generative capabilities from the same foundation world model. Real-world deployment generates data → grounds and improves the simulator → creates harder edge cases for the critic to score and the agent to learn from → deploys a smarter agent into the real world.

## 8. Lesson 7: Models Are Table Stakes—Evals, Metrics, & Earned Trust Are Your Strategic Moat
- **Build Evals & Metrics Before Building the Product**: Model architectures and new ideas proliferate rapidly; without quantitative definitions of "good enough," you are flying blind and merely iterating on a demo. Evals and metrics steer your entire tech stack and measure the ROI of data and changes.
- **Validate the Full System (Safety & Readiness Framework)**: Model-level evals are not enough for physical AI—evaluate every physical, behavioral, offboard, and operational layer through a rigorous Safety and Readiness Framework.
- **Earn Trust Through Open, Evidence-Grade Proof**: You don't win trust with flashy demos or clever architectures; you earn it day by day in the field and by openly publishing safety data and research (e.g., 220M+ autonomous miles showing ~17x fewer serious-injury crashes than human drivers, preventing a serious injury roughly every 8 days). Models can be leaked and algorithms replicated, but hundreds of millions of real-world miles backed by publicly audited proof are a durable moat.
- **Stay Anchored to Mission & Customers**: Without serving your mission and customers, technology is just a science project.
