<div align="center">
  <p>
    <a href="https://www.satellite-image-deep-learning.com/">
        <img src="images/logo.png" width="700">
    </a>
</p>

# 👉 [satellite-image-deep-learning.com](https://www.satellite-image-deep-learning.com/) 👈

</div>

## Introduction

Deep learning has revolutionized the analysis and interpretation of satellite and aerial imagery, addressing unique challenges such as vast image sizes and a wide array of object classes. This repository provides an exhaustive overview of deep learning techniques specifically tailored for satellite and aerial image processing. It covers a range of architectures, models, and algorithms suited for key tasks like classification, segmentation, and object detection.

**How to use this repository:** use `Command + F` (Mac) or `CTRL + F` (Windows) to search this page for e.g. 'SAM'

**[Reproducibility](REPRODUCIBILITY.md)** · 🟢 Complete instructions and open inputs · 🟡 Gaps or external scoring · 🔴 Essential code missing or data restricted

We use an LLM to assess whether the available code, data and instructions are enough to reproduce individual results. We haven’t rerun the experiments. [View assessments](REPRODUCIBILITY.csv).

Adding a link? [Run the contributor LLM assessment](CONTRIBUTING.md) before requesting PR review.

## Techniques

- [Classification](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#classification)
- [Segmentation](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#segmentation)
- [Object detection](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#object-detection)
- [Regression](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#regression)
- [Cloud detection & removal](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#cloud-detection--removal)
- [Change detection](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#change-detection)
- [Time series](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#time-series)
- [Crop classification](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#crop-classification)
- [Crop yield & vegetation forecasting](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#crop-yield--vegetation-forecasting)
- [Generative networks](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#generative-networks)
- [Autoencoders, dimensionality reduction, image embeddings & similarity search](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#autoencoders-dimensionality-reduction-image-embeddings--similarity-search)
- [Few & zero shot learning](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#few--zero-shot-learning)
- [Self-supervised, unsupervised & contrastive learning](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#self-supervised-unsupervised--contrastive-learning)
- [SAR](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#sar)
- [Explainable Ai (XAI)](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#explainable-ai-xai)
- [Large vision & language models (LLMs & LVMs)](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#large-vision--language-models-llms--lvms)
- [AI agents](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#ai-agents)
- [Foundational models](https://github.com/satellite-image-deep-learning/techniques?tab=readme-ov-file#foundational-models)

#
## Classification

<p align="center">
  <img src="images/merced.png" width="600">
  <br>
  <b>The UC merced dataset is a well known classification dataset.</b>
</p>

Classification is a fundamental task in remote sensing data analysis, where the goal is to assign a semantic label to each image, such as 'urban', 'forest', 'agricultural land', etc. The process of assigning labels to an image is known as image-level classification. However, in some cases, a single image might contain multiple different land cover types, such as a forest with a river running through it, or a city with both residential and commercial areas. In these cases, image-level classification becomes more complex and involves assigning multiple labels to a single image. This can be accomplished using a combination of feature extraction and machine learning algorithms to accurately identify the different land cover types. It is important to note that image-level classification should not be confused with pixel-level classification, also known as semantic segmentation. While image-level classification assigns a single label to an entire image, semantic segmentation assigns a label to each individual pixel in an image, resulting in a highly detailed and accurate representation of the land cover types in an image. Read [A brief introduction to satellite image classification with neural networks](https://medium.com/@robmarkcole/a-brief-introduction-to-satellite-image-classification-with-neural-networks-3ce28be15683)

- 🟢 [SSTN](https://github.com/zilongzhong/SSTN) -> Spectral-Spatial Transformer Network for Hyperspectral Image Classification: A FAS Framework

- 🟢 [Remote Sensing Image Classification via Improved Cross-Entropy Loss and Transfer Learning Strategy Based on Deep Convolutional Neural Networks](https://github.com/AliBahri94/Remote-Sensing-Image-Classification-via-Improved-Cross-Entropy-Loss-and-Transfer-Learning-Strategy)

- 🟢 [RSMamba](https://github.com/KyanChen/RSMamba) -> Remote Sensing Image Classification with State Space Model

- 🟢 [Hyperspectral-Image-Models](https://github.com/Tanishq251/Hyperspectral-Image-Models) -> code for paper: A PyTorch Library for Hyperspectral Image Models: Technical Report

- 🟡 [EuroSat-Satellite-CNN-and-ResNet](https://github.com/Rumeysakeskin/EuroSat-Satellite-CNN-and-ResNet) -> Classifying custom image datasets by creating Convolutional Neural Networks and Residual Networks from scratch with PyTorch · *Training dependencies not specified.*

- 🟡 [Land-Cover-Classification-using-Sentinel-2-Dataset](https://github.com/raoofnaushad/Land-Cover-Classification-using-Sentinel-2-Dataset) -> [well written Medium article](https://raoofnaushad7.medium.com/applying-deep-learning-on-satellite-imagery-classification-5f2588b932c1) accompanying this repo but using the EuroSAT dataset · *Dependency versions not specified.*

- 🟡 [Slums mapping from pretrained CNN network](https://github.com/deepankverma/slums_detection) on VHR (Pleiades: 0.5m) and MR (Sentinel: 10m) imagery · *Training dependencies not specified.*

- 🟡 [Comparing urban environments using satellite imagery and convolutional neural networks](https://github.com/adrianalbert/urban-environments) -> includes interesting study of the image embedding features extracted for each image on the Urban Atlas dataset · *DeepSat pretraining run and city splits unclear.*

- [RSI-CB](https://github.com/lehaifeng/RSI-CB) -> A Large Scale Remote Sensing Image Classification Benchmark via Crowdsource Data. See also 🟡 [Remote-sensing-image-classification](https://github.com/aashishrai3799/Remote-sensing-image-classification) *(RSI-CB data split unclear)*

- 🟡 [WaterNet](https://github.com/treigerm/WaterNet) -> a CNN that identifies water in satellite images · *USGS scenes and labelled evaluation samples unclear.*

- 🟡 [Road-Network-Classification](https://github.com/ualsg/Road-Network-Classification) -> Road network classification model using ResNet-34, road classes organic, gridiron, radial and no pattern · *Validation sampling and road class assignments unclear.*

- 🟡 [SatellitePollutionCNN](https://github.com/arnavbansal1/SatellitePollutionCNN) -> A novel algorithm to predict air pollution levels with state-of-the-art accuracy using deep learning and GoogleMaps satellite images · *Held-out pollution stations and dates unclear.*

- 🟡 [PropertyClassification](https://github.com/Sardhendu/PropertyClassification) -> Classifying the type of property given Real Estate, satellite and Street view Images · *Training dependencies not specified.*

- 🟡 [remote-sense-quickstart](https://github.com/CarryHJR/remote-sense-quickstart) -> classification on a number of datasets, including with attention visualization · *PyTorch version not specified.*

- 🟡 [image.classification.on.EuroSAT](https://github.com/canturan10/image.classification.on.EuroSAT) -> solution in pure pytorch · *Data split and saved model unclear.*

- 🟡 [ensemble_LCLU](https://github.com/burakekim/ensemble_LCLU) -> Deep neural network ensembles for remote sensing land cover and land use classification · *TensorFlow version for snapshot ensemble unclear.*

- 🟡 [Urban-Analysis-Using-Satellite-Imagery](https://github.com/mominali12/Urban-Analysis-Using-Satellite-Imagery) -> classify urban area as planned or unplanned using a combination of segmentation and classification · *Neighbourhood test images and scoring per checkpoint unclear.*

- 🟡 [mining-discovery-with-deep-learning](https://github.com/remis/mining-discovery-with-deep-learning) -> Mining and Tailings Dam Detection in Satellite Imagery Using Deep Learning · *Sentinel scenes and dam locations per fold unclear.*

- 🟡 [Pay-More-Attention](https://github.com/williamzhao95/Pay-More-Attention) -> Remote Sensing Image Scene Classification Based on an Enhanced Attention Module · *Training settings and evaluation split unclear.*

- 🟡 [SKAL](https://github.com/hw2hwei/SKAL) -> Looking Closer at the Scene: Multiscale Representation Learning for Remote Sensing Image Scene Classification · *Labelled sample and test scene IDs unclear.*

- 🟡 [SAFF](https://github.com/zh-hike/SAFF) -> Self-Attention-Based Deep Feature Fusion for Remote Sensing Scene Classification · *UC split unspecified. No fixed random seed.*

- 🟡 [GLNET](https://github.com/wuchangsheng951/GLNET) -> Convolutional Neural Networks Based Remote Sensing Scene Classification under Clear and Cloudy Environments · *Training and test pixel sampling unclear.*

- 🟡 [Remote-sensing-image-classification](https://github.com/hiteshK03/Remote-sensing-image-classification) -> transfer learning using pytorch to classify remote sensing data into three classes: aircrafts, ships, none · *Test scene list unclear.*

- 🟡 [remote_sensing_pretrained_models](https://github.com/lsh1994/remote_sensing_pretrained_models) -> as an alternative to fine tuning on models pretrained on ImageNet, here some CNN are pretrained on the RSD46-WHU & AID datasets · *Training fraction, pretrained version and test split unclear.*

- 🟡 [OBIC-GCN](https://github.com/CVEO/OBIC-GCN) -> Object-based Classification Framework of Remote Sensing Images with Graph Convolutional Networks · *Training object split unclear.*

- 🟡 [aitlas-arena](https://github.com/biasvariancelabs/aitlas-arena) -> An open-source benchmark framework for evaluating state-of-the-art deep learning approaches for image classification in Earth Observation (EO) · *Compatible AiTLAS version and trained checkpoint unclear.*

- 🟡 [droughtwatch](https://github.com/wandb/droughtwatch) -> Satellite-based Prediction of Forage Conditions for Livestock in Northern Kenya · *Training duration and evaluation sample unclear.*

- 🟡 [JSTARS_2020_DPN-HRA](https://github.com/B-Xi/JSTARS_2020_DPN-HRA) -> Deep Prototypical Networks With Hybrid Residual Attention for Hyperspectral Image Classification · *Training dependencies not specified.*

- 🟡 [SIGNA](https://github.com/kyle-one/SIGNA) -> Semantic Interleaving Global Channel Attention for Multilabel Remote Sensing Image Classification · *Class annotations and image split unclear.*

- 🟡 [PBDL](https://github.com/Usman1021/PBDL) -> Patch-Based Discriminative Learning for Remote Sensing Scene Classification · *Labelled sample and test scene IDs unclear.*

- 🟡 [EmergencyNet](https://github.com/ckyrkou/EmergencyNet) -> identify fire and other emergencies from a drone · *Released TensorFlow version differs from paper.*

- 🟡 [satellite-deforestation](https://github.com/drewhibbard/satellite-deforestation) -> Using Satellite Imagery to Identify the Leading Indicators of Deforestation, applied to the Kaggle Challenge Understanding the Amazon from Space · *Random development split cannot establish official competition score.*

- 🟡 [RSMLC](https://github.com/marjanstoimchev/RSMLC) -> Deep Network Architectures as Feature Extractors for Multi-Label Classification of Remote Sensing Images · *AID multilabel split and thresholds unclear.*

- 🟡 [FireRisk](https://github.com/CharmonyShen/FireRisk) -> A Remote Sensing Dataset for Fire Risk Assessment with Benchmarks Using Supervised and Self-supervised Learning · *FireRisk fine-tuning settings unclear.*

- 🟡 [flood_susceptibility_mapping](https://github.com/omarseleem92/flood_susceptibility_mapping) -> Towards urban flood susceptibility mapping using data-driven models in Berlin, Germany · *Keras version for image model unclear.*

- 🟡 [SNN4Space](https://github.com/AndrzejKucik/SNN4Space) -> project which investigates the feasibility of deploying spiking neural networks (SNN) in land cover and land use classification tasks · *Run selection unclear after reported convergence failures.*

- 🟡 [vessel-classification](https://github.com/GlobalFishingWatch/vessel-classification) -> classify vessels and identify fishing behavior based on AIS data · *Vessel data version and class mapping unclear.*

- 🟡 [BirdSAT](https://github.com/mvrl/BirdSAT) -> Cross-View Contrastive Masked Autoencoders for Bird Species Classification and Mapping · *Pretraining checkpoint, evaluation sample and scoring protocol unclear.*

- 🟡 [EGNNA_WND](https://github.com/stevinc/EGNNA_WND) -> Estimating the presence of the West Nile Disease employing Graph Neural network · *Labelled sample and similarity settings unclear.*

- 🟡 [cyfi](https://github.com/drivendataorg/cyfi) -> Estimate cyanobacteria density based on Sentinel-2 satellite imagery · *Reference observations per satellite acquisition unclear.*

- 🟡 [3DGAN-ViT](https://github.com/aj1365/3DGAN-ViT) -> A deep learning framework based on generative adversarial networks and vision transformer for complex wetland classification · *Dependency versions not specified.*

- 🟡 [automatic_solar_pv_detection](https://github.com/KennSmithDS/automatic_solar_pv_detection) -> Automatic Solar PV Panel Image Classification with Deep Neural Network Transfer Learning · *Image selection and class balance unclear.*

- 🟡 [U-netR](https://github.com/JonathanVSV/U-netR) -> Land Use Land Cover Classification with U-Net: Advantages of Combining Sentinel-1 and Sentinel-2 Imagery [paper](https://doi.org/10.3390/rs13183600) · *Checkpoint and reference annotations unclear.*

- 🟡 [nshaud/DeepNetsForEO](https://github.com/nshaud/DeepNetsForEO) -> Deep networks for Earth Observation with PyTorch implementations of state-of-the-art architectures for remote sensing image classification · *Potsdam elevation tiles and test masks unclear.*

- 🟡 [sentinel-landslide-cls](https://github.com/IoannisNasios/sentinel-landslide-cls) -> Classification for Landslide Detection, using Sentinel-1 and Sentinel-2 data. · *Held-out landslide events unclear.*

- 🟡 [Infra-Bench CLS](https://github.com/justing0909/infra-bench-cls) -> code for paper: Infra-Bench CLS: A Global, Open-Source Benchmark for Critical Infrastructure Classification with Earth Observation Foundation Models · *Discarded weights require retraining for each condition.*

- 🟡 [Detecting old-growth forests](https://github.com/ratsakatika/detecting-old-growth-forests) -> code for paper: Geospatial embeddings detect old-growth forests but buffered spatial validation narrows their advantage over Sentinel features · *Management plan coverage and label sampling regions unclear.*

- 🟡 [AIS–Sentinel-2 Vessel Type Classification](https://github.com/ahmetcagriustun/ais-sentinel2-shiptype-classification) -> end-to-end pipeline for matching AIS records to cloud-free four-band Sentinel-2 patches and training ResNet vessel-type classifiers · *Query results and split membership unclear.*

- 🟡 [Aquaculture Pond Detection under Temporal Domain Shift](https://github.com/jpsicilia/geoai-aquaculture-pond-detection) -> reproducible FAO/ITU challenge solution using domain-invariant temporal satellite features to classify 10 m aquaculture ponds · *Aquaculture reference sites and temporal holdout unclear.*

- 🔴 [IGARSS2020_BWMS](https://github.com/jiankang1991/IGARSS2020_BWMS) -> Band-Wise Multi-Scale CNN Architecture for Remote Sensing Image Scene Classification with a novel CNN architecture for the feature embedding of high-dimensional RS images · *Training and evaluation code missing.*

- 🔴 [sentinel2-deep-learning](https://github.com/d-smit/sentinel2-deep-learning) -> Novel Training Methodologies for Land Classification of Sentinel-2 Imagery · *Access to partner libraries restricted.*

#
## Segmentation

<p align="center">
  <img src="images/segmentation.png" width="500">
  <br>
  <b>(left) a satellite image and (right) the semantic classes in the image.</b>
</p>

Image segmentation is a crucial step in image analysis and computer vision, with the goal of dividing an image into semantically meaningful segments or regions. The process of image segmentation assigns a class label to each pixel in an image, effectively transforming an image from a 2D grid of pixels into a 2D grid of pixels with assigned class labels. One common application of image segmentation is road or building segmentation, where the goal is to identify and separate roads and buildings from other features within an image. To accomplish this task, single class models are often trained to differentiate between roads and background, or buildings and background. These models are designed to recognize specific features, such as color, texture, and shape, that are characteristic of roads or buildings, and use this information to assign class labels to the pixels in an image. Another common application of image segmentation is land use or crop type classification, where the goal is to identify and map different land cover types within an image. In this case, multi-class models are typically used to recognize and differentiate between multiple classes within an image, such as forests, urban areas, and agricultural land. These models are capable of recognizing complex relationships between different land cover types, allowing for a more comprehensive understanding of the image content. Read [A brief introduction to satellite image segmentation with neural networks](https://medium.com/@robmarkcole/a-brief-introduction-to-satellite-image-segmentation-with-neural-networks-33ea732d5bce). **Note** that many articles which refer to 'hyperspectral land classification' are often actually describing semantic segmentation.

### Segmentation - Land use & land cover

- 🟢 [CHeGCN-CNN_enhanced_Heterogeneous_Graph](https://github.com/Liuzhizhiooo/CHeGCN-CNN_enhanced_Heterogeneous_Graph) -> CNN-Enhanced Heterogeneous Graph Convolutional Network: Inferring Land Use from Land Cover with a Case Study of Park Segmentation

- 🟢 [SPADA](https://github.com/links-ads/spada) -> Dataset and code for the paper Land Cover Segmentation with Sparse Annotations from Sentinel-2 Imagery [IGARSS 2023](https://arxiv.org/abs/2306.16252)

- 🟢 [MOSS](https://github.com/gatienc/MOSS) -> Predicts finer-resolution semantic labels directly from Sentinel-2 time series, without first super-resolving the imagery. Paper: MOSS: Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series

- 🟡 [LoveDA](https://github.com/Junjue-Wang/LoveDA) -> A Remote Sensing Land-Cover Dataset for Domain Adaptive Semantic Segmentation · *HRNet requires external challenge scoring.*

- 🟡 [DeepGlobe Land Cover Classification Challenge solution](https://github.com/GeneralLi95/deepglobe_land_cover_classification_with_deeplabv3plus) · *Training dependencies not specified.*

- 🟡 [CNN_Enhanced_GCN](https://github.com/qichaoliu/CNN_Enhanced_GCN) -> CNN-Enhanced Graph Convolutional Network With Pixel- and Superpixel-Level Feature Fusion for Hyperspectral Image Classification · *Labelled pixel sample and graph construction settings unclear.*

- Land Use and Land Cover Mapping Using Deep Learning Based Segmentation Approaches and VHR Worldview-3 Images. 🟡 [esertel/LULCMapping-WV3images-CORINE-DLMethods](https://github.com/esertel/LULCMapping-WV3images-CORINE-DLMethods) *(Dataset link is a placeholder. PyTorch version unclear.)* and 🟡 [burakekim/LULCMapping-WV3images-CORINE-DLMethods](https://github.com/burakekim/LULCMapping-WV3images-CORINE-DLMethods) *(Actual PyTorch version for Aksu F1 unclear.)*

- 🟡 [land-cover](https://github.com/lucashu1/land-cover) -> Model Generalization in Deep Learning Applications for Land Cover Mapping · *Regional holdout for land-cover testing unclear.*

- 🟡 [generalizablersc](https://github.com/dgominski/generalizablersc) -> Cross-dataset Learning for Generalizable Land Use Scene Classification · *Source and target dataset splits unclear.*

- 🟡 [TCSVT_2022_DGSSC](https://github.com/B-Xi/TCSVT_2022_DGSSC) -> DGSSC: A Deep Generative Spectral-Spatial Classifier for Imbalanced Hyperspectral Imagery · *Labelled hyperspectral pixel indices unclear.*

- 🟡 [DeepForest-Wetland-Paper](https://github.com/aj1365/DeepForest-Wetland-Paper) -> Deep Forest classifier for wetland mapping using the combination of Sentinel-1 and Sentinel-2 data, GIScience & Remote Sensing · *Wetland test samples and class distribution unclear.*

- 🟡 [Wetland_UNet](https://github.com/conservation-innovation-center/Wetland_UNet) -> UNet models that can delineate wetlands using remote sensing data input including bands from Sentinel-2 LiDAR and geomorphons. By the Conservation Innovation Center of Chesapeake Conservancy and Defenders of Wildlife · *Record conversion for 21/4/1 grouping unclear.*

- 🟡 [DPA](https://github.com/x-ytong/DPA) -> DPA is an unsupervised domain adaptation (UDA) method applied to different satellite images for large-scale land cover mapping. · *Adaptation settings and model selection per target unclear.*

- [dynamicworld](https://github.com/google/dynamicworld) -> Dynamic World, global 10 m land use land cover mapping from Google. 🟡 [dynamic_world_pytorch](https://github.com/calebrob6/dynamic_world_pytorch) *(Three regional Earth Engine exports need reconstruction)* is a pytorch implementation.

- 🟡 [M3SPADA](https://github.com/ecapliez/M3SPADA) ->  Multi-Sensor Temporal Unsupervised Domain Adaptation for Land Cover Mapping with spatial pseudo labelling and adversarial learning · *Source and target time series unclear.*

- 🟡 [GLNet](https://github.com/VITA-Group/GLNet) -> Collaborative Global-Local Networks for Memory-Efﬁcient Segmentation of Ultra-High Resolution Images · *Pinned PyTorch and torchvision versions conflict.*

- 🟡 [LoveNAS](https://github.com/Junjue-Wang/LoveNAS) -> LoveNAS: Towards Multi-Scene Land-Cover Mapping via Hierarchical Searching Adaptive Network · *LoveDA requires external challenge scoring.*

- 🟡 [FLAIR-2 challenge](https://github.com/IGNF/FLAIR-2) -> Semantic segmentation and domain adaptation challenge proposed by the French National Institute of Geographical and Forest Information (IGN) · *Ranking requires challenge platform.*

- 🟡 [flair-2 8th place solution](https://github.com/association-rosia/flair-2) · *FLAIR-2 requires external scoring.*

- 🟡 [cnn-land-cover-eco](https://github.com/DGalexander/cnn-land-cover-eco) -> Multi-stage semantic segmentation of land cover in the Peak District using high-resolution RGB aerial imagery · *Evaluation regions for the 5,025 patches unclear.*

- 🟡 [LALE](https://github.com/caglarmert/LALE) -> a lightweight hybrid ConvMixer-transformer architecture for efficient land-cover segmentation in remote sensing imagery · *LALE-S2 architecture settings and training seed unclear.*

- 🔴 [Automatic Detection of Landfill Using Deep Learning](https://github.com/AnupamaRajkumar/LandfillDetection_SemanticSegmentation) · *Dropbox link requires an email request.*

- 🔴 [CDL-Segmentation](https://github.com/asimniazi63/CDL-Segmentation) -> Deep Learning Based Land Cover and Crop Type Classification: A Comparative Study. Compares UNet, SegNet & DeepLabv3+ · *Training code not yet released.*

- 🔴 [DCSA-Net](https://github.com/Julia90/DCSA-Net) -> Dynamic Convolution Self-Attention Network for Land-Cover Classification in VHR Remote-Sensing Images · *Training and evaluation code missing.*

### Segmentation - Vegetation, deforestation, crops & field boundaries

Note that deforestation detection may be treated as a segmentation task or a change detection task

- 🟢 [DSD_paper_2020](https://github.com/JacobJeppesen/DSD_paper_2020) -> Crop Type Classification based on Machine Learning with Multitemporal Sentinel-1 Data

- 🟢 [canopy](https://github.com/jonathanventura/canopy) -> A Convolutional Neural Network Classifier Identifies Tree Species in Mixed-Conifer Forest from Hyperspectral Imagery

- 🟢 [S4A-Models](https://github.com/Orion-AI-Lab/S4A-Models) -> Various experiments on the Sen4AgriNet dataset

- 🟢 [TOFMapper](https://github.com/Moerizzy/TOFMapper) -> a semantic segmentation tool for mapping and classifying Trees outside Forest in high resolution aerial images

- 🟢 [Fields of the Planet](https://github.com/taylor-geospatial/fields-of-the-planet) -> code and dataset for paper: Fields of the Planet: Field Boundary Mapping Beyond 10m

- 🟢 [1mCHM forest conservation](https://github.com/mldv/1mCHM-forest-conservation) -> U-Net workflow for predicting pixel-level boreal-forest conservation value from metre-resolution canopy-height models. Paper: Meter-resolution canopy height data alone can be used for predicting the conservation value of Boreal forests

- 🟡 [Auditing GeoFM Evaluation](https://github.com/thesantoshpant/auditing-geofm-evaluation) -> reproducible audit of label proxies, supervised baselines, and frozen versus fine-tuned Prithvi and TerraMind decoders for single-date Sentinel-2 field-extent segmentation across six countries. Paper: Auditing GeoFM Evaluation for Field-Extent Segmentation: Label Proxies, Baselines, and When Frozen Features Match Fine-tuning · *Omitted chip rasters and features need reconstruction.*

- 🟡 [field-boundary-zero-shot](https://github.com/PratyushTripathy/field-boundary-zero-shot) -> zero-shot Segment Anything inference, post-processing, and evaluation for delineating sub-0.1 ha smallholder fields from 0.8 m pansharpened SkySat imagery in Bihar. Paper: Zero-shot inference strategies for smallholder (<0.1 ha) agriculture field delineation with the Segment Anything foundation model · *Tile merging and reference field boundaries unclear.*

- 🟡 [DetecTree](https://github.com/martibosch/detectree) -> Tree detection from aerial imagery in Python, a LightGBM classifier of tree/non-tree pixels from aerial imagery · *Lausanne training split and evaluation tile randomized.*

- 🟡 [Find sports fields using Mask R-CNN and overlay on open-street-map](https://github.com/jremillard/images-to-osm) · *Held-out sports field polygons unclear.*

- 🟡 [An LSTM to generate a crop mask for Togo](https://github.com/nasaharvest/togo-crop-mask) · *Label versions and regional holdout unclear.*

- 🟡 [DeepTreeAttention](https://github.com/weecology/DeepTreeAttention) -> Implementation of Hang et al. 2020 "Hyperspectral Image Classification with Attention Aided CNNs" for tree species prediction · *Original plot and tree assignments unclear.*

- 🟡 [crop-mask](https://github.com/nasaharvest/crop-mask) -> End-to-end workflow for generating high resolution cropland maps, uses GEE & LSTM model · *Dataset version for loader workaround unclear.*

- ResUNet-a: a deep learning framework for semantic segmentation of remotely sensed data. 🟡 [Akhilesh64/ResUnet-a](https://github.com/Akhilesh64/ResUnet-a) *(ResUNet-a data source and evaluation tiles unclear.)* and 🟡 [feevos/resuneta](https://github.com/feevos/resuneta) *(ISPRS training settings and checkpoint unclear.)*

- 🟡 [MR-DNN](https://github.com/yasir2afaq/Multi-resolution-deep-neural-network) -> extract rice field from Landsat 8 satellite imagery · *Grid search and prediction settings for held-out fields unclear.*

- 🟡 [deep_learning_forest_monitoring](https://github.com/waldeland/deep_learning_forest_monitoring) -> Forest mapping and monitoring of the African continent using Sentinel-2 data and deep learning · *Prediction scenes, weights and forest reference data unclear.*

- 🟡 [global-cropland-mapping](https://github.com/Charly-tian/global-cropland-mapping) -> global multi-temporal cropland mapping · *Earth Engine export dates and crop test labels unclear.*

- 🟡 [sentinel-tree-cover](https://github.com/wri/sentinel-tree-cover) -> A global method to identify trees outside of closed-canopy forests with medium-resolution satellite imagery · *Held-out plots and scoring run for global estimate unclear.*

- 🟡 [crop-type-detection-ICLR-2020](https://github.com/RadiantMLHub/crop-type-detection-ICLR-2020) -> Winning Solutions from Crop Type Detection Competition at CV4A workshop, ICLR 2020 · *Scoring requires held-out challenge labels.*

- 🟡 [attention-mechanism-unet](https://github.com/davej23/attention-mechanism-unet) -> An attention-based U-Net for detecting deforestation within satellite sensor imagery · *Checkpoint and reference annotations unclear.*

- 🟡 [SummerCrop_Deeplearning](https://github.com/AgriRS/SummerCrop_Deeplearning) -> A Transferable Learning Classification Model and Carbon Sequestration Estimation of Crops in Farmland Ecosystem · *Held-out fields and crop seasons unclear.*

- 🟡 [Official repository for the "Identifying trees on satellite images" challenge from Omdena](https://github.com/cienciaydatos/ai-challenge-trees) · *Challenge sample and matching submission unclear.*

- 🟡 [PTDM](https://github.com/hr8yhtzb/PTDM) -> Pomelo Tree Detection Method Based on Attention Mechanism and Cross-Layer Feature Fusion · *VOC image list and matching test annotations unclear.*

- 🟡 [urban-tree-detection](https://github.com/jonathanventura/urban-tree-detection) -> Individual Tree Detection in Large-Scale Urban Environments using High-Resolution Multispectral Imagery. With 🟡 [dataset](https://github.com/jonathanventura/urban-tree-detection-data) *(All-region versus Southern California split unclear.)* · *Tree annotations and hyperparameters for held-out area unclear.*

- 🟡 [BioMassters_baseline](https://github.com/fnands/BioMassters_baseline) -> a basic pytorch lightning baseline using a UNet for getting started with the [BioMassters challenge](https://www.drivendata.org/competitions/99/biomass-estimation/) (biomass estimation) · *Competition requires external labels or scoring.*

- 🟡 [Biomassters winners](https://github.com/drivendataorg/the-biomassters) -> top 3 solutions · *External competition scoring required.*

- 🟡 [kbrodt biomassters solution](https://github.com/kbrodt/biomassters) -> 1st place solution · *Leaderboard requires external scoring.*

- 🟡 [biomass-estimation](https://github.com/azavea/biomass-estimation) -> from Azavea, applied to Sentinel 1 & 2 · *Biomass reference plots and regional holdout unclear.*

- 🟡 [3DUNetGSFormer](https://github.com/aj1365/3DUNetGSFormer) -> A deep learning pipeline for complex wetland mapping using generative adversarial networks and Swin transformer · *Training dependencies not specified.*

- 🟡 [SEANet_torch](https://github.com/long123524/SEANet_torch) -> Using a semantic edge-aware multi-task neural network to delineate agricultural parcels from remote sensing images · *SEANet split unconfirmed for HBGNet release.*

- 🟡 [arborizer](https://github.com/RaffiBienz/arborizer) -> Tree crowns segmentation and classification · *Model parameters, crown polygons and validation sites unclear.*

- 🟡 [ReUse](https://github.com/priamus-lab/ReUse) -> REgressive Unet for Carbon Storage and Above-Ground Biomass Estimation · *Source observations for regression holdout unclear.*

- 🟡 [unet-sentinel](https://github.com/eliasqueirogavieira/unet-sentinel) -> UNet to handle Sentinel-1 SAR images to identify deforestation · *Public source for ministry imagery not specified.*

- 🟡 [MaskedSST](https://github.com/HSG-AIML/MaskedSST) -> Masked Vision Transformers for Hyperspectral Image Classification · *Houston fine-tuning sample and checkpoint unclear.*

- 🟡 [UNet-defmapping](https://github.com/bragagnololu/UNet-defmapping) -> master's thesis using UNet to map deforestation using Sentinel-2 Level 2A images, applied to Amazon and Atlantic Rainforest dataset · *Checkpoint and reference annotations unclear.*

- 🟡 [cvpr-multiearth-deforestation-segmentation](https://github.com/h2oai/cvpr-multiearth-deforestation-segmentation) -> multimodal Unet entry to the CVPR Multiearth 2023 deforestation challenge · *Official score requires external challenge evaluation.*

- 🟡 [A high-resolution canopy height model of the Earth](https://github.com/langnico/global-canopy-height-model#a-high-resolution-canopy-height-model-of-the-earth) -> A high-resolution canopy height model of the Earth · *Validation requires matching airborne reference rasters.*

- 🟡 [Radiant Earth Spot the Crop Challenge](https://github.com/radiantearth/spot-the-crop-challenge) -> Winning models from the Radiant Earth Spot the Crop Challenge, uses a time-series of Sentinel-2 multispectral data to classify crops in the Western Cape of South Africa. 🟡 [Another solution](https://github.com/DariusTheGeek/Radiant-Earth-Spot-the-Crop-XL-Challenge) *(Multimodal ensemble requires external challenge scoring.)* · *Ranking requires ensemble submission and external scoring.*

- 🟡 [transfer-field-delineation](https://github.com/kerner-lab/transfer-field-delineation) -> Multi-Region Transfer Learning for Segmentation of Crop Field Boundaries in Satellite Images with Limited Labels · *Label-only regions require dated Earth Engine imagery.*

- 🟡 [crop-field-segmentation-ukan](https://github.com/DarthReca/crop-field-segmentation-ukan) -> KANs and Sentinel for Effective and Explainable Crop Field Segmentation · *Field split and cloud scenario unclear.*

- 🟡 [mowing-detection](https://github.com/lucas-batier/mowing-detection) -> Automatic detection of mowing and grazing from Sentinel images · *Training dependencies not specified.*

- 🟡 [PTAViT3D and PTAViT3DCA](https://github.com/feevos/tfcl) -> Tackling fluffy clouds: field boundaries detection using time series of S2 and/or S1 imagery · *Time samples, field split and saved model unclear.*

- 🟡 [Nasa_harvest_field_boundary_competition](https://github.com/radiantearth/Nasa_harvest_field_boundary_competition) -> Nasa Harvest Rwanda Field Boundary Detection Challenge Tutorial · *Official score requires competition labels or platform.*

- 🟡 [UTB_codes](https://github.com/zhu-xlab/UTB_codes) -> The Urban Tree Canopy Cover in Brazil [article](https://nkszjx.github.io/projects/UTB.html) · *Labelled canopy subset and discriminator checkpoint unclear.*

- 🟡 [nasa_harvest_boundary_detection_challenge](https://github.com/geoaigroup/nasa_harvest_boundary_detection_challenge) -> the 4th place solution for NASA Harvest Field Boundary Detection Challenge on Zindi. · *Fourth place requires challenge scoring and original environment.*

- 🟡 [rainforest-segmentation](https://github.com/jcblsn/rainforest-segmentation) -> Identifying and tracking deforestation in the Amazon Rainforest using state-of-the-art deep learning models and multispectral satellite imagery. · *Training dependencies not specified.*

- 🟡 [Delineate Anything: Resolution-Agnostic Field Boundary Delineation on Satellite Imagery](https://github.com/Lavreniuk/Delineate-Anything) · *Deployed model, input resolution and test fields unclear.*

- 🟡 [Semantic_segmentation_for_LCLUC](https://github.com/waterdmd/Semantic_segmentation_for_LCLUC) -> Semantic Segmentation for Simultaneous Crop and Land Cover Land Use Classification Using Multi-Temporal Landsat Imagery · *Land-cover scene split for F1 unclear.*

- 🟡 [boundary-sam](https://github.com/awadbahaa/boundary-sam) -> parcel boundary delineation using SAM, image embeddings and detail enhancement filters · *Parcel references and IoU prompting procedure unclear.*

- 🟡 [paddy_identification](https://github.com/kayathri4/paddy_identification) -> Paddy Field Instance Segmentation using Multi-Temporal SAR Time Series · *Test regions and scoring procedure unclear.*

- 🟡 [CropSight](https://github.com/rssiuiuc/CropSight) -> towards a large-scale operational framework for object-based crop type ground truth retrieval using street view and PlanetScope satellite imagery · *National release pending. Original panorama selection unclear.*

- 🟡 [ftw-prue](https://github.com/fieldsoftheworld/ftw-prue) -> PRUE: A Practical Recipe for Field Boundary Segmentation at Scale. · *Country splits and cross-country aggregation unclear.*

- 🟡 [Pseudo-fields](https://github.com/philipperufin/pseudo-fields/) -> Generating pseudo labels for satellite-based crop field delineatio. · *Pseudo-label sampling and DECODE model variant unclear.*

- 🟡 [NAIP Farmland ResSAM](https://github.com/MohammadrezaNarimaniUCDavis/NAIP_Farmland_ResSAM) -> code for paper: Farmland Extent and Visible Boundary Mapping from 1 m NAIP Imagery Using Residual U-Net and Text-Prompted SAM 3 Refinement · *Tile-level Dice calculation unclear.*

- 🟡 [Cropland PAtteRNS](https://github.com/JoeMetc/CroplandPAtteRNS) -> code for paper: Cropland PAtteRNS: Parallel Dimensional Attention Networks and Attention to Dataset Disparity for Crop Segmentation in Satellite Imagery Time Series Data · *Required fold files unclear.*

- 🟡 [PGMpk-dl](https://github.com/friendszc/Plastic-Greenhouse-Mapping-Coupling-Prior-Knowledge-and-Deep-Learning-PGMpkdl) -> prior-knowledge pseudo-labelling and deep-learning pipeline for large-scale plastic-greenhouse extraction from Sentinel-1/2 imagery. Paper: A novel approach: Coupling prior knowledge and deep learning methods for large-scale plastic greenhouse extraction using Sentinel-1/2 data · *Exclusion of reference greenhouses from pseudo-labelling unconfirmed.*

- 🟡 [CSA Field Boundary Segmentation](https://github.com/thuanhavan/CSA_Field_Boundary_Segmentation) -> scalable field-boundary extraction workflow combining seasonal Sentinel-2 imagery, Segment Anything, GIS post-processing and accuracy assessment across the Canadian Prairies · *Reference annotations and evaluation split unclear.*

- 🟡 [desert-boundary](https://github.com/FaranIdo/desert-boundary) -> extracts desert-vegetation boundaries by projecting AlphaEarth embeddings onto an NDVI-supervised vegetation axis. Code for paper: Desert-Vegetation Boundary Detection via Projection of Self-Supervised Satellite Embeddings · *Geographic reference line and sampling dates unclear.*

- 🟡 [RFLUC-aef](https://github.com/TmtStss/rfluc-aef) -> country-level forest land-use mapping with Random Forest models, AlphaEarth embeddings and expert reference annotations. Code for paper: Leveraging satellite embeddings and national expert annotations for country-level forest land use mapping · *AlphaEarth feature dates and validation labels unclear.*

- 🟡 [zero-shot-parcel-seg](https://github.com/joaocalist0/zero-shot-parcel-seg) -> combines vegetation enhancement and Segment Anything for zero-shot agricultural parcel instance delineation across Sentinel-2, PlanetScope and super-resolved imagery. Code for paper: Zero-Shot Parcel Instance Delineation in Fragmented Agricultural Landscapes: Cross-Source Evaluation and Structure-Aware Validation · *Zero-shot parcel subset and backbone unclear.*

- 🔴 [kenya-crop-mask](https://github.com/nasaharvest/kenya-crop-mask) -> Annual and in-season crop mapping in Kenya - LSTM classifier to classify pixels as containing crop or not, and a multi-spectral forecaster that provides a 12 month time series given a partial input. Dataset downloaded from GEE and pytorch lightning used for training · *Partner data requires an access request.*

- 🔴 [Tree species classification from from airborne LiDAR and hyperspectral data using 3D convolutional neural networks](https://github.com/jaeeolma/tree-detection-evo) · *Study data not publicly available.*

- 🔴 [agribound](https://github.com/montimaj/agribound) -> An AI-powered field boundary delineation toolkit combining satellite foundation models, embeddings, and global training data for accurate agricultural parcel/field boundary mapping. · *Airbus SPOT imagery restricted to approved accounts.*

- 🔴 [s2-forest-browning-monitoring](https://github.com/SamanthaBiegel/s2-forest-browning-monitoring) -> Monitoring forest browning using Sentinel-2 imagery. · *Swiss tree species raster requires an access request.*

- 🔴 [JEDI](https://github.com/Kishor-Bhaumik/JEDI) -> code for paper: JEDI: JEPA-to-Edge Distillation for Efficient Cropland Segmentation from Satellite Imagery · *Checkpoint inference and benchmarking tools omitted.*

- [Landuse_DL](https://github.com/yghlc/Landuse_DL) -> delineate landforms due to the thawing of ice-rich permafrost

- [cultionet](https://github.com/jgrss/cultionet) -> segmentation of cultivated land, built on PyTorch Geometric and PyTorch Lightning

- [DeepForest](https://deepforest.readthedocs.io/en/latest/index.html) is a python package for training and predicting individual tree crowns from airborne RGB imagery

- [UT Austin GIScience Colloquium](https://github.com/isaaccorley/ut-austin-giscience-2026) -> Isaac Corley's October 2026 research talk on Fields of the World, global field-boundary mapping, spatial generalization and MIND, with slides and live demos.

### Segmentation - Water, coastlines, rivers & floods

- 🟢 [CoastSat](https://github.com/kvos/CoastSat) -> tool for mapping coastlines which has an extension [CoastSeg](https://github.com/dbuscombe-usgs/CoastSeg) using segmentation models

- 🟢 [mmflood](https://github.com/edornd/mmflood) -> MMFlood: A Multimodal Dataset for Flood Delineation From Satellite Imagery (Sentinel 1 SAR)

- 🟢 [Prithvi-CAFE](https://github.com/Sk-2103/Prithvi-CAFE) -> Transformer-based global reasoning (Prithvi-EO-2.0) with CNN-based local spatial sensitivity, enabling high-resolution, reliable flood inundation mapping across multi-channel/sensor inputs, applied to Sen1Flood11

- 🟢 [Flood-Mapping](https://github.com/taylor-millin-reade/Flood-Mapping) -> self-contained Sentinel-1, Sentinel-2, and dual-encoder fusion pipelines for training and comparing flood-segmentation models on STURM-Fusion-24.

- 🟡 [sat-water](https://github.com/busayojee/sat-water) -> Semantic segmentation of water bodies in satellite imagery, producing pixel-wise water masks from remote sensing images using a U-Net–style deep learning pipeline (data preparation, training, inference, and evaluation). · *Test water masks and prediction threshold unclear.*

- 🟡 [Houston_flooding](https://github.com/Lichtphyz/Houston_flooding) -> labeling each pixel as either flooded or not using data from Hurricane Harvey. Dataset consisted of pre and post flood images, and a ground truth floodwater mask was created using unsupervised clustering (with DBScan) of image pixels with human cluster verification/adjustment · *Training run for local U-Net checkpoint unclear.*

- 🟡 [ml4floods](https://github.com/spaceml-org/ml4floods) -> An ecosystem of data, models and code pipelines to tackle flooding with ML · *WorldFloods release and evaluation masks unclear.*

- 🟡 [floodmaps](https://github.com/davdma/floodmaps) -> an end-to-end pipeline and segmentation models for flood-water detection using Sentinel-1 SAR and Sentinel-2 multispectral imagery · *Flood events for threshold selection and testing unclear.*

- 🟡 [1st place solution for STAC Overflow: Map Floodwater from Radar Imagery hosted by Microsoft AI for Earth](https://github.com/sweetlhare/STAC-Overflow) -> combines Unet with Catboostclassifier, taking their maxima, not the average · *Winning submission and survey weights unclear.*

- 🟡 [deepwatermap](https://github.com/isikdogan/deepwatermap) -> a deep model that segments water on multispectral images · *Reference labels and evaluation sample unclear.*

- 🟡 [deep-water](https://github.com/maxbeber/deep-water) -> track changes in water level · *Selection of 182 Sentinel-2 test images unclear.*

- 🟡 [WatNet](https://github.com/xinluo2018/WatNet) -> A deep ConvNet for surface water mapping based on Sentinel-2 image, uses the [Earth Surface Water Dataset](https://zenodo.org/record/5205674#.YoMjyZPMK3I) · *Water masks and scoring after inference unclear.*

- 🟡 [A-U-Net-for-Flood-Extent-Mapping](https://github.com/jorgemspereira/A-U-Net-for-Flood-Extent-Mapping) · *U-Net test images and mask threshold unclear.*

- 🟡 [floatingobjects](https://github.com/ESA-PhiLab/floatingobjects) -> TOWARDS DETECTING FLOATING OBJECTS ON A GLOBAL SCALE WITHLEARNED SPATIAL FEATURES USING SENTINEL 2. Uses U-Net & pytorch · *Floating-object image release unclear.*

- 🟡 [SpaceNet8](https://github.com/SpaceNetChallenge/SpaceNet8) -> baseline Unet solution to detect flooded roads and buildings · *External competition scoring required.*

- 🟡 [dlsim](https://github.com/nyokoya/dlsim) -> Breaking the Limits of Remote Sensing by Simulation and Deep Learning for Flood and Debris Flow Mapping · *NK2017 evaluation subset and aggregation unclear.*

- 🟡 [Water-HRNet](https://github.com/faye0078/Water-Extraction) -> HRNet trained on Sentinel 2 · *Dependency versions not specified.*

- 🟡 [semantic segmentation model to identify newly developed or flooded land](https://github.com/Azure/pixel_level_land_classification) using NAIP imagery provided by the Chesapeake Conservancy, training on MS Azure · *Training script versions and evaluation tiles unclear.*

- 🟡 [BandNet](https://github.com/IamShubhamGupto/BandNet) -> Analysis and application of multispectral data for water segmentation using machine learning. Uses Sentinel-2 data · *Pretrained model, bands and test water labels unclear.*

- 🟡 [Urban_flooding](https://github.com/omarseleem92/Urban_flooding) -> Towards transferable data-driven models to predict urban pluvial flood water depth in Berlin, Germany · *Training dependencies not specified.*

- 🟡 [MECNet](https://github.com/zhilyzhang/MECNet) -> Rich CNN features for water-body segmentation from very high resolution aerial and satellite imagery · *Held-out labels and metric calculation unclear.*

- 🟡 [SWRNET](https://github.com/trongan93/swrnet) -> A Deep Learning Approach for Small Surface Water Area Recognition Onboard Satellite · *Evaluation split and reference labels for selected weights unclear.*

- 🟡 [elwha-segmentation](https://github.com/StefanTodoran/elwha-segmentation) -> fine-tuning Meta's Segment Anything (SAM) for bird's eye view river pixel segmentation · *SAM test images and mask scoring unclear.*

- 🟡 [RiverSnap](https://github.com/ArminMoghimi/RiverSnap) -> code for paper: A Comparative Performance Analysis of Popular Deep Learning Models and Segment Anything Model (SAM) for River Water Segmentation in Close-Range Remote Sensing Imagery · *Citizen science images and evaluation labels unclear.*

- 🟡 [SAR-water-segmentation](https://github.com/myeungun/SAR-water-segmentation) -> Deep Learning based Water Segmentation Using KOMPSAT-5 SAR Images · *Water reference masks and test scenes unclear.*

- 🟡 [TerraMind-Flood](https://github.com/R1-AK/terramind-flood) -> DEM-Enhanced Flood Detection with Physics-Aware Learning, applied to Sen1Flood11 · *Flood evaluation countries and checkpoint unclear.*

- 🟡 [SMAGNet](https://github.com/ASUcicilab/SMAGNet) -> A Spatially Masked Adaptive Gated Network for Multimodal Post-Flood Water Extent Mapping using SAR and Incomplete Multispectral Data. Uses c2smsfloods dataset · *Checkpoint and reference annotations unclear.*

- 🟡 [IBM BlueSky Challenge - ZeroFlood](https://github.com/oroikono/IBM-BlueSky-Challenge-ZeroFlood) · *Flood scoring and challenge split unclear.*

- 🟡 [OmniWaterMask-training](https://github.com/DPIRD-DMA/OmniWaterMask-training) -> Training code for the water detector in 🟡 [OmniWaterMask](https://github.com/DPIRD-DMA/OmniWaterMask) *(Version 1 requires legacy dependencies. Evaluation mosaics unclear.)* · *FLAIR mosaic split and matching reference masks unclear.*

- 🟡 [utae-water-segmentation](https://github.com/khlaifiabilel/utae-water-segmentation) -> UTAE-PAPS model for water/land segmentation using Sentinel-1 and Sentinel-2 data with IBM Granite flood detection dataset · *Dataset check omits segmentation scoring.*

- 🟡 [Prithvi Coastal Habitat Mapping](https://github.com/ClarkCGA/prithvi-coastal-habitat-mapping) -> Prithvi fine-tuning and evaluation under limited-data and domain-shift scenarios for coastal-habitat segmentation. Paper: Assessing the Robustness of Prithvi Geospatial Foundation Model for Coastal Habitat Mapping under Data Availability and Domain Shift Scenarios · *Test sites and checkpoint selection per scenario unclear.*

- 🟡 [SAMWater](https://github.com/zkang-CN/SAMWater) -> surface-water mapping using SAM3 text prompts, prompt-based boundary refinement and Water-IoU LoRA adaptation without ground-truth masks. Code for paper: SAMWater: a prompt-guided multimodal framework for transferable water mapping with the segment anything model · *Water reference masks and test scenes unclear.*

- 🔴 [MSSFNet](https://github.com/Harsh-M1/MSSFNet) -> spatial-spectral and multiscale-attention network with the CHN-YE7-FRA dataset for extracting offshore floating-raft aquaculture from Sentinel-2 imagery · *Training and scoring scripts missing.*

- [hydra-floods](https://github.com/Servir-Mekong/hydra-floods) -> an open source Python application for downloading, processing, and delivering surface water maps derived from remote sensing data

- [rivamap](https://github.com/isikdogan/rivamap) -> an automated river analysis and mapping engine

- [Prairies Wetland Prediction](https://github.com/thuanhavan/Prairies-Wetland-Prediction) -> workflow for predicting wetland soils across Canadian Prairie croplands from Ducks Unlimited survey labels and Sentinel-1/2, terrain, soil and climate predictors

### Segmentation - Fire, smoke & burn areas

- 🟢 [TMB-S3](https://github.com/links-ads/tmb-s3) -> code for paper: Temporal Modelling for Burn Scars on Sentinel-3

- 🟡 [Iberian burned-area mapping benchmark](https://github.com/hzsrbi/iberian-burned-area-mapping-benchmark) -> Compares Sentinel-1/2 inputs and Random Forest, U-Net, Siamese and Prithvi methods on held-out fire events in Spain and Portugal. · *Source fire polygons require separate preparation.*

- 🟡 [SatelliteVu-AWS-Disaster-Response-Hackathon](https://github.com/SatelliteVu/SatelliteVu-AWS-Disaster-Response-Hackathon) -> fire spread prediction using classical ML & deep learning · *Baseline fire labels and patch sampling unclear.*

- 🟡 [A Practical Method for High-Resolution Burned Area Monitoring Using Sentinel-2 and VIIRS](https://github.com/mnpinto/FireHR) · *Authenticated imagery export and fire regions need reconstruction.*

- 🟡 [IndustrialSmokePlumeDetection](https://github.com/HSG-AIML/IndustrialSmokePlumeDetection) -> using Sentinel-2 & a modified ResNet-50 · *Locations per fold not specified.*

- 🟡 [burned-area-detection](https://github.com/dymaxionlabs/burned-area-detection) -> uses Sentinel-2 · *Scene order and patch assignments unclear.*

- 🟡 [smoke_segmentation](https://github.com/jeffwen/smoke_segmentation) -> Segmenting smoke plumes and predicting density from GOES imagery · *Training dependencies not specified.*

- 🟡 [wildfire-detection](https://github.com/amanbasu/wildfire-detection) -> Using Vision Transformers for enhanced wildfire detection in satellite images · *Checkpoint and test image list unclear.*

- 🟡 [Burned_Area_Detection](https://github.com/prhuppertz/Burned_Area_Detection) -> Detecting Burned Areas with Sentinel-2 data · *Original split file and imagery release unclear.*

- 🟡 [burned-area-baseline](https://github.com/lccol/burned-area-baseline) -> baseline unet model accompanying the Satellite Burned Area Dataset (Sentinel 1 & 2) · *Burned-area threshold and reference masks unclear.*

- 🟡 [burned-area-seg](https://github.com/links-ads/burned-area-seg) -> Burned area segmentation from Sentinel-2 using multi-task learning · *Burned-area configuration and reference masks unclear.*

- 🟡 [chabud2023](https://github.com/developmentseed/chabud2023) -> Change detection for Burned area Delineation (ChaBuD) ECML/PKDD 2023 challenge · *Official challenge scoring required.*

- 🟡 [Post Wildfire Burnt-up Detection using Siamese-UNet](https://github.com/kavyagupta/chabud) -> on Chadbud dataset · *Held-out fire events and dates unclear.*

- 🟡 [vit-burned-detection](https://github.com/DarthReca/vit-burned-detection) -> Vision transformers in burned area delineation · *Training code completeness unclear.*

- 🟡 [ai4good25-wildfire](https://github.com/VSainteuf/ai4good25-wildfire) -> AI4GOOD Class Fall 2025 : Wildfire spread prediction project · *Baseline training settings and fire split unclear.*

- 🟡 [wildfire-lora-gfm](https://github.com/alishibli97/wildfire-lora-gfm) -> code for paper: Low-Rank Adaptation of Geospatial Foundation Models for Wildfire Mapping Using Sentinel-2 Data. Adapts Prithvi-v2, TerraMind and DINOv3 to map burned areas from pre-fire and post-fire Sentinel-2 imagery. · *Fire imagery and labels for split 1 unclear.*

- 🟡 [FireScope](https://github.com/insait-institute/FireScope) -> wildfire-risk raster prediction using a chain-of-thought oracle, with training, evaluation, and ablation code. Paper: FireScope: Wildfire Risk Raster Prediction with a Chain-of-Thought Oracle · *Fire event split and model selection unclear.*

- 🟡 [Hybrid fire segmentation](https://github.com/Minoro/hybrid-fire-segmentation) -> Combines learned spectral thresholds and deep features for active fire segmentation in Landsat 8 and Sentinel-2. Paper: Exploring Contextual and Interpretable Spectral Learning for Active Fire Segmentation Using Multisensor Landsat-8 and Sentinel-2 Data · *Published checkpoint scoring procedure unclear.*

### Segmentation - Landslides

- 🟡 [landslide-sar-unet](https://github.com/iprapas/landslide-sar-unet) -> Deep Learning for Rapid Landslide Detection using Synthetic Aperture Radar (SAR) Datacubes · *Held-out landslide events unclear.*

- 🟡 [landslide-mapping-with-cnn](https://github.com/nprksh/landslide-mapping-with-cnn) -> A new strategy to map landslides with a generalized convolutional neural network · *Held-out events and mask scoring unclear.*

- 🟡 [Landslide-mapping-on-SAR-data-by-Attention-U-Net](https://github.com/lorenzonava96/Landslide-mapping-on-SAR-data-by-Attention-U-Net) -> Rapid Mapping of landslide on SAR data by Attention U-net · *Training dependencies not specified.*

- 🟡 [SAR-landslide-detection-pretraining](https://github.com/VMBoehm/SAR-landslide-detection-pretraining) -> SAR-based landslide classification pretraining leads to better segmentation · *Landslide preprocessing and held-out events unclear.*

- 🟡 [Landslide mapping from Sentinel-2 imagery through change detection](https://github.com/links-ads/igarss-landslide-delineation) · *Acquisition dates and landslide split unclear.*

- 🟡 [landslide4sense-solution](https://github.com/iamtekson/landslide4sense-solution) -> solution of Tek Kshetri · *Challenge test label access and scoring unclear.*

- 🟡 [DiGATe-UNet-LandSlide-Segmentation](https://github.com/mishaown/DiGATe-UNet-LandSlide-Segmentation) -> Lightweight Dual-Stream Framework for Landslide Segmentation · *Landslide image pairs and test split unclear.*

- 🟡 [Erosion-detection](https://github.com/Andrii-Radyhin/Erosion-detection) -> using Sentinel-2 to detect erosion · *Quantitative scoring after prediction unclear.*

### Segmentation - Glaciers

- 🟢 [GlacierCastAI](https://github.com/Arun-K-Ram/GlacierCastAI) -> forecasts glacier boundary retreat from Landsat time series, ERA5 climate data and Copernicus DEM terrain features using a multimodal ConvLSTM model

- 🟡 [HED-UNet](https://github.com/khdlr/HED-UNet) -> a model for simultaneous semantic segmentation and edge detection, examples provided are glacier fronts and building footprints using the Inria Aerial Image Labeling dataset · *Held-out tiles and boundary masks unclear.*

- 🟡 [glacier_mapping](https://github.com/krisrs1128/glacier_mapping) -> Mapping glaciers in the Hindu Kush Himalaya, Landsat 7 images, Shapefile labels of the glaciers, Unet with dropout · *Glacier masks and test regions unclear.*

- 🟡 [GlacierSemanticSegmentation](https://github.com/n9Mtq4/GlacierSemanticSegmentation) · *Glacier scenes per split unclear.*

- 🟡 [Antarctic-fracture-detection](https://github.com/chingyaolai/Antarctic-fracture-detection) -> uses UNet with the MODIS Mosaic of Antarctica to detect surface fractures · *Chip boundaries and validation assignments unclear.*

- 🟡 [sentinel_lakeice](https://github.com/prs-eth/sentinel_lakeice) -> Lake Ice Detection from Sentinel-1 SAR with Deep Learning · *Earth Engine lake scenes need reconstruction.*

- 🟡 [MCD-Net](https://github.com/Lyra-alpha/MCD-Net) -> a lightweight deep learning framework for optical-only moraine segmentation · *VOC image lists and precision averaging unclear.*

- 🟡 [landslides_segmentation](https://github.com/Eb3ls/landslides_segmentation) -> super-resolution and segmentation of multispectral Sentinel-2 satellite imagery, applied to landslide monitoring in Italian municipalities. · *Original configurations and checkpoints unavailable.*

### Segmentation - methane

- 🟢 [STARCOP: Semantic Segmentation of Methane Plumes with Hyperspectral Machine Learning models](https://github.com/spaceml-org/STARCOP)

- 🟡 [Methane-detection-from-hyperspectral-imagery](https://github.com/satish1901/Methane-detection-from-hyperspectral-imagery) -> Deep Remote Sensing Methods for Methane Detection in Overhead Hyperspectral Imagery · *Plume test masks and acquisition dates unclear.*

- 🟡 [methane-emission-project](https://github.com/stlbnmaria/methane-emission-project) -> Classification CNNs was combined in an ensemble approach with traditional methods on tabular data · *External competition scoring required.*

- 🟡 [CH4Net](https://github.com/annavaughan/CH4Net) -> A fast, simple model for detection of methane plumes using sentinel-2 · *Training dependencies not specified.*

- 🟡 [Project-Eucalyptus](https://github.com/Orbio-Earth/Project-Eucalyptus) -> pipelines for satellite-based methane detection. Includes trained segmentation models, a synthetic plume generator, and benchmarking tools for Sentinel-2, Landsat 8/9, and EMIT. · *Simulated plume sampling, class balance and test scenes unclear.*

- 🟡 [plume-hunter: Towards Methane Detection On Board Satellites ](https://github.com/spaceml-org/plume-hunter) · *Orthorectification, normalization and held-out plume masks unclear.*

- 🟡 [SB-SHOT](https://github.com/ayushprd/gfm-methane-domain-shift) -> spatially aware test-time adaptation for geographic domain shift in satellite methane-plume segmentation, with seven comparison methods. · *L2A temporal split requires separate instructions.*

### Segmentation - Other environmental

- 🟡 [Detection of Open Landfills](https://github.com/dymaxionlabs/basurales) -> uses Sentinel-2 to detect large changes in the Normalized Burn Ratio (NBR) · *Validation samples for model selection unclear.*

- 🟡 [sea_ice_remote_sensing](https://github.com/sum1lim/sea_ice_remote_sensing) -> Sea Ice Concentration classification · *Held-out ice observations and dates unclear.*

- 🟡 [EddyNet](https://github.com/redouanelg/EddyNet) -> A Deep Neural Network For Pixel-Wise Classification of Oceanic Eddies · *Training dependencies not specified.*

- 🟡 [schisto-vegetation](https://github.com/deleo-lab/schisto-vegetation) -> Deep Learning Segmentation of Satellite Imagery Identifies Aquatic Vegetation Associated with Snail Intermediate Hosts of Schistosomiasis in Senegal, Africa · *Vegetation layers and sampling period by site unclear.*

- 🟡 [Earthformer](https://github.com/amazon-science/earth-forecasting-transformer) -> Exploring space-time transformers for earth system forecasting · *Validation split and checkpoint by forecast horizon unclear.*

- 🟡 [weather4cast-2022](https://github.com/iarai/weather4cast-2022) -> Unet-3D baseline model for Weather4cast Rain Movie Prediction competition · *Official F1 requires competition access and external scoring.*

- 🟡 [WeatherFusionNet](https://github.com/Datalab-FIT-CTU/weather4cast-2022) -> Predicting Precipitation from Satellite Data. weather4cast-2022 1st place solution · *External competition scoring required.*

- 🟡 [kaggle-identify-contrails-4th](https://github.com/selimsef/kaggle-identify-contrails-4th) -> 4th place Solution, Google Research - Identify Contrails to Reduce Global Warming · *Competition uses a private test set.*

- 🟡 [MineSegSAT](https://github.com/macdonaldezra/MineSegSAT) -> An automated system to evaluate mining disturbed area extents from Sentinel-2 imagery · *Mine site holdout and scoring unclear.*

- 🟡 [asos](https://gitlab.jsc.fz-juelich.de/kiste/asos) -> Recognizing protected and anthropogenic patterns in landscapes using interpretable machine learning and satellite imagery · *Data split and evaluation metric unclear.*

- 🟡 [SinkSAM](https://github.com/osherr1996/SinkSAM) -> Knowledge-Driven Self-Supervised Sinkhole Segmentation Using Topographic Priors and Segment Anything Model · *Local annotation files and IoU prompts unclear.*

- 🟡 [SENSE](https://github.com/kailaisun/GenAI4Urban-Energy/) -> Satellite-based ENergy Synthesis for Sustainable Environment · *Segmentation Models PyTorch version not specified.*

- 🟡 [Automatic Mine Segmentation](https://github.com/SimonJasansky/mine-segmentation) -> compares visual foundation models including Clay and SAMGeo with custom-trained models for semantic segmentation of mining areas in Sentinel-2 imagery · *Mine labels and geographic split unclear.*

- 🔴 [marinedebrisdetector](https://github.com/MarcCoru/marinedebrisdetector) -> Large-scale Detection of Marine Debris in Coastal Areas with Sentinel-2 · *Training data requires an email request.*

### Segmentation - Roads & sidewalks
Extracting roads is challenging due to the occlusions caused by other objects and the complex traffic environment

- 🟢 [ChesapeakeRSC](https://github.com/isaaccorley/ChesapeakeRSC) -> segmentation to extract roads from the background but are additionally evaluated by how they perform on the "Tree Canopy Over Road" class

- 🟢 [CoANet](https://github.com/mj129/CoANet) -> Connectivity Attention Network for Road Extraction From Satellite Imagery. The CoA module incorporates graphical information to ensure the connectivity of roads are better preserved

- 🟢 [sam_road](https://github.com/htcr/sam_road) -> Segment Anything Model (SAM) for large-scale, vectorized road network extraction from aerial imagery.

- 🟢 [Satellite-Image-Road-Segmentation](https://github.com/aavek/Satellite-Image-Road-Segmentation) -> Graph Reasoned Multi-Scale Road Segmentation in Remote Sensing Imagery

- 🟡 [ML_EPFL_Project_2](https://github.com/LucasBrazCappelo/ML_EPFL_Project_2) -> U-Net in Pytorch to perform semantic segmentation of roads on satellite images · *Scoring procedure for 50 road images unclear.*

- 🟡 [Winning Solutions from SpaceNet Road Detection and Routing Challenge](https://github.com/SpaceNetChallenge/RoadDetector) · *Competition submission and scoring unclear.*


- 🟡 [RoadTracer: Automatic Extraction of Road Networks from Aerial Images](https://github.com/mitroadmaps/roadtracer) -> uses an iterative search process guided by a CNN-based decision function to derive the road network graph directly from the output of the CNN · *Chicago checkpoint and graph extraction settings unclear.*

- 🟡 [road_detection_mtl](https://github.com/ntelo007/road_detection_mtl) -> Road Detection using a multi-task Learning technique to improve the performance of the road detection task by incorporating prior knowledge constraints, uses the SpaceNet Roads Dataset · *Road and auxiliary labels per split unclear.*

- 🟡 [road_connectivity](https://github.com/anilbatra2185/road_connectivity) -> Improved Road Connectivity by Joint Learning of Orientation and Segmentation (CVPR2019) · *Compatible software versions for graph scoring unclear.*

- 🟡 [SPIN_RoadMapper](https://github.com/wgcban/SPIN_RoadMapper) -> Extracting Roads from Aerial Images via Spatial and Interaction Space Graph Reasoning for Autonomous Driving · *Road mask comparison with reference network unclear.*

- 🟡 [road_extraction_remote_sensing](https://github.com/jiankang1991/road_extraction_remote_sensing) *(Training dependencies not specified)* -> pytorch implementation, CVPR2018 DeepGlobe Road Extraction Challenge submission. See also 🟡 [DeepGlobe-Road-Extraction-Challenge](https://github.com/zlckanata/DeepGlobe-Road-Extraction-Challenge) *(Conversion from predictions to road score unclear)*

- 🟡 [RoadDetections dataset by Microsoft](https://github.com/microsoft/RoadDetections) · *Original coverage and postprocessing for global mileage unclear.*

- 🟡 [Satellite-image-road-extraction](https://github.com/amanhari-projects/Satellite-image-road-extraction) -> Road Extraction by Deep Residual U-Net · *Training dependencies not specified.*

- 🟡 [road_building_extraction](https://github.com/jeffwen/road_building_extraction) -> Pytorch implementation of U-Net architecture for road and building extraction · *Training dependencies not specified.*

- 🟡 [RCFSNet](https://github.com/CVer-Yang/RCFSNet) -> Road Extraction From Satellite Imagery by Road Context and Full-Stage Feature · *Training dependencies not specified.*

- 🟡 [SGCN](https://github.com/tist0bsc/SGCN) -> Split Depth-Wise Separable Graph-Convolution Network for Road Extraction in Complex Environments From High-Resolution Remote-Sensing Images · *Road test masks and preprocessing unclear.*

- 🟡 [ASPN](https://github.com/pshams55/ASPN) -> Road Segmentation for Remote Sensing Images using Adversarial Spatial Pyramid Networks · *Source and target road splits unclear.*

- 🟡 [cresi](https://github.com/avanetten/cresi) -> Road network extraction from satellite imagery, with speed and travel time estimates · *Evaluation folds and road graph conversion unclear.*

- 🟡 [D-LinkNet](https://github.com/NekoApocalypse/road-extraction-d-linknet) -> LinkNet with Pretrained Encoder and Dilated Convolution for High Resolution Satellite Imagery Road Extraction · *Evaluation masks and scoring route unclear.*

- 🟡 [Sat2Graph](https://github.com/songtaohe/Sat2Graph) -> Road Graph Extraction through Graph-Tensor Encoding · *20-city model variant and graph settings unclear.*

- 🟡 [RoadTracer-M](https://github.com/astro-ck/RoadTracer-M) -> Road Network Extraction from Satellite Images Using CNN Based Segmentation and Tracing · *Held-out road graphs and scoring unclear.*

- 🟡 [ScRoadExtractor](https://github.com/weiyao1996/ScRoadExtractor) -> Scribble-based Weakly Supervised Deep Learning for Road Surface Extraction from Remote Sensing Images · *Scribble annotations and training split unclear.*

- 🟡 [RoadDA](https://github.com/LANMNG/RoadDA) -> Stagewise Unsupervised Domain Adaptation with Adversarial Self-Training for Road Segmentation of Remote Sensing Images · *Target road tiles for adaptation unclear.*

- 🟡 [DeepSegmentor](https://github.com/yhlleo/DeepSegmentor) -> A Pytorch implementation of DeepCrack and RoadNet projects · *CRF refinement not yet released.*

- 🟡 [Cascaded Residual Attention Enhanced Road Extraction from Remote Sensing Images](https://github.com/liaochengcsu/Cascade_Residual_Attention_Enhanced_for_Refinement_Road_Extraction) · *Training dependencies not specified.*

- 🟡 [NL-LinkNet](https://github.com/SIAnalytics/nia-road-baseline) -> Toward Lighter but More Accurate Road Extraction with Non-Local Operations · *Road validation image list needs rebuilding.*

- 🟡 [IRSR-net](https://github.com/yangzhen1252/IRSR-net) -> Lightweight Remote Sensing Road Detection Network · *Road training settings and labelled test tiles unclear.*

- 🟡 [Road_detection_model](https://github.com/JonasImazon/Road_detection_model) -> Mapping Roads in the Brazilian Amazon with Artificial Intelligence and Sentinel-2 · *Training dependencies not specified.*

- 🟡 [DTnet](https://github.com/huzican695/DTnet) -> Road detection via a dual-task network based on cross-layer graph fusion modules · *Local image, road and edge label sets unclear.*

- 🟡 [Automatic-Road-Extraction-from-Historical-Maps-using-Deep-Learning-Techniques](https://github.com/UrbanOccupationsOETR/Automatic-Road-Extraction-from-Historical-Maps-using-Deep-Learning-Techniques) -> Automatic Road Extraction from Historical Maps using Deep Learning Techniques · *Training dependencies not specified.*

- 🟡 [Istanbul_Dataset](https://github.com/TolgaBkm/Istanbul_Dataset) -> segmentation on the Istanbul, Inria and Massachusetts datasets · *Inference checkpoint, labelled split and scoring command unclear.*

- 🟡 [D-LinkNet](https://github.com/ShenweiXie/D-LinkNet) -> 1st place solution in DeepGlobe Road Extraction Challenge · *First place requires original challenge evaluation.*

- 🟡 [PaRK-Detect](https://github.com/ShenweiXie/PaRK-Detect) -> PaRK-Detect: Towards Efficient Multi-Task Satellite Imagery Road Extraction via Patch-Wise Keypoints Detection · *Training dependencies not specified.*

- 🟡 [tile2net](https://github.com/VIDA-NYU/tile2net) -> Mapping the walk: A scalable computer vision approach for generating sidewalk network datasets from aerial imagery · *Segmentation weights, held-out streets and network scoring unclear.*

- 🟡 [LRDNet](https://github.com/dyl96/LRDNet) -> A Lightweight Road Detection Algorithm Based on Multiscale Convolutional Attention Network and Coupled Decoder Head · *Road mask comparison with reference network unclear.*

- 🟡 [Fine–Grained Extraction of Road Networks via Joint Learning of Connectivity and Segmentation](https://github.com/YXu556/RoadExtraction) -> uses SpaceNet 3 dataset · *Road mask comparison with reference network unclear.*

- 🟡 [PathFinder](https://github.com/Oraegbuayomide10/PathFinder) -> A Foundation Model for Road Mapping in Support of United Nations Humanitarian Affairs · *Evaluation images and model version unclear.*

- [awesome-deep-map](https://github.com/antran89/awesome-deep-map) -> A curated list of resources dedicated to deep learning / computer vision algorithms for mapping. The mapping problems include road network inference, building footprint extraction, etc.

- [Satellite Imagery Road Segmentation](https://medium.com/@nithishmailme/satellite-imagery-road-segmentation-ad2964dc3812) -> intro article on Medium using the kaggle [Massachusetts Roads Dataset](https://www.kaggle.com/datasets/balraj98/massachusetts-roads-dataset)

- [Label-Pixels](https://github.com/venkanna37/Label-Pixels) -> for semantic segmentation of roads and other features

- [hironex](https://github.com/johannesuhl/hironex) -> A python tool for automatic, fully unsupervised extraction of historical road networks from historical maps

### Segmentation - Buildings & rooftops

- 🟢 [poultry-cafos](https://github.com/microsoft/poultry-cafos) -> This repo contains code for detecting poultry barns from high-resolution aerial imagery and an accompanying dataset of predicted barns over the United States

- 🟢 [Building-Detection](https://github.com/EL-BID/Building-Detection) -> Raster Vision experiment to train a model to detect buildings from satellite imagery in three cities in Latin America

- 🟢 [CVNet](https://github.com/xzq-njust/CVNet) -> Contour Vibration Network for Building Extraction

- 🟢 [HiSup](https://github.com/SarahwXU/HiSup) -> Accurate Polygonal Mapping of Buildings in Satellite Imagery

- 🟢 [BuildingExtraction](https://github.com/KyanChen/BuildingExtraction) -> Building Extraction from Remote Sensing Images with Sparse Token Transformers

- 🟡 [Road and Building Semantic Segmentation in Satellite Imagery](https://github.com/Paulymorphous/Road-Segmentation) uses U-Net on the Massachusetts Roads Dataset & keras · *Original exclusions and test indices unclear.*

- 🟡 [SRBuildSeg](https://github.com/xian1234/SRBuildSeg) -> Making low-resolution satellite images reborn: a deep learning approach for super-resolution building extraction · *Building test masks for reconstructed images unclear.*

- 🟡 [automated-building-detection](https://github.com/rodekruis/automated-building-detection) -> Input: very-high-resolution (<= 0.5 m/pixel) RGB satellite images. Output: buildings in vector format (geojson), to be used in digital map products. Built on top of robosat and robosat.pink. · *Footprint subset and IoU mask threshold unclear.*


- 🟡 [JointNet-A-Common-Neural-Network-for-Road-and-Building-Extraction](https://github.com/ThomasWangWeiHong/JointNet-A-Common-Neural-Network-for-Road-and-Building-Extraction) · *Dataset directories for training and evaluation splits unclear.*

- 🟡 [nz_convnet](https://github.com/weiji14/nz_convnet) -> A U-net based ConvNet for New Zealand imagery to classify building outlines · *LINZ sheet selection and geographic split unclear.*

- 🟡 [polycnn](https://github.com/Lydorn/polycnn) -> End-to-End Learning of Polygons for Remote Sensing Image Classification · *Polygon annotations and evaluation split unclear.*

- 🟡 [spacenet_building_detection](https://github.com/motokimura/spacenet_building_detection) solution by [motokimura](https://github.com/motokimura) using Unet · *SpaceNet processing run and held-out building labels unclear.*

- 🟡 [Semantic-segmentation repo by fuweifu-vtoo](https://github.com/fuweifu-vtoo/Semantic-segmentation) -> uses pytorch and the [Massachusetts Buildings & Roads Datasets](https://www.cs.toronto.edu/~vmnih/data/) · *Test tiles for substitute imagery by architecture unclear.*

- [Extracting buildings and roads from AWS Open Data using Amazon SageMaker](https://aws.amazon.com/blogs/machine-learning/extracting-buildings-and-roads-from-aws-open-data-using-amazon-sagemaker/) -> With 🟡 [repo](https://github.com/aws-samples/aws-open-data-satellite-lidar-tutorial) · *Blind-test CSV missing. Fallback split has no seed.*

- 🟡 [rgb-footprint-extract](https://github.com/aatifjiwani/rgb-footprint-extract) -> a Semantic Segmentation Network for Urban-Scale Building Footprint Extraction Using RGB Satellite Imagery, DeepLavV3+ module with a Dilated ResNet C42 backbone · *Validation footprint tiles and checkpoint unclear.*

- 🟡 [SpaceNetExploration](https://github.com/yangsiyu007/SpaceNetExploration) -> A sample project demonstrating how to extract building footprints from satellite images using a semantic segmentation model. Data from the SpaceNet Challenge · *Scene split and proposal generation settings unclear.*

- 🟡 [solar-farms-mapping](https://github.com/microsoft/solar-farms-mapping) -> An Artificial Intelligence Dataset for Solar Energy Locations in India · *Solar farm polygons and held-out regions unclear.*

- 🟡 [ssai-cnn](https://github.com/mitmul/ssai-cnn) -> This is an implementation of Volodymyr Mnih's dissertation methods on his Massachusetts road & building dataset · *Labelled sample and test scene IDs unclear.*

- 🟡 [Remote-sensing-building-extraction-to-3D-model-using-Paddle-and-Grasshopper](https://github.com/Youssef-Harby/Remote-sensing-building-extraction-to-3D-model-using-Paddle-and-Grasshopper) · *Image assignments for 910-image evaluation unclear.*

- 🟡 [segmentation-enhanced-resunet](https://github.com/tranleanh/segmentation-enhanced-resunet) -> Urban building extraction in Daejeon region using Modified Residual U-Net (Modified ResUnet) and applying post-processing · *Full labelled Daejeon imagery and split unclear.*

- 🟡 [Mask RCNN for Spacenet Off Nadir Building Detection](https://github.com/ashnair1/Mask-RCNN-for-Off-Nadir-Building-Detection) · *COCO area ranges and detection limits need adjustment.*

- 🟡 [GRSL_BFE_MA](https://github.com/jiankang1991/GRSL_BFE_MA) -> Deep Learning-based Building Footprint Extraction with Missing Annotations using a novel loss function · *Training dependencies not specified.*

- 🟡 [FER-CNN](https://github.com/runnergirl13/FER-CNN) -> Detection, Classification and Boundary Regularization of Buildings in Satellite Imagery Using Faster Edge Region Convolutional Neural Networks · *Evaluation images and feature extraction checkpoint unclear.*

- 🟡 [Vector-Map-Generation-from-Aerial-Imagery-using-Deep-Learning-GeoSpatial-UNET](https://github.com/ManishSahu53/Vector-Map-Generation-from-Aerial-Imagery-using-Deep-Learning-GeoSpatial-UNET) -> applied to geo-referenced images which are very large size > 10k x 10k pixels · *Validation scenes and vector scoring settings unclear.*

- 🟡 [building-footprint-segmentation](https://github.com/fuzailpalnak/building-footprint-segmentation) -> pip installable library to train building footprint segmentation on satellite and aerial imagery, applied to Massachusetts Buildings Dataset and Inria Aerial Image Labeling Dataset · *Source images per patch split unclear.*

- 🟡 [SatFootprint](https://github.com/PriyanK7n/SatFootprint) -> building segmentation on the Spacenet 7 dataset · *Test label source and scoring unclear.*

- 🟡 [Multi-building-tracker](https://github.com/sebasmos/Multi-building-tracker) -> Multi-target building tracker for satellite images using deep learning · *Tracking sequence list and temporal scoring unclear.*

- 🟡 [Boundary Enhancement Semantic Segmentation for Building Extraction](https://github.com/hin1115/BEmodule-Satellite-Building-Segmentation) · *Area 6 tile assignments and scoring unclear.*

- 🟡 [Spacenet-Building-Detection](https://github.com/IdanC1s2/Spacenet-Building-Detection) · *Test tiles and mask threshold unclear.*

- 🟡 [MTL_homoscedastic_SRB](https://github.com/burakekim/MTL_homoscedastic_SRB) -> A Multi-Task Deep Learning Framework for Building Footprint Segmentation · *GDAL and Rasterio versions not specified.*

- 🟡 [FDANet](https://github.com/daifeng2016/FDANet) -> Full-Level Domain Adaptation for Building Extraction in Very-High-Resolution Optical Remote-Sensing Images · *Random split and image pairs for F1 unclear.*

- 🟡 [CBRNet](https://github.com/HaonanGuo/CBRNet) -> A Coarse-to-fine Boundary Refinement Network for Building Extraction from Remote Sensing Imagery · *Runtime and IoU image split unclear.*

- 🟡 [ASLNet](https://github.com/ggsDing/ASLNet) -> Adversarial Shape Learning for Building Extraction in VHR Remote Sensing Images · *Training dependencies not specified.*

- 🟡 [BRRNet](https://github.com/wangyi111/Building-Extraction) -> A Fully Convolutional Neural Network for Automatic Building Extraction From High-Resolution Remote Sensing Images · *Training dependencies not specified.*

- 🟡 [Multi-Scale-Filtering-Building-Index](https://github.com/ThomasWangWeiHong/Multi-Scale-Filtering-Building-Index) -> A Multi - Scale Filtering Building Index for Building Extraction in Very High - Resolution Satellite Imagery · *Benchmark scenes and building mask threshold unclear.*

- 🟡 [Models for Remote Sensing](https://github.com/bohaohuang/mrs) -> long list of unets etc applied to building detection · *Dataset-specific evaluator and label mapping unclear.*

- [Open Cities AI Challenge](https://www.drivendata.org/competitions/60/building-segmentation-disaster-resilience/) -> Segmenting Buildings for Disaster Resilience. Winning solutions 🟡 [on Github](https://github.com/drivendataorg/open-cities-ai-challenge/) *(External competition scoring required)*

- 🟡 [MAPNet](https://github.com/lehaifeng/MAPNet) -> Multi Attending Path Neural Network for Building Footprint Extraction from Remote Sensed Imagery · *WHU test split and model pairing unclear.*

- 🟡 [dual-hrnet](https://github.com/SIAnalytics/dual-hrnet) -> localizing buildings and classifying their damage level · *Shared event split for localization and damage unconfirmed.*

- 🟡 [ESFNet](https://github.com/mrluin/ESFNet-Pytorch) -> Efficient Network for Building Extraction from High-Resolution Aerial Images · *Test directory and pixel label conventions unclear.*

- 🟡 [CVCMFFNet](https://github.com/Jiankun-chen/CVCMFFNet-master) -> Complex-Valued Convolutional and Multifeature Fusion Network for Building Semantic Segmentation of InSAR Images · *Paired modalities and test indices unclear.*

- 🟡 [STEB-UNet](https://github.com/BrightGuo048/STEB-UNet) -> A Swin Transformer-Based Encoding Booster Integrated in U-Shaped Network for Building Extraction · *Training dependencies not specified.*

- 🟡 [dfc2020_baseline](https://github.com/lukasliebel/dfc2020_baseline) -> Baseline solution for the IEEE GRSS Data Fusion Contest 2020. Predict land cover labels from Sentinel-1 and Sentinel-2 imagery · *Organizers’ validation and test label release unclear.*

- 🟡 [Fusing multiple segmentation models based on different datasets into a single edge-deployable model](https://github.com/markusmeingast/Satellite-Classifier) -> roof, car & road segmentation · *Model combination and reference masks unclear.*

- 🟡 [ground-truth-gan-segmentation](https://github.com/zakariamejdoul/ground-truth-gan-segmentation) -> use Pix2Pix to segment the footprint of a building. The dataset used is AIRS · *Image assignments for the 875/95/94 split unclear.*

- 🟡 [UNICEF-Giga_Sudan](https://github.com/Kamal-Eldin/UNICEF-Giga_Sudan) -> Detecting school lots from satellite imagery in Southern Sudan using a UNET segmentation model · *Training dependencies not specified.*

- 🟡 [building_footprint_extraction](https://github.com/shubhamgoel27/building_footprint_extraction) -> The project retrieves satellite imagery from Google and performs building footprint extraction using a U-Net. · *Tile origins and test regions unclear.*

- 🟡 [projectRegularization](https://github.com/zorzi-s/projectRegularization) -> Regularization of building boundaries in satellite images using adversarial and regularized losses · *Regularization settings unclear.*

- 🟡 [PolyWorldPretrainedNetwork](https://github.com/zorzi-s/PolyWorldPretrainedNetwork) -> Polygonal Building Extraction with Graph Neural Networks in Satellite Images · *Benchmark annotations and scoring for predicted polygons unclear.*

- 🟡 [UNetFormer](https://github.com/WangLibo1995/GeoSeg) -> A UNet-like transformer for efficient semantic segmentation of remote sensing urban scene imagery · *Paper revision, split and repeated runs for mIoU unclear.*

- 🟡 [BES-Net](https://github.com/FlyC235/BESNet) -> Boundary Enhancing Semantic Context Network for High-Resolution Image Semantic Segmentation. Applied to Vaihingen and Potsdam datasets · *Vaihingen image lists use local paths.*

- 🟡 [CFENet](https://github.com/djzgroup/CFENet) -> A Context Feature Enhancement Network for Building Extraction from High-Resolution Remote Sensing Imagery · *WHU scene split and tile selection unclear.*

- 🟡 [CrossGeoNet](https://github.com/lqycrystal/coseg_building) -> A Framework for Building Footprint Generation of Label-Scarce Geographical Regions · *Training dependencies not specified.*

- 🟡 [AFM_building](https://github.com/lqycrystal/AFM_building) -> Building Footprint Generation Through Convolutional Neural Networks With Attraction Field Representation · *Weights, test images and reference footprints unclear.*

- 🟡 [RAMP (Replicable AI for MicroPlanning)](https://github.com/devglobalpartners/ramp-code) -> Building detection in low- and middle-income countries. The [project site](https://rampml.global/) provides the model and building dataset for humanitarian mapping. · *Geographic test areas for building F1 unclear.*

- 🟡 [Building-instance-segmentation](https://github.com/yuanqinglie/Building-instance-segmentation-combining-anchor-free-detectors-and-multi-modal-feature-fusion) -> Multi-Modal Feature Fusion Network with Adaptive Center Point Detector for Building Instance Extraction · *Local training and evaluation image lists unclear.*

- 🟡 [CGSANet](https://github.com/MrChen18/CGSANet) -> A Contour-Guided and Local Structure-Aware Encoder–Decoder Network for Accurate Building Extraction From Very High-Resolution Remote Sensing Imagery · *Checkpoint and reference annotations unclear.*

- 🟡 [building-footprints-update](https://github.com/wangzehui20/building-footprints-update) -> Learning Color Distributions from Bitemporal Remote Sensing Images to Update Existing Building Footprints · *Image pairs, initial polygons and reference updates unclear.*

- 🟡 [Thesis_Semantic_Image_Segmentation_on_Satellite_Imagery_using_UNets](https://github.com/rinkwitz/Thesis_Semantic_Image_Segmentation_on_Satellite_Imagery_using_UNets) -> This master thesis aims to perform semantic segmentation of buildings on satellite images from the SpaceNet challenge 1 dataset using the U-Net architecture · *Validation tiles for model selection unclear.*

- 🟡 [HD-Net](https://github.com/danfenghong/ISPRS_HD-Net) -> High-resolution decoupled network for building footprint extraction via deeply supervised body and boundary decomposition · *Validation checkpoint and dense CRF settings unclear.*

- 🟡 [RoofSense](https://github.com/DimitrisMantas/RoofSense/tree/master) -> A novel deep learning solution for the automatic roofing material classification of the Dutch building stock using aerial imagery and laser scanning data fusion · *Roof image split and model settings unclear.*

- 🟡 [DeepMAO](https://github.com/Sumanth181099/DeepMAO) -> Deep Multi-scale Aware Overcomplete Network for Building Segmentation in Satellite Imagery · *External challenge scoring required.*

- 🟡 [CMGFNet-Building_Extraction](https://github.com/hamidreza2015/CMGFNet-Building_Extraction) -> Deep Learning Code for Building Extraction from very high resolution (VHR) remote sensing images · *Training dependencies not specified.*

- 🟡 [Global Collinearity-aware Polygonizer for Polygonal Building Mapping in Remote Sensing](https://github.com/zhu-xlab/GCP) · *Evaluation annotation file and training iteration unclear.*

- 🟡 [Building Segmentation on LR-HR-SR Satellite Imagery](https://github.com/ESAOpenSR/Segmentation-Models-Benchmark) -> perform building delineation on different types of satellite imagery: Low-Resolution (LR), High-Resolution (HR), and Super-Resolution (SR). The goal is to compare the performance of segmentation models across these varying resolutions. · *Shared test footprints across resolutions unconfirmed.*

- 🟡 [UrbanGraphSAGE](https://github.com/OMUZ9924/UrbanGraphSAGE) -> Graph Neural Network (GraphSAGE) for urban building footprint extraction from Sentinel-2 satellite imagery · *Input graph and node split unclear.*

- 🟡 [terratorch-building-segmentation](https://github.com/OMUZ9924/terratorch-building-segmentation) -> Fine-tuning Geospatial Foundation Models (Prithvi, TerraMind) for building footprint segmentation from Sentinel-2 using TerraTorch — Algiers case study · *Building dataset version used for evaluation unclear.*

- 🟡 [UniBuild](https://github.com/zhu-xlab/UniBuild) -> code for paper: UniBuild: Unified Building Mapping From Multi-Source Optical Remote Sensing Imagery With Detail Decoding and Geometry Regularization · *Building evaluation regions by model variant unclear.*

- 🟡 [FCNN-example](https://github.com/emredog/FCNN-example) -> Single-image house segmentation with FCNN2 · *Reported model and checkpoint IDs differ.*

- 🔴 [IBS-AQSNet](https://github.com/zhilyzhang/IBS-AQSNet) -> Enhanced Automated Quality Assessment Network for Interactive Building Segmentation in High-Resolution Remote Sensing Imagery · *Quality assessment network implementation missing.*

- 🔴 [MRPolyBuild](https://github.com/zhu-xlab/MRPolyBuild) -> code for paper: Rethinking Resolution: Large-Scale Polygonal Building Detection Using Medium-Resolution (3-5m) Satellite Data · *Commercial imagery cannot be redistributed.*

- 🔴 [TF-SegNet](https://github.com/mathildor/TF-SegNet) -> AirNet building segmentation with infrared and RGB aerial imagery in Norway · *Norwegian aerial training and test data unavailable.*

- [find unauthorized constructions using aerial photography](https://medium.com/towards-artificial-intelligence/find-unauthorized-constructions-using-aerial-photography-and-deep-learning-with-code-part-2-b56ca80c8c99) -> [Dataset creation](https://pub.towardsai.net/find-unauthorized-constructions-using-aerial-photography-and-deep-learning-with-code-part-1-6d3ca7ff6fa0)

- [SAT2LOD2](https://github.com/gdaosu/lod2buildingmodel) -> an open-source, python-based GUI-enabled software that takes the satellite images as inputs and returns LoD2 building models as outputs

- [boundary_loss_for_remote_sensing](https://github.com/yiskw713/boundary_loss_for_remote_sensing) -> Boundary Loss for Remote Sensing Imagery Semantic Segmentation

- [dl_image_segmentation](https://github.com/harry-gibson/dl_image_segmentation) -> Uncertainty-Aware Interpretable Deep Learning for Slum Mapping and Monitoring. Uses SHAP

### Segmentation - Solar panels

- 🟢 [A Comparative Evaluation of Deep Learning Techniques for Photovoltaic Panel Detection from Aerial Images](https://github.com/links-ads/access-solar-panels)

- 🟡 [Deep-Learning-for-Solar-Panel-Recognition](https://github.com/saizk/Deep-Learning-for-Solar-Panel-Recognition) -> using both object detection with Yolov5 and Unet segmentation · *Google Maps imagery and geographic test set unclear.*

- 🟡 [hyperion_solar_net](https://github.com/fvergaracontesse/hyperion_solar_net) -> trained classificaton & segmentation models on RGB imagery from Google Maps · *Image split and classifier checkpoint for F1 unclear.*

- 🟡 [3D-PV-Locator](https://github.com/kdmayer/3D-PV-Locator) -> Large-scale detection of rooftop-mounted photovoltaic systems in 3D · *External preprocessing and source building geometry unclear.*

- 🟡 [PV_Pipeline](https://github.com/kdmayer/PV_Pipeline) -> DeepSolar for Germany · *German imagery version and rooftop test labels unclear.*

- 🟡 [solar-panels-detection](https://github.com/dbaofd/solar-panels-detection) -> using SegNet, Fast SCNN & ResNet · *Checkpoint and reference annotations unclear.*

- 🟡 [predict_pv_yield](https://github.com/openclimatefix/predict_pv_yield) -> Using optical flow & machine learning to predict PV yield · *Solar yield sites and forecast windows unclear.*

- 🟡 [Large-scale-solar-plant-monitoring](https://github.com/osmarluiz/Large-scale-solar-plant-monitoring) -> Remote Sensing for Monitoring of Photovoltaic Power Plants in Brazil Using Deep Semantic Segmentation · *Held-out photovoltaic plants and dates unclear.*

- 🟡 [Roofpedia](https://github.com/ualsg/Roofpedia) -> an open registry of green roofs and solar roofs across the globe identified by Roofpedia through deep learning · *Roof labels and test regions unclear.*

- 🟡 [remote-sensing-solar-pv](https://github.com/Lkruitwagen/remote-sensing-solar-pv) -> A repository for sharing progress on the automated detection of solar PV arrays in sentinel-2 remote sensing imagery · *Installation labels and validation areas per architecture unclear.*

- 🟡 [solar-panel-segmentation)](https://github.com/gabrieltseng/solar-panel-segmentation) -> Finding solar panels using USGS satellite imagery · *Classifier training samples and segmentation test set unclear.*

- 🟡 [solar_plant_detection](https://github.com/Amirmoradi94/solar_plant_detection) -> boundary extraction of Photovoltaic (PV) plants using Mask RCNN and Amir dataset · *Test sample IDs and training seed unclear.*

- 🟡 [SolarDetection](https://github.com/A-Stangeland/SolarDetection) -> unet on satellite image from the USA and France · *Original sampled test tiles unclear.*

- 🟡 [adopptrs](https://github.com/francois-rozet/adopptrs) -> Automatic Detection Of Photovoltaic Panels Through Remote Sensing using unet & pytorch · *Model version, panel annotations and spatial split unclear.*

- 🟡 [solar-panel-locator](https://github.com/TorrBorr/solar-panel-locator) -> the number of solar panel pixels was only ~0.2% of the total pixels in the dataset, so solar panel data was upsampled to account for the class imbalance · *Training and test tiles for panel masks unclear.*

- 🟡 [Satellite_ComputerVision](https://github.com/mjevans26/Satellite_ComputerVision) -> UNET to detect solar arrays from Sentinel-2 data, using Google Earth Engine and Tensorflow. Also covers parking lot detection · *Original scene collection and split unclear.*

- 🟡 [photovoltaic-detection](https://github.com/riccardocadei/photovoltaic-detection) -> Detecting available rooftop area from satellite images to install photovoltaic panels · *Rooftop split and evaluation settings unclear.*

- 🟡 [Solar_UNet](https://github.com/mjevans26/Solar_UNet) -> U-Net models delineating solar arrays in Sentinel-2 imagery · *Solar masks and U-Net test tiles unclear.*

- 🟡 [SolarDetection-solafune](https://github.com/bit-guber/SolarDetection-solafune) -> Solar Panel Detection Using Sentinel-2 for the Solafune Competition · *Solafune leaderboard requires external scoring.*

- 🟡 [UCSD_MLBootcamp_Capstone](https://github.com/FederCO23/UCSD_MLBootcamp_Capstone) -> Automatic Detection of Photovoltaic Power Stations Using Satellite Imagery and Deep Learning (Sentinel 2) · *Brazil Data Cube export and held-out sites unclear.*

- 🟡 [Direct Rooftop Solar Prediction (DRSP)](https://github.com/joshualee124/direct_rooftop_solar_prediction) -> predicts usable-rooftop masks and solar-energy heatmaps from RGB satellite imagery and regional sunlight values without explicit roof geometry. Code for paper: An Empirical Study on Learning Rooftop Solar Potential from Satellite Imagery Directly Without Explicit Geometry · *Building sample and label retrieval date unclear.*

- 🔴 [DeepSolar](https://github.com/wangzhecheng/DeepSolar) *(Original training and test data cannot be shared)* -> A Machine Learning Framework to Efficiently Construct a Solar Deployment Database in the United States. [Dataset on kaggle](https://www.kaggle.com/datasets/tunguz/deep-solar-dataset), actually used a CNN for classification and segmentation is obtained by applying a threshold to the activation map. Original code is tf1 but 🟡 [tf2/kers](https://github.com/aidan-fitz/deepsolar-v2) *(SPI checkpoint epoch for test classification unclear.)* and a 🟡 [pytorch implementation](https://github.com/wangzhecheng/deepsolar_pytorch) *(Access to original DeepSolar labels unclear)* are available. Also checkout [Visualizations and in-depth analysis .. of the factors that can explain the adoption of solar energy in ..  Virginia]

- 🔴 [solar-pv-global-inventory](https://github.com/Lkruitwagen/solar-pv-global-inventory) · *Training requires licensed SPOT 6/7 imagery and Descartes Labs access.*

- [Panel-Segmentation](https://github.com/NREL/Panel-Segmentation) -> Determine the presence of a solar array in the satellite image (boolean True/False), using a VGG16 classification model

- [Predicting the Solar Potential of Rooftops using Image Segmentation and Structured Data](https://medium.com/nam-r/predicting-the-solar-potential-of-rooftops-using-image-segmentation-and-structured-data-61198c39d57c) Medium article, using 20cm imagery & Unet

- [projects-solar-panel-detection](https://github.com/top-on/projects-solar-panel-detection) -> List of project to detect solar panels from aerial/satellite images

### Segmentation - Ships & vessels

- 🟡 [Universal-segmentation-baseline-Kaggle-Airbus-Ship-Detection](https://github.com/OniroAI/Universal-segmentation-baseline-Kaggle-Airbus-Ship-Detection) -> Kaggle Airbus Ship Detection Challenge - bronze medal solution · *Ensemble choices unclear. External scoring required.*

- 🟡 [Airbus-Ship-Segmentation](https://github.com/TheXirex/Airbus-Ship-Segmentation) -> unet · *Competition requires instance conversion and held-out labels.*

- 🟡 [airbus-ship-detection](https://github.com/odessitua/airbus-ship-detection) -> using DeepLabV3+ · *Instance scoring and challenge submission need reconstruction.*

- 🟡 [Unet with web-application applied to Airbus ships](https://github.com/glibesyck/ImageSegmentation) · *Test image directory and model variant unclear.*

### Segmentation - Other manmade

- 🟢 [MADOS](https://github.com/gkakogeorgiou/mados) -> Detecting Marine Pollutants and Sea Surface Features with Deep Learning in Sentinel-2 Imagery on the MADOS dataset

- 🟢 [SADMA](https://github.com/sheikhazhanmohammed/SADMA) -> Residual Attention UNet on MARIDA: Marine Debris Archive is a marine debris-oriented dataset on Sentinel-2 satellite images

- 🟢 [MambaMPD](https://github.com/Multimodal-Intelligence-Lab-MIL/MambaMPD) -> code for paper: MambaMPD: A Mamba-Driven Segmentation Framework for Marine Pollution Detection from Remote Sensing Imagery

- 🟡 [Aarsh2001/ML_Challenge_NRSC](https://github.com/Aarsh2001/ML_Challenge_NRSC) -> Electrical Substation detection · *Challenge image list for IoU unclear.*

- 🟡 [electrical_substation_detection](https://github.com/thisishardik/electrical_substation_detection) · *Evaluation images and detector settings unclear.*

- 🟡 [MCAN-OilSpillDetection](https://github.com/liyongqingupc/MCAN-OilSpillDetection) -> Oil Spill Detection with A Multiscale Conditional Adversarial Network under Small Data Training · *Spill masks and held-out SAR scenes unclear.*

- 🟡 [mining-detector](https://github.com/earthrise-media/mining-detector) -> detection of artisanal gold mines in Sentinel-2 satellite imagery for [Amazon Mining Watch](https://amazonminingwatch.org/). Also covers clandestine airstrips · *Data quarter and label revisions unclear.*

- 🟡 [EG-UNet](https://github.com/tist0bsc/EG-UNet) Deep Feature Enhancement Method for Land Cover With Irregular and Sparse Spatial Distribution Features: A Case Study on Open-Pit Mining · *Original sample lists and model file unclear.*

- 🟡 [plastics](https://github.com/earthrise-media/plastics) -> Detecting and Monitoring Plastic Waste Aggregations in Sentinel-2 Imagery · *Imagery export and validation sites unclear.*

- 🟡 [MAP-Mapper](https://github.com/CoDIS-Lab/MAP-Mapper) -> Marine Plastic Mapper is a tool for assessing marine macro-plastic density to identify plastic hotspots, underpinned by the MARIDA dataset. · *Copernicus query and plastic validation polygons unclear.*

- 🟡 [substation-seg](https://github.com/Lindsay-Lab/substation-seg) -> segmenting substations in Sentinel 2 satellite imagery · *Training dependencies not specified.*

- 🟡 [SAMSelect](https://github.com/geoJoost/SAMSelect) -> An Automated Spectral Index Search for Marine Debris using Segment-Anything (SAM) · *SAM prompts and image scaling unclear.*

### Panoptic segmentation

- 🟢 [utae-paps](https://github.com/VSainteuf/utae-paps) -> PyTorch implementation of U-TAE and PaPs for satellite image time series panoptic segmentation

- 🟡 [pastis-benchmark](https://github.com/VSainteuf/pastis-benchmark) · *Corrected loader revision and five-fold runs unclear.*

- 🟡 [BSB-Aerial-Dataset](https://github.com/osmarluiz/BSB-Aerial-Dataset) -> an example on how to use Detectron2's Panoptic-FPN in the BSB Aerial Dataset · *Panoptic scoring settings and benchmark split unclear.*

- [Things and stuff or how remote sensing could benefit from panoptic segmentation](https://softwaremill.com/things-and-stuff-or-how-remote-sensing-could-benefit-from-panoptic-segmentation/)

- [Panoptic-Generator](https://github.com/abilius-app/Panoptic-Generator) -> This module converts GIS data into panoptic segmentation tiles

### Segmentation - Miscellaneous

- 🟢 [Spectralformer](https://github.com/danfenghong/IEEE_TGRS_SpectralFormer) -> Rethinking hyperspectral image classification with transformers

- 🟢 [EDFT](https://github.com/h1063135843/EDFT) -> Efficient Depth Fusion Transformer for Aerial Image Semantic Segmentation

- 🟢 [CRGNet](https://github.com/YonghaoXu/CRGNet) -> Consistency-Regularized Region-Growing Network for Semantic Segmentation of Urban Scenes with Point-Level Annotations

- 🟢 [HR-Image-classification_SDF2N](https://github.com/SicongLiuRS/HR-Image-classification_SDF2N) -> A Shallow-to-Deep Feature Fusion Network for VHR Remote Sensing Image Classification

- 🟢 [RemoteSAM](https://github.com/1e12Leon/RemoteSAM) -> Towards Segment Anything for Earth Observation (SAM)

- 🟢 [MultiFranceFences](https://github.com/r-wenger/MultiFranceFences) -> Large-scale fence detection using deep learning and multimodal aerial imagery

- 🟡 [SegEarth-R2](https://github.com/earth-insights/SegEarth-R2) -> code and models for comprehensive language-guided segmentation of remote-sensing imagery. Paper: SegEarth-R2: Towards Comprehensive Language-guided Segmentation for Remote Sensing Images · *DeepSpeed settings and starting model unclear.*

- 🟡 [DCA](https://github.com/Luffy03/DCA) -> Deep Covariance Alignment for Domain Adaptive Remote Sensing Image Segmentation · *External test scoring required.*

- 🟡 [SCAttNet](https://github.com/lehaifeng/SCAttNet) -> Semantic Segmentation Network with Spatial and Channel Attention Mechanism · *Test tiles and class mapping unclear.*

- 🟡 [Efficient-Transformer](https://github.com/zyxu1996/Efficient-Transformer) -> Efficient Transformer for Remote Sensing Image Segmentation · *Test tiles and mask conventions unclear.*

- 🟡 [HRCNet-High-Resolution-Context-Extraction-Network](https://github.com/zyxu1996/HRCNet-High-Resolution-Context-Extraction-Network) -> High-Resolution Context Extraction Network for Semantic Segmentation of Remote Sensing Images · *HRCNet checkpoint and held-out masks unclear.*

- 🟡 [satellite-segmentation-pytorch](https://github.com/obravo7/satellite-segmentation-pytorch) -> explores a wide variety of image augmentations to increase training dataset size · *Segmentation image subset and test samples unclear.*

- 🟡 [Semantic-Segmentation-with-Sparse-Labels](https://github.com/Hua-YS/Semantic-Segmentation-with-Sparse-Labels) · *Test tiles and mask threshold unclear.*

- 🟡 [SNDF](https://github.com/mi18/SNDF) -> Superpixel-enhanced deep neural forest for remote sensing image semantic segmentation · *Runtime for compiled evaluation and forest modules unclear.*


- 🟡 [SSRN](https://github.com/zilongzhong/SSRN) -> Spect