# Research Questions

**Project:** TerraNav AI  
**Status:** Preliminary questions; subject to revision after literature review.

## Main question

Can an autonomous planetary rover learn to navigate unfamiliar terrain safely by combining visual terrain understanding, uncertainty-aware few-shot adaptation, and risk-sensitive reinforcement learning, while transferring its learned policy from simulation to previously unseen environments?

## Preliminary hypothesis

Few-shot adaptation of visual terrain representations, combined with uncertainty-aware risk-sensitive navigation, may improve lower-tail navigation performance on held-out terrain conditions compared with non-adaptive and risk-neutral baselines.

This hypothesis is falsifiable and is not a claim of novelty or demonstrated performance.

## RQ1 — Few-shot terrain adaptation

Can few-shot adaptation improve terrain understanding on unseen terrain domains?

**Investigation:** Compare zero-shot perception, few-shot adaptation, and conventional fine-tuning using controlled support/query episodes. Consider 1-shot, 5-shot, and 10-shot settings.

## RQ2 — Predictive uncertainty

Does predictive uncertainty improve navigation safety?

**Investigation:** Compare uncertainty-aware and uncertainty-blind decision policies. Evaluate both the usefulness and calibration of uncertainty estimates.

## RQ3 — Risk-sensitive reinforcement learning

Does risk-sensitive reinforcement learning reduce catastrophic failures under distribution shift?

**Investigation:** Compare expected-return and risk-sensitive baselines on held-out terrain configurations. Report success as well as failure severity and lower-tail episode cost.

## Candidate measures

- Perception: mIoU, per-class IoU, calibration error.
- Navigation: success rate, path length, navigation time, collision rate, mobility failures.
- Risk: CVaR of episode cost, worst-case performance, catastrophic failure rate.
- Generalization: performance on held-out terrain and changes in lighting, camera conditions, and rover dynamics.
- Efficiency: number of labeled adaptation examples and computational cost.

## Open questions

- Which terrain domains and physical properties should define the train/test split?
- What constitutes a catastrophic failure, and how should its severity be measured?
- Which CVaR convention and confidence level will be used?
- Is adaptation online, episodic, or performed between missions?
- Which simulator and rover dynamics are feasible on available hardware?
- What prior work already studies overlapping combinations of these components?
