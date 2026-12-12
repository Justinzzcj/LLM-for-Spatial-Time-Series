# LLM-for-Spatial-Time-Series
A list of Large Language Model (LLM) for Spatial Time Series, including papers, datasets and codes, which aims at summarizing recent studies to improve our corresponding knowledge.
We will continue to update the list of the resources and provide a comprehensive taxonomy in the future.
## Taxonomy

### Serial

#### LLM as Encoder
- [Geolocation representation from large language models are generic enhancers for spatio-temporal learning (LLMGeovec)][[AAAI 2025]](https://ojs.aaai.org/index.php/AAAI/article/view/33879)
- [UrbanMind: Urban dynamics prediction with multifaceted spatial-temporal large language models][[ACM SIGKDD 2025]](https://dl.acm.org/doi/10.1145/3711896.3737177)[[Code]](https://github.com/Yliu1111/UrbanMind)
- [Multi-regional infectious disease transmission forecasting based on graph-structure-enhanced large language model (EpiSTLLM)][[Mathematics 2026]](https://doi.org/10.3390/math14142642)
- [Harnessing and evaluating the intrinsic extrapolation ability of large language models for vehicle trajectory prediction][[NAACL 2025]](https://aclanthology.org/2025.naacl-long.223/)
- [Accurate network traffic matrix prediction via LEAD: A large language model-enhanced adapter-based conditional diffusion model][[arXiv 2026]](https://arxiv.org/abs/2601.21437)
- [Meteorology-driven GPT4AP: A multi-task forecasting LLM for atmospheric air pollution in data-scarce settings][[arXiv 2026]](https://arxiv.org/abs/2603.29974)

#### LLM as Decoder
- [ST-LLM+: Graph Enhanced Spatio-Temporal Large Language Models for Traffic Prediction][[IEEE TKDE 2025]](https://ieeexplore.ieee.org/document/11005661)[[Code]](https://github.com/kethmih/ST-LLM-Plus)
- [Causal intervention is what large language models need for spatio-temporal forecasting (STCInterLLM)][[IEEE TCYB 2025]](https://ieeexplore.ieee.org/document/11017752)[[Code]](https://github.com/lishijie15/STCInterLLM)
- [A scalable and generic framework for city-wide traffic prediction with large language model (LLM-UTP)][[Nature Communications 2026]](https://www.nature.com/articles/s41467-026-73610-2)[[Code]](https://zenodo.org/records/19503648)
- [DynamicVL: Benchmarking multimodal large language models for dynamic city understanding (DVLChat)][[NeurIPS 2025 D&B]](https://proceedings.neurips.cc/paper_files/paper/2025/hash/2fb80f455dc6056422c8af87dca50489-Abstract-Datasets_and_Benchmarks_Track.html)[[Code]](https://github.com/weihao1115/dynamicvl)
- [UrbanGPT: Spatio-temporal large language models][[ACM SIGKDD 2024]](https://dl.acm.org/doi/10.1145/3637528.3671578)[[Code]](https://github.com/HKUDS/UrbanGPT)
- [How can large language models understand spatial-temporal data? (STG-LLM)][[arXiv 2024]](https://arxiv.org/abs/2401.14192)
- [Clinically interpretable sepsis early warning via LLM-guided simulation of temporal physiological dynamics][[arXiv 2026]](https://arxiv.org/abs/2604.20924)
- [NeuroNarrator: A generalist EEG-to-text foundation model for clinical interpretation via spectro-spatial grounding and temporal state-space reasoning][[arXiv 2026]](https://arxiv.org/abs/2603.16880)
- [Decoding the Delta: Unifying remote sensing change detection and understanding with multimodal large language models (Delta-LLaVA)][[arXiv 2026]](https://arxiv.org/abs/2604.14044)
- [Are large language models good temporal graph learners? (TGTalker)][[NeurIPS Workshop NPGML 2025]](https://arxiv.org/abs/2506.05393)[[Code]](https://github.com/shenyangHuang/TGTalker)

#### LLM as Data Augmentation
- [CausalMob: Causal human mobility prediction with LLMs-derived human intentions toward public events][[ACM SIGKDD 2025]](https://dl.acm.org/doi/10.1145/3690624.3709231)[[Code]](https://github.com/YangXiaojie1998/CausalMob)
- [Clinically interpretable sepsis early warning via LLM-guided simulation of temporal physiological dynamics][[arXiv 2026]](https://arxiv.org/abs/2604.20924)
- [NeuroNarrator: A generalist EEG-to-text foundation model for clinical interpretation via spectro-spatial grounding and temporal state-space reasoning][[arXiv 2026]](https://arxiv.org/abs/2603.16880)
- [Causality-aware LLM-enhanced graph representation learning for adaptive power system control (LLM-DP-GRL)][[IEEE TII 2026]](https://doi.org/10.1109/TII.2026.3651250)

#### Dual Branch
- [NeuroNarrator: A generalist EEG-to-text foundation model for clinical interpretation via spectro-spatial grounding and temporal state-space reasoning][[arXiv 2026]](https://arxiv.org/abs/2603.16880)

### Interleaving

#### LLM as Encoder
- [Context-Alignment: Activating and Enhancing LLMs Capabilities in Time Series (FSCA)][[ICLR 2025]](https://openreview.net/forum?id=syC2764fPc)[[Code]](https://github.com/tokaka22/ICLR25-FSCA)
- [TAMMs: Change understanding and forecasting in satellite image time series with temporal-aware multimodal models][[ICLR 2026]](https://arxiv.org/abs/2506.18862)
- [FSTLLM: Spatio-temporal LLM for few shot time series forecasting][[ICML 2025]](https://proceedings.mlr.press/v267/jiang25a.html)[[Code]](https://github.com/JIANGYUE61610306/FSTLLM)
- [Physics-informed LLM-guided dynamic spatio-temporal graph deep network for short-term wind farm power forecasting (LLXSTG-MST)][[Energy Conversion and Management 2026]](https://www.sciencedirect.com/science/article/pii/S019689042600943X)

#### LLM as Decoder
- [TAMMs: Change understanding and forecasting in satellite image time series with temporal-aware multimodal models][[ICLR 2026]](https://arxiv.org/abs/2506.18862)
- [FSTLLM: Spatio-temporal LLM for few shot time series forecasting][[ICML 2025]](https://proceedings.mlr.press/v267/jiang25a.html)[[Code]](https://github.com/JIANGYUE61610306/FSTLLM)
- [ST-LINK: Spatially-aware large language models for spatio-temporal forecasting][[CIKM 2025]](https://dl.acm.org/doi/10.1145/3746252.3761085)[[Code]](https://github.com/HyoTaek98/ST_LINK)
- [NeuroMambaLLM: Dynamic graph learning of fMRI functional connectivity in autistic brains using Mamba and language model reasoning][[arXiv 2026]](https://arxiv.org/abs/2602.13770)

### Parallel

#### LLM as Encoder
- [Geolocation representation from large language models are generic enhancers for spatio-temporal learning (LLMGeovec)][[AAAI 2025]](https://ojs.aaai.org/index.php/AAAI/article/view/33879)
- [GLALLM: Adapting LLMs for spatio-temporal wind speed forecasting via global-local aware modeling][[Knowledge-Based Systems 2025]](https://www.sciencedirect.com/science/article/pii/S0950705125007853)
- [MobileLLM: Semantic-enhanced large language model for multimodal cellular traffic prediction in urban networks][[IEEE TMC 2026]](https://doi.org/10.1109/TMC.2026.3684577)[[Code]](https://github.com/Dreamzz5/MobileLLM)
- [LITE: Modeling environmental ecosystems with multimodal large language models][[COLM 2024]](https://proceedings.colm.cc/paper_files/paper/2024/hash/f37347375d8b54e3203e5d24aeb6c58c-Abstract-Conference.html)[[Code]](https://github.com/hrlics/LITE)
- [TIDES: Traffic Intelligence With DeepSeek-Enhanced Spatial–Temporal Prediction][[IEEE JSAC 2026]](https://doi.org/10.1109/JSAC.2025.3643397)
- [TrajCogn: Leveraging LLMs for cognizing movement patterns and travel purposes from trajectories][[IJCAI 2025]](https://doi.org/10.24963/ijcai.2025/411)
- [STLIB: An information bottleneck-guided LLM-spatiotemporal framework for traffic forecasting (STLIB-Net)][[Knowledge-Based Systems 2026]](https://doi.org/10.1016/j.knosys.2026.116345)
- [OKG-LLM: Aligning ocean knowledge graph with observation data via LLMs for global sea surface temperature prediction][[IEEE TKDE 2026]](https://doi.org/10.1109/TKDE.2026.3674110)[[Code]](https://github.com/Neoyanghc/OKGLLM)

#### LLM as Decoder
- [STD-PLM: Understanding Both Spatial and Temporal Properties of Spatial-Temporal Data with PLM][[AAAI 2025]](https://ojs.aaai.org/index.php/AAAI/article/view/33286)[[Code]](https://github.com/Hyheng/STD-PLM)
- [STELLM: Spatio-temporal enhanced pre-trained large language model for wind speed forecasting][[Applied Energy 2024]](https://www.sciencedirect.com/science/article/pii/S030626192401417X)
- [Spatio-temporal data fusion framework based on large language model for enhanced prediction of electric vehicle charging demand in smart grid management (EV-STLLM)][[Information Fusion 2026]](https://eprints.whiterose.ac.uk/id/eprint/233614/)
- [Satellite-text-prompted large language model for photovoltaic power forecasting (PV-LLM)][[AAAI 2026]](https://ojs.aaai.org/index.php/AAAI/article/view/41207)
- [FUSAR-GPT: A spatiotemporal feature-embedded and two-stage decoupled visual language model for SAR imagery][[CVPR 2026]](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_FUSAR-GPT_A_Spatiotemporal_Feature-Embedded_and_Two-Stage_Decoupled_Visual_Language_Model_CVPR_2026_paper.pdf)[[Code]](https://github.com/kklvyyhadr/FUSAR-GPT)
- [Spatio-temporal LLM: Reasoning about environments and actions (STLLM-3D / STLLM-Aligner)][[ICML 2026]](https://proceedings.mlr.press/v306/zheng26s.html)[[Code]](https://github.com/zoezheng126/Spatio-Temporal-LLM)
- [LLM4DyG: Can large language models solve spatial-temporal problems on dynamic graphs?][[ACM SIGKDD 2024]](https://dl.acm.org/doi/10.1145/3637528.3671709)[[Code]](https://github.com/wondergo2017/LLM4DyG)
- [CLLMate: A multimodal benchmark for weather and climate events forecasting][[EMNLP 2025]](https://aclanthology.org/2025.emnlp-main.886/)[[Code]](https://github.com/hobolee/CLLMate)
- [STS-MambaGPT: A two-stage spatio-temporal synchronized framework with graph attention and state-space modeling for wind speed and photovoltaic power forecasting][[Int. J. Electr. Power Energy Syst. 2026]](https://doi.org/10.1016/j.ijepes.2026.112098)
- [STCA-LLM: Spatial-Temporal Cross-Attention Large Language Model for Wind Speed Forecasting][[IEEE IoT-J 2025]](https://doi.org/10.1109/JIOT.2025.3599836)[[Code]](https://github.com/Justinzzcj/STCA-LLM)
- [TPLLM: A traffic prediction framework based on pretrained large language models][[Applied Soft Computing 2025]](https://doi.org/10.1016/j.asoc.2025.113840)
- [Spatial-temporal large language model for traffic prediction (ST-LLM)][[IEEE MDM 2024]](https://doi.org/10.1109/MDM61037.2024.00025)[[Code]](https://github.com/ChenxiLiu-HNU/ST-LLM)
- [M2WLLM: Multi-modal multi-task ultra-short-term wind power prediction algorithm based on large language model][[Information Fusion 2026]](https://doi.org/10.1016/j.inffus.2025.103541)
- [ClimateLLM: Efficient weather forecasting via frequency-aware large language models][[arXiv 2025]](https://arxiv.org/abs/2502.11059)
- [One brain, omni modalities: Towards unified non-invasive brain decoding with large language models (NOBEL)][[arXiv 2026]](https://arxiv.org/abs/2602.21522)
- [Emergency events traffic flow forecasting using text-prompt-guided multimodal large language models (TPGM-LLM)][[IEEE TITS 2026]](https://doi.org/10.1109/TITS.2026.3672914)[[Code]](https://github.com/luyaxuan/TPGM-LLM)
- [UPTM-LLM: Large language models-powered urban pedestrian travel modes recognition for intelligent transportation system][[Applied Soft Computing 2026]](https://doi.org/10.1016/j.asoc.2025.113999)
- [Adapting large language model for spatio-temporal understanding in next point-of-interest prediction (LLM-Next)][[IEEE ICASSP 2025]](https://doi.org/10.1109/ICASSP49660.2025.10889866)
- [Multilevel spatial–temporal joint large language model for traffic prediction in Symbiotic IoT (MSTJLLM)][[IEEE IoT-J 2025]](https://doi.org/10.1109/JIOT.2025.3589247)
- [U-STS-LLM: A unified spatio-temporal steered large language model for traffic prediction and imputation][[arXiv 2026]](https://arxiv.org/abs/2605.11735)
- [Prompting large language model for multi-location multi-step zero-shot wind power forecasting (WindPromptCast)][[Expert Systems with Applications 2025]](https://doi.org/10.1016/j.eswa.2025.127436)
- [RePST: Language model empowered spatio-temporal forecasting via semantic-oriented reprogramming][[IJCAI 2025]](https://doi.org/10.24963/ijcai.2025/374)[[Code]](https://github.com/usail-hkust/REPST)

#### LLM as Data Augmentation
- [CLLMate: A multimodal benchmark for weather and climate events forecasting][[EMNLP 2025]](https://aclanthology.org/2025.emnlp-main.886/)[[Code]](https://github.com/hobolee/CLLMate)
- [Emergency events traffic flow forecasting using text-prompt-guided multimodal large language models (TPGM-LLM)][[IEEE TITS 2026]](https://doi.org/10.1109/TITS.2026.3672914)[[Code]](https://github.com/luyaxuan/TPGM-LLM)

#### Dual Branch
- [STLIB: An information bottleneck-guided LLM-spatiotemporal framework for traffic forecasting (STLIB-Net)][[Knowledge-Based Systems 2026]](https://doi.org/10.1016/j.knosys.2026.116345)
- [OKG-LLM: Aligning ocean knowledge graph with observation data via LLMs for global sea surface temperature prediction][[IEEE TKDE 2026]](https://doi.org/10.1109/TKDE.2026.3674110)[[Code]](https://github.com/Neoyanghc/OKGLLM)
- [K-Link: Knowledge-Link Graph from LLMs for Enhanced Representation Learning in Multivariate Time-Series Data][[arXiv 2024]](https://arxiv.org/abs/2403.03645)
- [LITE: Modeling environmental ecosystems with multimodal large language models][[COLM 2024]](https://proceedings.colm.cc/paper_files/paper/2024/hash/f37347375d8b54e3203e5d24aeb6c58c-Abstract-Conference.html)[[Code]](https://github.com/hrlics/LITE)

## Dataset
### General
- [[ETTh]](https://github.com/zhouhaoyi/ETDataset)
- [[Electricity]](https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014)
- [[Weather]](https://www.bgc-jena.mpg.de/wetter/)
- [[ILI]](https://gis.cdc.gov/grasp/fluview/fluportaldashboard.html)
### Traffic
- [[PEMS]](https://pems.dot.ca.gov/)
- [[METR-LA]](https://github.com/liyaguang/DCRNN)
- [[PEMS-BAY]](https://github.com/liyaguang/DCRNN)
- [[NYCTaxi]](https://www.nyc.gov/site/tlc/about/data.page)
- [[NYCBike]](https://citibikenyc.com/system-data)
### Energy
- [[NREL]](https://www.nrel.gov/)
- [[DSWE]](https://aml.engr.tamu.edu/book-dswe/dswe-datasets/)
- [[SDWPF]](https://aistudio.baidu.com/competition/detail/152/0/introduction)
### Network
- [[Abilene]](https://www.cs.utexas.edu/~yzhang/research/AbileneTM/)
- [[Geant]](https://dl.acm.org/doi/10.1145/1111322.1111341)
- [[Shanghai Dataset]](https://ieeexplore.ieee.org/document/7762185)
- [[Nanjing Dataset]](https://dl.acm.org/doi/10.1145/3690650)

### Environment
- [[ERA5]](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels)
- [[NOAA SST (OKG-LLM subset)]](https://github.com/Neoyanghc/OKGLLM/blob/main/dataset/sst_noland_5x5_weekly_30.csv)

### Healthcare
- [[ISRUC-Sleep (ISRUC-S3)]](https://sleeptight.isr.uc.pt/)
- [[UCI-HAR]](https://archive.ics.uci.edu/dataset/240/human%2Bactivity%2Brecognition%2Busing%2Bsmartphones)

### Remote Sensing
- [[fMoW]](https://github.com/fMoW/dataset)
- [[DVL-Suite (DVL-Instruct / DVL-Bench)]](https://github.com/weihao1115/dynamicvl#data-setup)

### Social Networks
- [[Enron]](https://www.cs.cmu.edu/~enron/)

