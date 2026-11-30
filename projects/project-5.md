---
layout: project
type: project
image: images/predict_1.PNG
title: "Deep Learning for Forest Cover Loss Detection Using Sentinel-2 Imagery"
permalink: projects/deforestation_mapping
date: 2023-01-24
location: "Mato Grosso, Brazil"
tools: [Sentinel-2, U-Net, MobileNetV2, TensorFlow / Keras, ArcGIS Pro]
labels:
  - deforestation
  - deep learning
  - CNN
  - Sentinel-2
  - forest monitoring
summary: "Forest clearing detected automatically with 91% accuracy across Brazil's Mato Grosso frontier. A model like this turns every new Sentinel-2 pass into a deforestation alert without anyone digitising a map by hand."
stats:
  - value: "91.2%"
    label: accuracy on unseen imagery
  - value: "5,122"
    label: labelled image chips
  - value: "3"
    label: frontier regions mapped
impact_title: "Why it matters"
impact:
  - "**Monitoring at the speed of the satellite:** Sentinel-2 passes every few days. An automated model can turn each pass into a forest loss map, so agencies respond while clearing is happening instead of months later."
  - "**Built for the people who act on it:** forest agencies, REDD+ projects and carbon programmes need clear maps of where forest has gone, not raw imagery."
  - "**A clear path to better accuracy:** higher-quality training masks are the next step to push accuracy beyond 91%."
links:
  - label: Code
    url: https://github.com/japhethkimeu/deep_learning
    icon: github
---

## The challenge
Brazil has lost over 500,000 km² of natural vegetation in 50 years, much of it on the Mato Grosso agricultural frontier. Satellites already capture that clearing every few days. The slow part is turning imagery into maps someone can act on, because that still depends on analysts drawing boundaries by hand.

## Approach
I cut cloud-free Sentinel-2 scenes from three regions of Mato Grosso into 5,122 image chips with matching forest loss masks (256 × 256 px). I trained a U-Net segmentation model on them, using a MobileNetV2 encoder with pre-trained weights to learn robust features from limited data. The model was trained first with the encoder frozen, then fine-tuned end to end.

<img src="../images/u-net-architecture.png">
<span class="caption">U-Net encoder–decoder architecture. More on U-Net: <a href="https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/">Ronneberger et al.</a></span>

## Results
The model reached 97.8% accuracy in training and **91.2% on imagery it had never seen**. Its predicted forest loss closely follows the reference masks across all three regions.

<img src="../images/predict_2.PNG">

<img src="../images/predict_3.PNG">
