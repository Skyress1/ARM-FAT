# ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial Attacks

**Eyüpcan Çelik and Mehmet Kemal Güllü**<br>
*Department of Electrical and Electronics Engineering, İzmir Bakırçay University, İzmir, Türkiye*

[arXiv:2612.51060](https://arxiv.org/abs/2612.51060) &nbsp; | &nbsp; [Method overview](#method-overview) &nbsp; | &nbsp; [Experiments](#experiments) &nbsp; | &nbsp; [Getting started](#getting-started) &nbsp; | &nbsp; [Citation](#citation)

This repository contains the official implementation of ARM-FAT. The manuscript extends our [earlier conference paper](https://doi.org/10.1109/SIU66497.2025.11112160), presented at the 33rd Signal Processing and Communications Applications Conference (SIU 2025).

## Abstract

The growing concerns regarding data privacy have propelled Federated Learning (FL) as a leading distributed machine learning paradigm, eliminating the need for centralized data pools. However, the distributed and heterogeneous nature of FL systems introduces critical security vulnerabilities, particularly rendering them highly susceptible to adversarial attacks. To address these threats, this study proposes a novel defense mechanism named Adaptive veRtex Mixup Federated Adversarial Training (ARM-FAT). Building upon the AVmixup algorithm, the proposed ARM-FAT method integrates a clean data representation loss and a robustness representation loss with an AVmixup loss term that is dynamically scaled by an adaptive coefficient based on cosine similarity.

To validate its efficacy, ARM-FAT is extensively evaluated against state-of-the-art adversarial training methods across multiple datasets (MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100), various deep learning architectures, diverse aggregation algorithms (FedAvg, FedProx), and varying client densities under both IID and non-IID settings. The experimental results demonstrate that ARM-FAT systematically outperforms or remains highly competitive with existing defense baselines against a wide spectrum of adversarial attacks. Ultimately, ARM-FAT presents a highly scalable and robust defense framework, ensuring the reliability of FL systems in real-world scenarios.

## Method overview

<p align="center">
  <a href="diagram.png"><img src="diagram.png" width="750" alt="Three clients download the global model, train on clean, adversarial, and AVmixup examples, and send local model updates to the server."></a>
</p>

<p align="center">
  <em>Figure 1. Overview of the proposed ARM-FAT framework, integrating natural loss, robust loss, and cosine similarity-based adaptive weighting during local training in federated learning.</em>
</p>

## Experiments

The repository contains **78 training notebooks**. Each runs one experiment for **50 communication rounds**. In each round, 10% of the clients participate and each selected client trains for three local epochs.

All four experiment groups compare **ARM-FAT**, AVmixup, MART, PGD-AT, and TRADES. The main comparison also includes standard training without adversarial examples (Non-AT).

| Experiment | Dataset and partition | Configuration | Notebooks |
| --- | --- | --- | ---: |
| Main comparison | MNIST, Fashion-MNIST, CIFAR-10, CIFAR-100 · IID and non-IID | FedAvg, 100 clients, 6 methods | 48 |
| Aggregation | CIFAR-10 · IID | FedProx, 100 clients, 5 methods | 5 |
| Model architecture | CIFAR-10 · IID | FedAvg, 100 clients, Small CNN, Large CNN, and VGG-8 | 15 |
| Number of clients | Fashion-MNIST · IID | FedAvg, 20 or 50 clients, 5 methods | 10 |

Every notebook reports clean accuracy and robust accuracy under PGD and Carlini & Wagner (CW) attacks. The main and client-count experiments also evaluate FGSM, BIM, and AutoAttack (AA). The FedProx experiments include AutoAttack as well.

## Getting started

The notebooks use PyTorch, Flower, and Ray. The [pinned environment](requirements.txt) targets **64-bit Windows, Python 3.8, and PyTorch 2.0.0 with CUDA 11.8**. The training code expects a CUDA-capable NVIDIA GPU.

Run these commands in PowerShell from the repository root.

```powershell
py -3.8 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

1. Open a training notebook, for example [ARM-FAT on CIFAR-10 with IID data and FedAvg](cifar10/cifar10_iid_fedavg_armfat.ipynb).
2. Run the cells in order with the notebook's own directory as the working directory. The notebooks use relative paths to load the supplied client partitions and selection schedules. Torchvision downloads the dataset on first use.
3. Inspect the final `history` cell for the per-round losses and accuracy metrics. Use round 50 for the final-round comparison.

## Repository guide

| Path | Contents |
| --- | --- |
| [`mnist/`](mnist/) · [`fashion_mnist/`](fashion_mnist/) · [`cifar100/`](cifar100/) | 12 FedAvg notebooks per dataset covering both IID and non-IID partitions |
| [`cifar10/`](cifar10/) | 12 FedAvg notebooks and 5 IID FedProx notebooks |
| [`different_model/`](different_model/) | CIFAR-10 experiments with Small CNN, Large CNN, and VGG-8 |
| [`different_number_of_clients/`](different_number_of_clients/) | Fashion-MNIST experiments with 20 and 50 clients |
| [`data/`](data/) | 10 JSON files mapping each client to its training sample indices |
| [100 clients](selected_clients.json) · [50 clients](selected_clients_50_client.json) · [20 clients](selected_clients_20_client.json) | Client IDs selected for each communication round |

**The supplied JSON files are ready to use.** To generate new partitions, run [`iid_data.ipynb`](iid_data.ipynb) or [`noniid_data.ipynb`](noniid_data.ipynb). To generate new client schedules, run [`select_client.ipynb`](select_client.ipynb). These notebooks overwrite the corresponding JSON files. Keep the supplied files to use the original experiment assignments.

## Citation

If you use ARM-FAT in your research, please cite our [arXiv preprint](https://arxiv.org/abs/2612.51060).

```bibtex
@misc{çelik2026armfatadaptivevertexmixup,
      title={ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial Attacks}, 
      author={Eyüpcan Çelik and Mehmet Kemal Güllü},
      year={2026},
      eprint={2612.51060},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2612.51060}, 
}
```

If you use the earlier [SIU 2025 conference paper](https://ieeexplore.ieee.org/abstract/document/11112160/), please cite it as follows.

```bibtex
@INPROCEEDINGS{11112160,
  author={Çelik, Eyüpcan and Güllü, Mehmet Kemal},
  booktitle={2025 33rd Signal Processing and Communications Applications Conference (SIU)}, 
  title={Enhanced Training with Adaptive Vertex Mixup Against Adversarial Attacks in Federated Learning}, 
  year={2025},
  volume={},
  number={},
  pages={1-4},
  keywords={Training;Data privacy;Adaptation models;Federated learning;Scalability;Signal processing algorithms;Signal processing;Robustness;Servers;Security;federated adversarial training;federated learning;adversarial attacks},
  doi={10.1109/SIU66497.2025.11112160}}

```
