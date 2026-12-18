# Principles from John Jumper: "AI is Revolutionizing Scientific Discovery"

## 1. Build Tools That Empower Others to Make Discoveries
- **Make Science Go Faster**: Aim AI systems at enabling real-world impact (e.g., helping sick people become healthy and go home from the hospital, accelerating medicine and vaccine development).
- **Act as an Amplifier for Experimentalists**: The guiding principle is building tools that allow scientists to make discoveries you could never make on your own (e.g., AlphaFold's ~35,000 citations and 100+ mentions in a single *Science* special issue on the nuclear pore complex). Even speeding up a field like structural biology by 5–10% creates enormous global value.

## 2. Follow Curiosity, Adapt to Constraints, and Focus on the Problem
- **Pivot When Work Doesn't Grab You**: When theoretical physics PhD work didn't resonate, Jumper pivoted to computational biology—combining his strengths (code, equations, hard thinking) with an applied purpose.
- **Innovate Around Resource Constraints**: When returning to grad school without custom ASIC simulation hardware, he didn't just do the same work with less compute; he learned statistics and machine learning to learn from data and algorithms instead of brute-force simulation.
- **Stay Method-Agnostic**: In AI for science, you don't care whether the solution ends up being an AI system or a traditional computer program—only that it solves the problem.

## 3. Invest in Research & Ideas—Not Just Data and Compute
- **The Three Components of ML**: Every machine learning breakthrough relies on **data**, **compute**, and **research**—and people talk too much about the first two and not enough about the third.
- **Ideas Amplify Data and Compute (100x Leverage)**: AlphaFold 2 trained on just **1% of the data** matched or beat AlphaFold 1, demonstrating that research ideas were worth roughly a **100-fold** increase in data.
- **Count the Compute of Failed Ideas**: Don't judge compute needs only by the final model run (e.g., 128 TPU v3 cores for two weeks); the true compute cost is all the experiments and ideas that *didn't* work along the way.
- **Small Teams Drive Breakthroughs**: Major ML advances are typically built by a small, focused group of smart people working rapidly with strong compute resources.

## 4. Stack Many "Midscale Ideas" Rather Than Chasing One Silver Bullet
- **Avoid Single-Headline Myths**: Swapping CNNs for a vanilla transformer yielded roughly the same results, and ablation studies showed celebrated components like equivariance / Invariant Point Attention (IPA) accounted for only ~2–3 GDT points out of AlphaFold 2's ~30 GDT improvement over AlphaFold 1.
- **Compound Discrete Ideas**: Transformative performance comes from **many discrete, identifiable midscale ideas** combined through extensive experimentation.

## 5. Grind Until You Cross the "Domain Relevance" Threshold
- **Optimize for Practitioner Utility**: Grind 1% at a time until your system crosses the accuracy bar that matters to real-world practitioners (e.g., experimental biologists who don't care about machine learning). Crossing that threshold is what makes the work transformative.

## 6. Validate on Blind, Held-Out External Benchmarks
- **Avoid Overfitting to Your Own Ideas**: Researchers naturally overfit to their own benchmarks, and real-world problems are almost always harder than training data because you must generalize from broad data to singular, high-stakes cases.
- **Use Blind Assessments**: External blind evaluations on unpublished answers (like the biennial CASP competition running since 1994) are essential both during development and for helping users decide whether to trust your system.

## 7. Maximize Accessibility to Build Trust & Word-of-Mouth
- **Ship Both Open-Source Code and Ready-to-Use Outputs**: Open-sourcing the code *and* releasing an easy-to-browse database (growing from 300,000 to 200 million protein predictions) created massive adoption.
- **Lower Friction for Social Proof**: Specialists can run code, but general biologists weren't convinced by CASP scores alone until they could click into a database, check their own unpublished proteins, and see it worked—triggering organic word-of-mouth trust.
- **Build on Shared Public Foundations**: AlphaFold was only possible because scientists 50 years earlier had the foresight to aggregate experimental structures openly in the Protein Data Bank (PDB).

## 8. Expect Emergent Capabilities & Unanticipated User Innovation
- **Let Users Discover New Use Cases**: When you train a powerful, aligned system on underlying rules, users will find emergent capabilities you never anticipated (e.g., researchers "prompt engineering" AlphaFold two days after release by linking two proteins together to predict protein–protein interactions).

## 9. Use AI to Accelerate Hypothesis Generation, Not Just Replace Validation
- **Science Is About Hypotheses, Not Just Structures**: Experimental validation still matters, but science progresses by forming and testing hypotheses.
- **Even Imperfect Predictions Unlock Breakthroughs**: Combined with human ingenuity, even an imperfect AlphaFold prediction allowed MIT's Zhang Lab to re-engineer a "molecular syringe" for targeted drug and gene-editor delivery in mouse brains after 100+ failed prior attempts.

## 10. Start Where You Have Data, Learn Underlying Rules, and Generalize Broadly
- **From Scattered Observations to General Models**: Start where rich natural observations exist (the scientific equivalent of "all the words on the internet"), train a model that learns the underlying rules to fill in the picture, and adapt those rules to downstream problems—moving from narrow foundational models toward broad, general scientific AI systems.
