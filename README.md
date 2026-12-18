<h2 align="center">Hellinger Multimodal Variational Autoencoders</h2>

<p align="center"><a href="https://vothuckhanhhuyen.github.io">Huyen Vo</a> · <a href="https://machinelearning.uni-saarland.de/isabel-valera/">Isabel Valera</a></p>

---

<p align="center"><a href="https://proceedings.mlr.press/v300/vo26b.html"><img src="https://img.shields.io/badge/AISTATS-2026-b31b1b.svg" height="28" alt="AISTATS 2026"></a> <a href="environment.yml"><img src="https://img.shields.io/badge/python-3.5-3776AB?logo=python&logoColor=white" height="28" alt="Python"></a> <a href="https://pytorch.org/"><img src="https://img.shields.io/badge/PyTorch-1.4-EE4C2C?logo=pytorch&logoColor=white" height="28" alt="PyTorch"></a></p>

## Overview

Official PyTorch implementation for HELVAE, published at **AISTATS 2026**.

This repository is based on the implementation of the ICLR 2021 paper **[Generalized Multimodal ELBO](https://github.com/thomassutter/MoPoE)**.

<p align="center"><img src="plots/distributions_experts.png" width="100%" alt="PoE, MoE and Hölder aggregation of three Gaussian experts"></p>

## Setup

This code was developed and tested with:
- Python version 3.5.6
- PyTorch version 1.4.0
- CUDA version 11.0
- The conda environment defined in `environment.yml`

First, set up the conda environment as follows:
```bash
conda env create -f environment.yml  # create conda env
conda activate mopoe                 # activate conda env
```

Second, download the data, inception network, and pretrained classifiers:
```bash
curl -L -o tmp.zip https://drive.google.com/drive/folders/1lr-laYwjDq3AzalaIe9jN4shpt1wBsYM?usp=sharing
unzip tmp.zip
unzip celeba_data.zip -d data/
```
Please note that all the material downloaded are from the official implementation of the ICLR 2021 paper [Generalized Multimodal ELBO](https://github.com/thomassutter/MoPoE).

## Running

To select between the available models (MVAE, MMVAE, MoPoE, HELVAE, and MoHELVAE), set the script variable `METHOD` to one of the following values:
```
"poe" | "moe" | "joint_elbo" | "helvae" | "joint_helvae"
```
By default, each experiment runs with `METHOD="helvae"`.

### Running Bimodal Celeba
```bash
./job_celeba_helvae.sh
```

### Notebook for Toy Dataset Example
```
toy_dataset_helvae.ipynb
```

## Citation

```bibtex
@InProceedings{pmlr-v300-vo26b,
  title = {Hellinger Multimodal Variational Autoencoders},
  author = {Vo, Huyen and Valera, Isabel},
  booktitle = {Proceedings of The 29th International Conference on Artificial Intelligence and Statistics},
  pages = {2260--2268},
  year = {2026},
  volume = {300},
  series = {Proceedings of Machine Learning Research},
  month = {02--05 May},
  publisher = {PMLR},
  url = {https://proceedings.mlr.press/v300/vo26b.html},
}
```

## Acknowledgements

Our codebase builds on <a href="https://github.com/thomassutter/MoPoE">MoPoE</a>. We appreciate their great work!

## Contact

If you have any questions, please contact <a href="https://vothuckhanhhuyen.github.io">Huyen Vo</a> at <a href="mailto:vothuckhanhhuyenvn@gmail.com">vothuckhanhhuyenvn@gmail.com</a>.
