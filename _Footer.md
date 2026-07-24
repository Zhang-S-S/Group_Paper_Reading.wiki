**【2026.7.24 Lin】**

*Huang R, Tang N, Xu J, et al. PolicySim: An LLM-Based Agent Social Simulation Sandbox for Proactive Policy Optimization[C]//Proceedings of the ACM Web Conference 2026 (WWW ’26). 2026: 4781–4792.*

> To enable proactive evaluation of social platform policies before real-world deployment, the authors introduce POLICYSIM, an LLM-based multi-agent simulation sandbox that models the bidirectional dynamics between user behavior and platform interventions.

> POLICYSIM contains two main modules. The user agent module integrates user profiles, social relations, and short- and long-term memory, and adapts Qwen2.5-3B-Instruct to real platform behavior through supervised fine-tuning and direct preference optimization. The intervention policy module implements recommender systems and exposure control, and uses a contextual bandit with graph-based message passing to optimize intervention actions from simulation feedback.

> Experiments on TwiBot-20 and Weibo evaluate both simulation realism and intervention effectiveness. POLICYSIM increases the cross-stance interaction ratio from 0.04 to 0.56 while reducing toxicity from 0.0556 to 0.0386. In the misinformation experiment, it limits the final misinformed-user ratio to 24%, compared with 40% without adaptive optimization, demonstrating its potential for pre-deployment policy assessment and iterative intervention optimization.