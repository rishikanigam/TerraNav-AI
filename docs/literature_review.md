# Literature Review

**Status:** Reading plan. The entries below are topics/papers identified for study, not a completed critical review. Verify bibliographic details, publication status, and full-text versions before citing.

## Priority reading

1. **Hierarchical End-to-End Autonomous Navigation Through Few-Shot Waypoint Detection (2024)**  
   Focus: few-shot waypoint detection and hierarchical visual navigation.  
   Questions: What is the task formulation? How is few-shot learning implemented? Which environments, datasets, and metrics are used? What limitations are acknowledged?

2. **One-Shot Learning of Visual Path Navigation for Autonomous Vehicles (2022/2023 workshop publication)**  
   Focus: data-efficient visual path navigation.  
   Questions: What supervision is required, and how does the method generalize to unseen routes or environments?

3. **Anomaly Detection with Domain Adaptation (CVPR 2023)**  
   Focus: domain shift and feature adaptation.  
   Questions: Which source/target assumptions are made, and are they relevant to rover imagery?

4. **Active Vision Might Be All You Need: Exploring Active Vision in Bimanual Robotic Manipulation (ICRA 2025)**  
   Focus: active perception and perception-action coordination.  
   Questions: Could an analogous information-seeking behavior be formulated for rover terrain inspection?

5. **RAMAC: Multimodal Risk-Aware Offline Reinforcement Learning and the Role of Behavior Regularization (2026)**  
   Focus: risk-aware offline RL, distributional objectives, CVaR, and behavior regularization.  
   Questions: How does its offline-RL setting differ from the proposed simulator-based navigation setting? Verify the current full-paper version and publication status.

## Literature review table

| Paper | Problem | Method | Data/environment | Results | Limitations | Possible TerraNav connection |
|---|---|---|---|---|---|---|
| Few-shot waypoint detection | To be extracted | To be extracted | To be extracted | To be extracted | To be extracted | Few-shot visual navigation |
| One-shot visual path navigation | To be extracted | To be extracted | To be extracted | To be extracted | To be extracted | Data-efficient adaptation |
| Domain adaptation | To be extracted | To be extracted | To be extracted | To be extracted | To be extracted | Unseen terrain appearance |
| Active vision | To be extracted | To be extracted | To be extracted | To be extracted | To be extracted | Uncertainty-driven observation |
| RAMAC | To be extracted | To be extracted | To be extracted | To be extracted | To be extracted | Risk-sensitive RL |

## Research-gap discipline

The proposed integration of few-shot perception, uncertainty, traversability, and risk-sensitive navigation is not automatically novel. Review planetary rover mobility, terrain-aware planning, safe RL, domain adaptation, and visual navigation broadly. State a gap only after comparing assumptions, methods, and evaluation protocols across relevant work.
