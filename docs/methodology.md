# Preliminary Methodology

**Status:** Research plan, not an implemented or validated system.

## 1. Problem formulation

The rover receives observations and chooses motion commands while attempting to reach a goal without entering unsafe states. Visual appearance alone may not determine physical traversability: terrain semantics and mobility outcomes are related but distinct.

Candidate observation:
`s_t = (I_t, D_t, v_t, \\omega_t, G_t, U_t)`

where `I_t` is an RGB image, `D_t` is depth information, `v_t` and `ω_t` describe rover motion, `G_t` is the goal, and `U_t` represents perception uncertainty. The exact state representation depends on available sensors and simulator support.

Candidate continuous action:
`a_t = (v_t^{cmd}, \\omega_t^{cmd})`

## 2. Proposed modules

### 2.1 Visual terrain perception
Establish reproducible semantic-segmentation baselines (candidate architectures: U-Net and SegFormer-B0). Evaluate class-wise performance and uncertainty rather than relying only on aggregate accuracy.

### 2.2 Few-shot adaptation
Investigate prototype-based or metric-learning approaches. Construct support/query episodes and compare adaptation against zero-shot inference and fine-tuning. Report the number and selection of support examples.

### 2.3 Traversability and risk estimation
Investigate how visual features, geometry, and rover feedback can inform estimates of slope, slip, sinkage, and collision risk. Do not equate a semantic class label with a verified mobility label.

### 2.4 Navigation and risk
Use Soft Actor-Critic (SAC) as a candidate continuous-control baseline. Compare expected-return optimization with explicit risk-sensitive alternatives, potentially including distributional methods and CVaR-oriented objectives. Define the cost/reward convention carefully.

A candidate reward decomposition is:
`R_t = w_g R_{progress} - w_c C_{collision} - w_s C_{slip} - w_r C_{risk}`

This is a starting formulation; weights and terms require justification and sensitivity analysis. A reward penalty alone does not establish risk-sensitive optimization.

### 2.5 Safety layer and feedback
Investigate action constraints or a safety shield, subject to a clear definition of the safety model. Use observed rover outcomes to evaluate whether predicted risk corresponds to actual mobility failures.

## 3. Simulation-to-real scope

Begin with lightweight simulation to validate the environment interface and metrics. Move to physics-based simulation only after assessing hardware, stability, sensor support, and mobility physics. Test on held-out simulated conditions before making any sim-to-real claim.

Evaluation on real planetary imagery can test visual generalization; it does not by itself demonstrate transfer of a functioning controller to physical hardware.

## 4. Candidate tools

- PyTorch for model development.
- QGIS/SNAP or documented image-processing tools where relevant to geospatial data preparation.
- Candidate simulators: Gazebo + ROS 2, NVIDIA Isaac Sim, OmniLRS.

Final selection is pending a hardware and feasibility assessment.

## 5. Reproducibility

Record configurations, software versions, random seeds, dataset versions, preprocessing, split definitions, model checkpoints, and evaluation scripts. Separate training environments from test environments by terrain configuration, not merely by randomly splitting correlated frames.
