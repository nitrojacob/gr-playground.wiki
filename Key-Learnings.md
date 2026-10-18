# Key Learnings

## 1. The agent never thinks out of the box
As the testcase complexity increases, the agent autonomous runtime increases. At some point, the current architecture's limit reaches, and you see the agent tweaking parameters and running the testcase over and over for a long time. The agent never bails out and jumps out of the box for thinking. Human intervention was required.

At this point, intervene, and evaluate alternate architectures. This happened twice already in this project -- 
a. the automatic modulation classification algorithm where switch was made from heuristic decision tree -> ml
b. the channel identification where switch was made from ppd_heuristic -> cfar_heuristic


Perhaps a better Agent Architecture is to have an agent for architect that is given KPIs from the PRD, and then the architect delegating implementation tasks to workers, that way the architect agent should keep track of forward progress, and identify limits of current algorithm, and decide to switch to new algorithm. The human user should directly interact with only the Architect agent.

## 2. Data driven techniques are superior to heuristic in all ways.
We first engineered the Heuristic AMC where Spectral cumulants with heuristically decided thresholds for decision boundaries were used for modulation identification. Then we switched to a manual feature + MLP decision block which yielded better results. And finally we switched to deep learning approach, where we fed the raw IQ samples to a networks and let it learn the features and do the classification. This turned out to be better than the manual feature + MLP approach.