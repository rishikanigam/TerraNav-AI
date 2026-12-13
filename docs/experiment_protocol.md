# Experiment Protocol (Draft)

**Status:** Proposed protocol. No experiments or results are reported yet.

## General principles

- Define train, validation, and test environments before model development.
- Hold out terrain configurations/domains, not just random frames from the same scene.
- Use multiple random seeds and report uncertainty (for example, confidence intervals).
- Keep model selection separate from final test evaluation.
- Report compute, adaptation-data requirements, and failed runs.
- Predefine failure and catastrophic-failure criteria.

## Experiment matrix

| ID | Configuration | Main question |
|---|---|---|
| E1 | Conventional terrain segmentation | What is the perception baseline? |
| E2 | Few-shot adaptation | Does adaptation improve unseen-domain perception? |
| E3 | Predictive uncertainty | Are uncertainty estimates useful and calibrated? |
| E4 | Standard SAC | What is the navigation baseline? |
| E5 | Risk-sensitive navigation | Does explicit risk optimization improve safety? |
| E6 | Integrated system | Does the combination outperform individual components? |
| E7 | Domain randomization | Does training diversity improve held-out performance? |
| E8 | Ablations | Which components contribute to any observed gains? |

## Metrics

### Perception
- Mean Intersection over Union (mIoU)
- Per-class IoU
- Calibration error and reliability analysis

### Navigation
- Success rate
- Path length and navigation time
- Collision rate
- Wheel-slip and mobility-failure events

### Risk
- Episode cost distribution
- CVaR of episode cost (state the confidence level and convention)
- Worst-case performance and catastrophic-failure rate

### Generalization and efficiency
- Held-out terrain performance
- Robustness to lighting, camera noise, and rover-dynamics variation
- Number of adaptation examples and adaptation time
- Training/inference compute

## Baselines and ablations

At minimum, plan comparisons between:
1. Standard expected-return SAC.
2. SAC with a clearly specified risk penalty.
3. A selected risk-sensitive/distributional approach.
4. Risk-sensitive navigation with and without few-shot adaptation.

Ablate perception uncertainty, few-shot adaptation, and risk-sensitive optimization separately. Ensure comparisons use equivalent training budgets and evaluation conditions where feasible.

## Reporting template

For each experiment, record:
- Research question and hypothesis
- Dataset/environment version and split
- Configuration and random seeds
- Baseline and proposed method
- Metrics and aggregation procedure
- Results with uncertainty
- Failure analysis
- Limitations and deviations from protocol
