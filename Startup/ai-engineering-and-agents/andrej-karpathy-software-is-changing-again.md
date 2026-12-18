# Principles from Andrej Karpathy: "Software Is Changing (Again)"

## 1. The Three Paradigms of Software (1.0, 2.0, 3.0)
- **Software 1.0**: Explicit code written by humans (e.g., Python, C++) to instruct a computer.
- **Software 2.0**: Neural networks, where the "code" is the weights/parameters learned by running an optimizer over curated datasets (with Hugging Face serving as the GitHub equivalent).
- **Software 3.0**: Programmable neural networks (LLMs), where **prompts written in natural language (English)** act as the programs.
- **Eating Through the Stack & Fluency**: Just as Software 2.0 replaced much of the C++ (1.0) code in Tesla Autopilot, Software 3.0 is eating through the software stack. Developers should be fluent in all three paradigms and fluidly transition between them depending on the task.

## 2. LLMs as Utilities, Fabs, and Operating Systems
- **Utilities**: LLM labs spend CapEx to train models (building the grid) and OpEx to serve intelligence over metered APIs (pay per million tokens), with utility-like demands (low latency, high uptime, consistent quality) and the ability to switch providers.
- **Operating Systems**: More accurately, LLMs are complex software ecosystems analogous to operating systems—with closed-source providers (like Windows/macOS) and open-source alternatives (like Linux/Llama). The LLM acts like the CPU, and the context window acts like memory.
- **1960s Computing Era**: Because LLM compute is expensive, models are centralized in the cloud and accessed as thin clients. Interacting via text is like using a terminal before a general GUI has been invented.
- **Flipped Technology Diffusion**: Unlike past transformative technologies (electricity, internet, GPS) that started with governments and corporations, LLMs were beamed directly to billions of everyday people overnight.

## 3. LLM Psychology & Limitations ("People Spirits")
- **Stochastic Simulations of People**: LLMs behave like "people spirits" with superhuman capabilities alongside cognitive deficits.
- **Anterograde Amnesia**: Like the protagonists in *Memento* and *50 First Dates*, LLM weights are fixed and their context window (working memory) is wiped every session. They do not natively consolidate knowledge over time like a human coworker—you must program their working memory directly.
- **Security Risks**: LLMs are gullible and susceptible to prompt injection and data leaks.

## 4. Building Partial Autonomy Apps
Instead of interacting directly with an LLM via raw text, build dedicated **partial autonomy apps** (e.g., Cursor, Perplexity) that combine traditional manual interfaces with LLM integration. Key properties include:
- **Context Management**: Packaging and managing relevant context (e.g., embedding models for files).
- **Orchestration**: Coordinating multiple LLM calls under the hood (chat models, diff-applying models, etc.).
- **Application-Specific GUI**: Providing visual interfaces (such as red/green code diffs or source citations) rather than raw text, because visual GUIs act as a "highway to your brain" for auditing fallible systems.
- **The Autonomy Slider**: Letting users dial the level of autonomy based on task complexity—from small completions to full-repo or deep-research agentic runs.

## 5. Optimizing the Human–AI Generation–Verification Loop
- **Speed Up Verification**: AI generates and humans verify. Because humans are the bottleneck, use custom GUIs and visual representations to make auditing as fast as possible.
- **Keep the AI on a Leash**: Overreactive agents producing massive diffs (e.g., 10,000 lines) are unhelpful because humans still must verify for bugs and security issues. Work in **small, incremental chunks** on a single concrete task and write **concrete prompts** (vague prompts cause verification to fail).
- **Iron Man Suits, Not Robots (The Decade of Agents)**: Drawing from 12+ years of self-driving experience (Waymo, Tesla Autopilot), full autonomy is tricky and still requires humans in the loop. Build "Iron Man suits" (human augmentations with an autonomy slider) rather than flashy autonomous-robot demos, and gradually slide the autonomy slider from left to right over the coming decade.

## 6. Everyone Is a Programmer ("Vibe Coding")
Because Software 3.0 is programmed in natural language (English), people no longer need 5–10 years of study to build software—everyone can program, giving rise to "vibe coding."

## 7. Building for Agents ("Meeting LLMs Halfway")
Digital information now has a third consumer alongside humans (via GUIs) and computers (via APIs): **agents** ("people spirits" on the internet).
- Make software and documentation natively accessible to agents using conventions like `llms.txt` (analogous to `robots.txt`), agent protocols (such as Anthropic's MCP), and LLM-friendly ingestion tools (like `gitingest` or DeepWiki), rather than forcing agents to click through human GUIs.
