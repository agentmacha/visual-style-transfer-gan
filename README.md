# Visual Style Transfer GAN

This project implements a CycleGAN-style image translation pipeline for photo-to-Monet visual style transfer.

The model is trained on unpaired image datasets and learns to transform natural photos into Monet-like paintings while preserving scene structure. The notebook combines adversarial learning with cycle consistency, identity loss, and perceptual loss to improve style realism and content retention.

## Project Overview

The project focuses on unpaired image-to-image translation between two visual domains:

- real-world photos
- Monet-style paintings

Instead of requiring paired examples, the model learns a mapping between these domains using a dual-generator and dual-discriminator setup.

## Model Components

The notebook includes:

- a custom dataset loader for Monet and photo images
- a ResNet-based generator for `Photo -> Monet`
- a ResNet-based generator for `Monet -> Photo`
- two discriminators for adversarial training
- cycle consistency loss
- identity loss
- perceptual loss using VGG features
- an inference loop for generating Monet-style outputs from test photos

## Training Setup

Key training details in the notebook:

- image augmentation with resize, crop, flip, and color jitter
- batch size of `1`
- `50` training epochs
- cycle consistency weight
- identity loss weight
- perceptual loss weight
- TensorBoard logging during training

## Repository Structure

```text
visual-style-transfer-gan/
  README.md
  .gitignore
  notebooks/
    lab1_part3.ipynb
```

## Dataset Note

The original training data used for this project is not committed to this repository. The local dataset contains large image folders and competition files, so the repo is kept lightweight by including the notebook only.

Expected dataset folders used by the notebook:

- `competition_data/monet_jpg`
- `competition_data/photo_jpg`
- `competition_data/Eval`

## Results Focus

This project is centered on:

- translating photos into Monet-style images
- preserving image content during style transfer
- improving output quality through multiple loss terms
- evaluating the tradeoff between style realism and structural consistency

## Why This Project Matters

This project demonstrates hands-on experience with GAN-based image style transfer, model training, qualitative output evaluation, and iterative experimentation on visually oriented generative AI systems.

## Short Description

`Built a CycleGAN-based photo-to-Monet style transfer pipeline using adversarial, cycle-consistency, identity, and perceptual losses to improve visual quality and style alignment.`
