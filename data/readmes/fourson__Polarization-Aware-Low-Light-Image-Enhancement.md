# Polarization-Aware Low-Light Image Enhancement

By Chu Zhou, Minggui Teng, Youwei Lyu, Si Li, Chao Xu, Boxin Shi
![Network](Network.png)

[PDF](https://ojs.aaai.org/index.php/AAAI/article/download/25486/25258) | [SUPP](https://github.com/fourson/Polarization-Aware-Low-Light-Image-Enhancement/blob/master/supp.pdf)

## Abstract
Polarization-based vision algorithms have found uses in various applications since polarization provides additional physical constraints. However, in low-light conditions, their performance would be severely degenerated since the captured polarized images could be noisy, leading to noticeable degradation in the degree of polarization (DoP) and the angle of polarization (AoP). Existing low-light image enhancement methods cannot handle the polarized images well since they operate in the intensity domain, without effectively exploiting the information provided by polarization. In this paper, we propose a Stokes-domain enhancement pipeline along with a dual-branch neural network to handle the problem in a polarization-aware manner. Two application scenarios (reflection removal and shape from polarization) are presented to show how our enhancement can improve their results.

## Prerequisites
* Linux Distributions (tested on Ubuntu 20.04).
* NVIDIA GPU and CUDA cuDNN
* Python >= 3.7
* Pytorch >= 1.10.0
* cv2
* numpy
* tqdm
* tensorboardX (for training visualization)

## Resources

Download the archives you need from [OneDrive](https://1drv.ms/f/c/e180bd5b5c33fc7c/IgDjC5_mVyweQ5P-hIOGdvtiAQT7-fu0nVSI7bD6GN-oA2Q) and extract each one in the repository root.

| File in OneDrive | Contents |
| --- | --- |
| `checkpoint.zip` | RGB and grayscale models |
| `raw_images.zip` | PLIE training and test images |

## Pre-trained models
* Use `checkpoint/Ours.pth` for RGB images and `checkpoint/Ours_gray.pth` for grayscale images.

## Inference
* RGB images:
```
python execute/infer_subnetwork2.py -r checkpoint/Ours.pth --data_dir <path_to_input_data> --result_dir <path_to_result_data> --data_loader_type InferDataLoader --verbose_output 1 default
```
* Grayscale images (converted from the RGB images):
```
python execute/infer_subnetwork2.py -r checkpoint/Ours_gray.pth --data_dir <path_to_input_data> --result_dir <path_to_result_data> --data_loader_type GrayInferDataLoader --verbose_output 1 gray
```
* Real grayscale images captured by a polarization camera (used for applications):
```
python execute/infer_subnetwork2.py -r checkpoint/Ours_gray.pth --data_dir <path_to_input_data> --result_dir <path_to_result_data> --data_loader_type RealGrayInferDataLoader --verbose_output 1 gray
```

## Visualization
Since the file format we use is `.npy`, we provide scrips for visualization:
* use `notebooks/visualize_aop.py` to visualize the AoP
* use `notebooks/visualize_dop.py` to visualize the DoP
* use `notebooks/visualize_S0.py` to visualize S0
* use `notebooks/visualize_S1_S2.py` to visualize S1 or S2

## About the metrics
* To align with previous works, we compute PSNR/SSIM following these steps:
  * For S0 (in the range of [0, 2])
    * Divide it by 2 to normalize its values to [0, 1]
    * Compute PSNR/SSIM
  * For DoP (in the range of [0, 1])
    * Average three color channels into a single average channel
    * Copy the average channel back to three channel
    * Compute PSNR/SSIM
  * For AoP (in the range of [0, pi])
    * Divide it by pi to normalize its values to [0, 1]
    * Average three color channels into a single average channel
    * Copy the average channel back to three channel
    * Compute PSNR/SSIM

## How to use our PLIE dataset
* About the PLIE dataset
  * The first open-source dataset for polarized low-light image enhancement
  * Containing pairwise polarized low- and normal-light images
  * Details can be found in the supplementary materials
* The `raw_images/` directory contains images captured with a Lucid Vision Phoenix polarization camera.
  * `raw_images/for_train/` contains the training images.
  * `raw_images/for_test/` contains the test images.
* Run `mkdir -p data/test data/train` in the repository root. Then run the preprocessing scripts from `scripts/` so that their relative paths resolve correctly.
  * For obtaining the dataset for testing:
    1. run `preprocess_dataset.py` after setting the `in_dir` and `out_base_dir` parameters in it to `'../raw_images/for_test'` and `'../raw_images/data_test_temp'` respectively
    2. run `make_dataset_test.py`
    3. now you can find the dataset for testing in `data/test`
  * For obtaining the dataset for training:
    1. run `preprocess_dataset.py` after setting the `in_dir` and `out_base_dir` parameters in it to `'../raw_images/for_train'` and `'../raw_images/data_train_temp'` respectively
    2. run `make_dataset_train.py`
    3. now you can find the dataset for training in `data/train`
  
## Training your own model
* RGB:
```
python execute/train.py -c config/subnetwork2.json
```
* Grayscale:
```
python execute/train.py -c config/subnetwork2_gray.json
```
Note that all config files (`config/*.json`) and the learning rate schedule function (MultiplicativeLR) at `get_lr_lambda` in `utils/util.py` could be edited

## Citation
If you find this work helpful to your research, please cite:
```bibtex
@inproceedings{zhou2023polarization,
  title = {Polarization-Aware Low-Light Image Enhancement},
  author = {Zhou, Chu and Teng, Minggui and Lyu, Youwei and Li, Si and Xu, Chao and Shi, Boxin},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  pages = {3742--3750},
  year = {2023}
}
```
