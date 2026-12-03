# Dynamic Slot Topology: In-Loop Structural Editing for Variable-Cardinality Object-Centric Learning

[![TMLR 2026](https://img.shields.io/badge/TMLR-2026-blue.svg)](https://openreview.net/forum?id=hJr9cnGL1d)
[![OpenReview](https://img.shields.io/badge/OpenReview-hJr9cnGL1d-8c1b13.svg)](https://openreview.net/forum?id=hJr9cnGL1d)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Official repository for the **TMLR 2026** paper:

**Dynamic Slot Topology: In-Loop Structural Editing for Variable-Cardinality Object-Centric Learning**  

---

## News & Release Status

- **[Dec 2026]** Paper accepted to **Transactions on Machine Learning Research (TMLR)**!
- **Code Release**: We are currently cleaning and organizing the codebase for public release. Planned release items:
  - [ ] Core Dynamic Slot Topology (`DST`) Slot Attention aggregator module
  - [ ] Image training & evaluation scripts and configs (ClevrTex, MS COCO, PASCAL VOC across MLP, Transformer, and Diffusion decoders)
  - [ ] Video training & evaluation scripts and configs (VideoSAUR + DST on YTVIS-HQ, YTVIS-2022, MOVi-C/D/E)

---

## Overview

Most Slot Attention models fix the number of competing slots before observing the scene: too few slots force multiple objects into a shared representation, while too many fragment a single object across redundant slots. Selecting or pruning slots only after refinement cannot change the attention competition that produced them.

**Dynamic Slot Topology (DST)** makes the active slot set part of the refinement loop itself within a static seed-plus-reserve tensor budget:

- **Liveness-gated routing**: Continuous per-slot liveness and hard activity directly enter the slot-softmax logits, so structural edits reshape subsequent token competition.
- **Four structural operators**: **Kill** (remove weakly supported slots), **Merge** (consolidate high-overlap duplicates), **Birth** (activate a reserve from unexplained residual tokens), and **Split** (spawn a child from diffuse, high-mass slots).
- **In-loop stabilization**: Warm-up, per-call edit rate limits, and slot cooldown prevent immediate structural reversals while routing re-equilibrates.

## Citation

If you find this work useful in your research, please cite:

```bibtex
@article{abdelqader2026dst,
  title={Dynamic Slot Topology: In-Loop Structural Editing for Variable-Cardinality Object-Centric Learning},
  author={Abdel-Qader, Ahmad and Radwan, Ahmed and Shehata, Mohamed S. and Chaaban, Anas},
  journal={Transactions on Machine Learning Research},
  issn={2835-8856},
  year={2026},
  url={https://openreview.net/forum?id=hJr9cnGL1d}
}
```

---

## License

This project is released under the [MIT License](LICENSE). *(Update if you chose Apache-2.0.)*

## Acknowledgments

Our evaluation pipelines build on open-source implementations from [MetaSlot](https://github.com/lhj-lhj/MetaSlot), [RandSF.Q](https://github.com/Genera1Z/RandSF.Q), [DINOSAUR](https://github.com/amazon-science/object-centric-learning-framework), and [VideoSAUR](https://github.com/martius-lab/videosaur).
