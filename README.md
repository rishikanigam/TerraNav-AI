# TerraNav AI
### Risk-Aware Simulation-to-Real Learning for Autonomous Planetary Rover Navigation

TerraNav AI is an exploratory research project investigating how an autonomous planetary rover can navigate unfamiliar terrain by combining visual terrain understanding, uncertainty-aware few-shot adaptation, and risk-sensitive reinforcement learning.

> **Research status:** Proposal and repository scaffold. The methods described here are research directions, not completed or validated capabilities. No experimental results are claimed.

## Research question

Can an autonomous planetary rover learn to navigate unfamiliar terrain safely by combining visual terrain understanding, uncertainty-aware few-shot adaptation, and risk-sensitive reinforcement learning, while transferring its learned policy from simulation to previously unseen environments?

## Motivation

A rover must make navigation decisions from imperfect observations while encountering terrain with different physical properties. Sand can cause wheel slip or sinkage; rocks can create collision hazards; slopes can threaten traction and stability; unfamiliar terrain can produce perception uncertainty and distribution shift.

A successful navigation system should therefore consider not only goal progress, but also the risk and severity of failure.

## Preliminary hypothesis

A navigation policy that incorporates visual terrain uncertainty and online few-shot adaptation may improve safety and generalization on held-out terrain compared with a conventional policy trained in a fixed simulation environment.

This is a hypothesis to test, not an established result. The literature review must determine whether the proposed combination addresses a genuine research gap.

## Research questions

- **RQ1:** Can few-shot adaptation improve terrain understanding on unseen terrain domains?
- **RQ2:** Does predictive uncertainty improve navigation safety?
- **RQ3:** Does risk-sensitive reinforcement learning reduce catastrophic failures under distribution shift?

## Proposed system

1. **Visual terrain perception** — semantic terrain understanding and predictive uncertainty.
2. **Few-shot adaptation** — update terrain representations from a limited number of examples.
3. **Traversability and risk estimation** — connect visual features and rover feedback to estimates such as slope, slip, and collision risk.
4. **Risk-aware navigation** — learn goal-directed actions while explicitly evaluating safety and lower-tail performance.
5. **Feedback and evaluation** — use observed mobility outcomes to assess and refine risk estimates.

The initial algorithmic candidates include SegFormer/U-Net perception baselines, deep ensembles for uncertainty, prototype-based few-shot adaptation, SAC as a continuous-control baseline, and CVaR-oriented risk evaluation. These are starting points for comparison, not final design decisions.

## Experimental plan

| Stage | Focus | Intended deliverable |
|---|---|---|
| 0 | Research foundations and literature review | Research proposal and experiment protocol |
| 1 | Terrain perception | Reproducible segmentation baseline |
| 2 | Few-shot adaptation | 1-, 5-, and 10-shot evaluation |
| 3 | Rover simulation | Environment with terrain and mobility measurements |
| 4 | Reinforcement learning | SAC and risk-sensitive baselines |
| 5 | Integration | Closed-loop navigation prototype |
| 6 | Evaluation | Baselines, ablations, and generalization results |
| 7 | Communication | Manuscript draft and research portfolio |

## Evaluation

Planned metrics include:

- **Perception:** mean/per-class IoU and uncertainty calibration.
- **Navigation:** success rate, path length, time, collision rate, and mobility failures.
- **Risk:** episode cost, lower-tail/CVaR performance, and catastrophic failure rate.
- **Generalization:** held-out terrain, lighting, camera noise, and rover dynamics.
- **Efficiency:** adaptation data requirements and computational cost.

Experiments should use held-out terrain configurations, multiple random seeds, confidence intervals, and ablation studies. Randomly splitting frames from the same simulated scene is not sufficient to demonstrate terrain generalization.

## Data and simulation direction

- **AI4Mars** is a candidate real-rover imagery source for visual terrain perception. Semantic terrain labels should not be treated as direct physical traversability labels.
- Simulator-derived measurements may be needed for quantities such as wheel slip, sinkage, slope, and collision risk.
- Lightweight prototyping should precede commitment to a high-fidelity simulator. Candidate environments in the research plan include Gazebo/ROS 2, NVIDIA Isaac Sim, and OmniLRS; hardware compatibility and simulator suitability remain to be assessed.

Dataset versions, licenses, splits, and provenance must be documented before use. Do not commit large datasets or model checkpoints to Git.

## Repository layout

```text
.
├── data/                  # Dataset instructions only; data stay outside Git
│   └── README.md
├── docs/                  # Research and implementation documentation
├── notebooks/             # Dataset audit and workflow notebooks
├── results/               # Documentation only until experiments are run
├── src/terranav/          # Python package scaffold
│   └── __init__.py
└── tests/                 # Package tests
```

## Getting started

The implementation is at an early scaffold stage. A minimal development environment can be created with:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

See [docs/methodology.md](docs/methodology.md) and [docs/experiment_protocol.md](docs/experiment_protocol.md) for the current plan.

## Implementation progress

The initial AI4Mars data workflow has been developed in Google Colab: dataset inspection, NAV label identification, image-mask pairing and auditing, visual inspection, preprocessing to 512 × 512, and validation of the PyTorch Dataset/DataLoader batch format. See [docs/data_pipeline_progress.md](docs/data_pipeline_progress.md) for the milestone record and [data/README.md](data/README.md) for dataset setup.

The next planned implementation milestone is a four-class U-Net segmentation baseline. Model training and evaluation results are not yet claimed.

## Research integrity

- Clearly distinguish planned methods from implemented methods and measured results.
- Record dataset versions, licenses, preprocessing, and train/validation/test splits.
- Compare against meaningful baselines and report negative results.
- Do not describe evaluation on Mars imagery alone as physical sim-to-real transfer.
- Do not claim novelty until the related literature has been reviewed systematically.

## License

This repository is **not open source**. The [LICENSE](LICENSE) file reserves all rights to the copyright holder. Viewing and academic discussion are permitted under the terms stated there; copying, modification, redistribution, and other uses require prior written permission. No open-source license has been granted.
