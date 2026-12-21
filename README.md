<p align="center">
  <img src="assets/gbvi_icon.svg" alt="GBVI" width="120">
</p>

<p align="center">
  <a href="https://openreview.net/forum?id=IzG8PUZzVA"><img src="https://img.shields.io/badge/ICLR-2027-blue" alt="ICLR 2027"></a>
  <a href="https://arxiv.org/abs/2612.29701"><img src="https://img.shields.io/badge/arXiv-2612.29701-b31b1b?logo=arxiv&logoColor=white" alt="arXiv"></a>
  <a href="https://hesychyz.github.io/gbvi/"><img src="https://img.shields.io/badge/Project%20Page-online-f2a600" alt="Project page"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white" alt="Python 3.14">
  <img src="https://img.shields.io/badge/PyTorch-2.11-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch 2.11">
</p>

# Semi-Implicit Belief Approximation with Learned Transport and Reweighting for POMDPs

> [Yunuo Zhang](https://yunuozhang.com/)<sup>1</sup>, [Nathaniel S. Keplinger](https://nkepling.github.io/)<sup>1</sup>, [Hongchao Zhang](https://hongchaozhang-hz.github.io/)<sup>1</sup>, [Baiting Luo](https://baitingluo.github.io/)<sup>2</sup>, [Ayan Mukhopadhyay](https://www.ayanmukhopadhyay.com/)<sup>3</sup>, [Abhishek Dubey](https://abhishekdubey.bio/)<sup>1</sup>
>
> <sup>1</sup>Vanderbilt University, <sup>2</sup>Toyota Motor Corporation, <sup>3</sup>William & Mary
>
> This is the official repository of **Generative Belief Variational Inference (GBVI)**, a belief representation for POMDPs in which observations carry no information about the state for many consecutive timesteps.
> - **Transport**: a memory-conditioned Hamiltonian flow carries the belief components through the gap without letting them collapse.
> - **Reweighting**: a gated recurrent memory shifts the weights in a single update when an informative observation arrives.
> - **Learned from observations alone**: no access to the ground-truth state, and the belief plugs into standard RL algorithms such as PPO.

## TODO
- [ ] Release the GBVI belief model and training code
- [ ] Release the environments: Symmetric Light-Dark, occluded Atari, and Area Search
- [ ] Release the baselines
- [ ] Release the evaluation code, including the belief-error metric on Area Search

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{zhang2027gbvi,
  title     = {Semi-Implicit Belief Approximation with Learned Transport and Reweighting for {POMDPs}},
  author    = {Zhang, Yunuo and Keplinger, Nathaniel S. and Zhang, Hongchao and Luo, Baiting and Mukhopadhyay, Ayan and Dubey, Abhishek},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027},
  url       = {https://arxiv.org/abs/2612.29701}
}
```

## Contact

If you have any questions about the paper or the code, please feel free to reach out to yunuo.zhang@vanderbilt.edu
