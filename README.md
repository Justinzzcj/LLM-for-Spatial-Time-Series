# Large Language Models for Spatial Time Series: A Survey

![54 papers](https://img.shields.io/badge/Papers-54-2563eb) ![23 datasets](https://img.shields.io/badge/Datasets-23-15803d) ![3 STRL paradigms](https://img.shields.io/badge/STRL_paradigms-3-c65d12) ![4 LLM roles](https://img.shields.io/badge/LLM_roles-4-7c3aed)

This collection accompanies the survey *Large Language Models for Spatial Time Series*. It brings together papers, code, and datasets for research on large language models (LLMs) and spatio-temporal representation learning (STRL).

## 📑 Table of Contents

- [Taxonomy](#taxonomy)
  - [Serial](#1-serial)
  - [Interleaving](#2-interleaving)
  - [Parallel](#3-parallel)
- [Datasets](#datasets)

## Taxonomy

Each paper appears once, grouped by STRL paradigm and primary LLM role. Tags after the links indicate additional roles. “Also in” marks a second STRL paradigm.

### 1. Serial

#### 🔹 LLM as Encoder

- **LLMGeovec** — Geolocation representation from large language models are generic enhancers for spatio-temporal learning.<br>
  `AAAI 2025` · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/33879) · Also in `Parallel`

- **UrbanMind** — Urban dynamics prediction with multifaceted spatial-temporal large language models.<br>
  `ACM SIGKDD 2025` · [Paper](https://dl.acm.org/doi/10.1145/3711896.3737177) · [Code](https://github.com/Yliu1111/UrbanMind)

- **EpiSTLLM** — Multi-regional infectious disease transmission forecasting based on graph-structure-enhanced large language model.<br>
  `Mathematics 2026` · [Paper](https://doi.org/10.3390/math14142642)

- **Vehicle trajectory prediction** — Harnessing and evaluating the intrinsic extrapolation ability of large language models for vehicle trajectory prediction.<br>
  `NAACL 2025` · [Paper](https://aclanthology.org/2025.naacl-long.223/)

- **LEAD** — Accurate network traffic matrix prediction via LEAD: A large language model-enhanced adapter-based conditional diffusion model.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2601.21437)

- **GPT4AP** — Meteorology-driven GPT4AP: A multi-task forecasting LLM for atmospheric air pollution in data-scarce settings.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2603.29974)

#### 🔹 LLM as Decoder

- **ST-LLM+** — Graph Enhanced Spatio-Temporal Large Language Models for Traffic Prediction.<br>
  `IEEE TKDE 2025` · [Paper](https://ieeexplore.ieee.org/document/11005661) · [Code](https://github.com/kethmih/ST-LLM-Plus)

- **STCInterLLM** — Causal intervention is what large language models need for spatio-temporal forecasting.<br>
  `IEEE TCYB 2025` · [Paper](https://ieeexplore.ieee.org/document/11017752) · [Code](https://github.com/lishijie15/STCInterLLM)

- **LLM-UTP** — A scalable and generic framework for city-wide traffic prediction with large language model.<br>
  `Nature Communications 2026` · [Paper](https://www.nature.com/articles/s41467-026-73610-2) · [Code](https://zenodo.org/records/19503648)

- **DVLChat** — DynamicVL: Benchmarking multimodal large language models for dynamic city understanding.<br>
  `NeurIPS 2025 D&B` · [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/2fb80f455dc6056422c8af87dca50489-Abstract-Datasets_and_Benchmarks_Track.html) · [Code](https://github.com/weihao1115/dynamicvl)

- **UrbanGPT** — Spatio-temporal large language models.<br>
  `ACM SIGKDD 2024` · [Paper](https://dl.acm.org/doi/10.1145/3637528.3671578) · [Code](https://github.com/HKUDS/UrbanGPT)

- **STG-LLM** — How can large language models understand spatial-temporal data?<br>
  `arXiv 2024` · [Paper](https://arxiv.org/abs/2401.14192)

- **Sepsis early warning** — Clinically interpretable sepsis early warning via LLM-guided simulation of temporal physiological dynamics.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2604.20924) · `Data Augmentation`

- **NeuroNarrator** — A generalist EEG-to-text foundation model for clinical interpretation via spectro-spatial grounding and temporal state-space reasoning.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2603.16880) · `Data Augmentation` `Dual Branch`

- **Delta-LLaVA** — Decoding the Delta: Unifying remote sensing change detection and understanding with multimodal large language models.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2604.14044)

- **TGTalker** — Are large language models good temporal graph learners?<br>
  `NeurIPS Workshop NPGML 2025` · [Paper](https://arxiv.org/abs/2506.05393) · [Code](https://github.com/shenyangHuang/TGTalker)

#### 🔹 LLM as Data Augmentation

- **CausalMob** — Causal human mobility prediction with LLMs-derived human intentions toward public events.<br>
  `ACM SIGKDD 2025` · [Paper](https://dl.acm.org/doi/10.1145/3690624.3709231) · [Code](https://github.com/YangXiaojie1998/CausalMob)

- **LLM-DP-GRL** — Causality-aware LLM-enhanced graph representation learning for adaptive power system control.<br>
  `IEEE TII 2026` · [Paper](https://doi.org/10.1109/TII.2026.3651250)

### 2. Interleaving

#### 🔹 LLM as Encoder

- **FSCA** — Context-Alignment: Activating and Enhancing LLMs Capabilities in Time Series.<br>
  `ICLR 2025` · [Paper](https://openreview.net/forum?id=syC2764fPc) · [Code](https://github.com/tokaka22/ICLR25-FSCA)

- **TAMMs** — Change understanding and forecasting in satellite image time series with temporal-aware multimodal models.<br>
  `ICLR 2026` · [Paper](https://arxiv.org/abs/2506.18862) · `Decoder`

- **LLXSTG-MST** — Physics-informed LLM-guided dynamic spatio-temporal graph deep network for short-term wind farm power forecasting.<br>
  `Energy Conversion and Management 2026` · [Paper](https://www.sciencedirect.com/science/article/pii/S019689042600943X)

#### 🔹 LLM as Decoder

- **FSTLLM** — Spatio-temporal LLM for few shot time series forecasting.<br>
  `ICML 2025` · [Paper](https://proceedings.mlr.press/v267/jiang25a.html) · [Code](https://github.com/JIANGYUE61610306/FSTLLM) · `Encoder`

- **ST-LINK** — Spatially-aware large language models for spatio-temporal forecasting.<br>
  `CIKM 2025` · [Paper](https://dl.acm.org/doi/10.1145/3746252.3761085) · [Code](https://github.com/HyoTaek98/ST_LINK)

- **NeuroMambaLLM** — Dynamic graph learning of fMRI functional connectivity in autistic brains using Mamba and language model reasoning.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2602.13770)

### 3. Parallel

#### 🔹 LLM as Encoder

- **GLALLM** — Adapting LLMs for spatio-temporal wind speed forecasting via global-local aware modeling.<br>
  `Knowledge-Based Systems 2025` · [Paper](https://www.sciencedirect.com/science/article/pii/S0950705125007853)

- **MobileLLM** — Semantic-enhanced large language model for multimodal cellular traffic prediction in urban networks.<br>
  `IEEE TMC 2026` · [Paper](https://doi.org/10.1109/TMC.2026.3684577) · [Code](https://github.com/Dreamzz5/MobileLLM)

- **LITE** — Modeling environmental ecosystems with multimodal large language models.<br>
  `COLM 2024` · [Paper](https://proceedings.colm.cc/paper_files/paper/2024/hash/f37347375d8b54e3203e5d24aeb6c58c-Abstract-Conference.html) · [Code](https://github.com/hrlics/LITE) · `Dual Branch`

- **TIDES** — Traffic Intelligence With DeepSeek-Enhanced Spatial–Temporal Prediction.<br>
  `IEEE JSAC 2026` · [Paper](https://doi.org/10.1109/JSAC.2025.3643397)

- **TrajCogn** — Leveraging LLMs for cognizing movement patterns and travel purposes from trajectories.<br>
  `IJCAI 2025` · [Paper](https://doi.org/10.24963/ijcai.2025/411)

#### 🔹 LLM as Decoder

- **STD-PLM** — Understanding Both Spatial and Temporal Properties of Spatial-Temporal Data with PLM.<br>
  `AAAI 2025` · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/33286) · [Code](https://github.com/Hyheng/STD-PLM)

- **STELLM** — Spatio-temporal enhanced pre-trained large language model for wind speed forecasting.<br>
  `Applied Energy 2024` · [Paper](https://www.sciencedirect.com/science/article/pii/S030626192401417X)

- **EV-STLLM** — Spatio-temporal data fusion framework based on large language model for enhanced prediction of electric vehicle charging demand in smart grid management.<br>
  `Information Fusion 2026` · [Paper](https://eprints.whiterose.ac.uk/id/eprint/233614/)

- **PV-LLM** — Satellite-text-prompted large language model for photovoltaic power forecasting.<br>
  `AAAI 2026` · [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/41207)

- **FUSAR-GPT** — A spatiotemporal feature-embedded and two-stage decoupled visual language model for SAR imagery.<br>
  `CVPR 2026` · [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_FUSAR-GPT_A_Spatiotemporal_Feature-Embedded_and_Two-Stage_Decoupled_Visual_Language_Model_CVPR_2026_paper.pdf) · [Code](https://github.com/kklvyyhadr/FUSAR-GPT)

- **STLLM-3D / STLLM-Aligner** — Spatio-temporal LLM: Reasoning about environments and actions.<br>
  `ICML 2026` · [Paper](https://proceedings.mlr.press/v306/zheng26s.html) · [Code](https://github.com/zoezheng126/Spatio-Temporal-LLM)

- **LLM4DyG** — Can large language models solve spatial-temporal problems on dynamic graphs?<br>
  `ACM SIGKDD 2024` · [Paper](https://dl.acm.org/doi/10.1145/3637528.3671709) · [Code](https://github.com/wondergo2017/LLM4DyG)

- **CLLMate** — A multimodal benchmark for weather and climate events forecasting.<br>
  `EMNLP 2025` · [Paper](https://aclanthology.org/2025.emnlp-main.886/) · [Code](https://github.com/hobolee/CLLMate) · `Data Augmentation`

- **STS-MambaGPT** — A two-stage spatio-temporal synchronized framework with graph attention and state-space modeling for wind speed and photovoltaic power forecasting.<br>
  `Int. J. Electr. Power Energy Syst. 2026` · [Paper](https://doi.org/10.1016/j.ijepes.2026.112098)

- **STCA-LLM** — Spatial-Temporal Cross-Attention Large Language Model for Wind Speed Forecasting.<br>
  `IEEE IoT-J 2025` · [Paper](https://doi.org/10.1109/JIOT.2025.3599836) · [Code](https://github.com/Justinzzcj/STCA-LLM)

- **TPLLM** — A traffic prediction framework based on pretrained large language models.<br>
  `Applied Soft Computing 2025` · [Paper](https://doi.org/10.1016/j.asoc.2025.113840)

- **ST-LLM** — Spatial-temporal large language model for traffic prediction.<br>
  `IEEE MDM 2024` · [Paper](https://doi.org/10.1109/MDM61037.2024.00025) · [Code](https://github.com/ChenxiLiu-HNU/ST-LLM)

- **M2WLLM** — Multi-modal multi-task ultra-short-term wind power prediction algorithm based on large language model.<br>
  `Information Fusion 2026` · [Paper](https://doi.org/10.1016/j.inffus.2025.103541)

- **ClimateLLM** — Efficient weather forecasting via frequency-aware large language models.<br>
  `arXiv 2025` · [Paper](https://arxiv.org/abs/2502.11059)

- **NOBEL** — One brain, omni modalities: Towards unified non-invasive brain decoding with large language models.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2602.21522)

- **TPGM-LLM** — Emergency events traffic flow forecasting using text-prompt-guided multimodal large language models.<br>
  `IEEE TITS 2026` · [Paper](https://doi.org/10.1109/TITS.2026.3672914) · [Code](https://github.com/luyaxuan/TPGM-LLM) · `Data Augmentation`

- **UPTM-LLM** — Large language models-powered urban pedestrian travel modes recognition for intelligent transportation system.<br>
  `Applied Soft Computing 2026` · [Paper](https://doi.org/10.1016/j.asoc.2025.113999)

- **LLM-Next** — Adapting large language model for spatio-temporal understanding in next point-of-interest prediction.<br>
  `IEEE ICASSP 2025` · [Paper](https://doi.org/10.1109/ICASSP49660.2025.10889866)

- **MSTJLLM** — Multilevel spatial–temporal joint large language model for traffic prediction in Symbiotic IoT.<br>
  `IEEE IoT-J 2025` · [Paper](https://doi.org/10.1109/JIOT.2025.3589247)

- **U-STS-LLM** — A unified spatio-temporal steered large language model for traffic prediction and imputation.<br>
  `arXiv 2026` · [Paper](https://arxiv.org/abs/2605.11735)

- **WindPromptCast** — Prompting large language model for multi-location multi-step zero-shot wind power forecasting.<br>
  `Expert Systems with Applications 2025` · [Paper](https://doi.org/10.1016/j.eswa.2025.127436)

- **RePST** — Language model empowered spatio-temporal forecasting via semantic-oriented reprogramming.<br>
  `IJCAI 2025` · [Paper](https://doi.org/10.24963/ijcai.2025/374) · [Code](https://github.com/usail-hkust/REPST)

#### 🔹 Dual Branch

- **STLIB-Net** — STLIB: An information bottleneck-guided LLM-spatiotemporal framework for traffic forecasting.<br>
  `Knowledge-Based Systems 2026` · [Paper](https://doi.org/10.1016/j.knosys.2026.116345) · `Encoder`

- **OKG-LLM** — Aligning ocean knowledge graph with observation data via LLMs for global sea surface temperature prediction.<br>
  `IEEE TKDE 2026` · [Paper](https://doi.org/10.1109/TKDE.2026.3674110) · [Code](https://github.com/Neoyanghc/OKGLLM) · `Encoder`

- **K-Link** — Knowledge-Link Graph from LLMs for Enhanced Representation Learning in Multivariate Time-Series Data.<br>
  `arXiv 2024` · [Paper](https://arxiv.org/abs/2403.03645)

## Datasets

| Domain | Datasets |
| --- | --- |
| **General** | [ETTh](https://github.com/zhouhaoyi/ETDataset) · [Electricity](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014) · [Weather](https://www.bgc-jena.mpg.de/wetter/) · [ILI](https://gis.cdc.gov/grasp/fluview/fluportaldashboard.html) |
| **Traffic** | [PEMS](https://pems.dot.ca.gov/) · [METR-LA](https://github.com/liyaguang/DCRNN) · [PEMS-BAY](https://github.com/liyaguang/DCRNN) · [NYCTaxi](https://www.nyc.gov/site/tlc/about/data.page) · [NYCBike](https://citibikenyc.com/system-data) |
| **Energy** | [NREL](https://www.nrel.gov/) · [DSWE](https://aml.engr.tamu.edu/book-dswe/dswe-datasets/) · [SDWPF](https://aistudio.baidu.com/competition/detail/152/0/introduction) |
| **Network** | [Abilene](https://www.cs.utexas.edu/~yzhang/research/AbileneTM/) · [Geant](https://dl.acm.org/doi/10.1145/1111322.1111341) · [Shanghai Dataset](https://ieeexplore.ieee.org/document/7762185) · [Nanjing Dataset](https://dl.acm.org/doi/10.1145/3690650) |
| **Environment** | [ERA5](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels) · [NOAA SST (OKG-LLM subset)](https://github.com/Neoyanghc/OKGLLM/blob/main/dataset/sst_noland_5x5_weekly_30.csv) |
| **Healthcare** | [ISRUC-Sleep (ISRUC-S3)](https://sleeptight.isr.uc.pt/) · [UCI-HAR](https://archive.ics.uci.edu/dataset/240/human%2Bactivity%2Brecognition%2Busing%2Bsmartphones) |
| **Remote Sensing** | [fMoW](https://github.com/fMoW/dataset) · [DVL-Suite (DVL-Instruct / DVL-Bench)](https://github.com/weihao1115/dynamicvl#data-setup) |
| **Social Networks** | [Enron](https://www.cs.cmu.edu/~enron/) |
