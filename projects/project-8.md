---
layout: project
type: project
image: crop_images/classification1.PNG
title: "Crop Area Estimation and Yield Prediction Using Remote Sensing and Regression Modelling"
permalink: projects/Crop-production
date: 2023-05-05
location: "Córdoba, Argentina"
tools: [Sentinel-2, NDVI time series, Land cover classification, Regression modelling, Ministry of Agriculture statistics]
labels:
  - crop mapping
  - food security
  - NDVI
  - Sentinel-2
  - climate-smart agriculture
summary: "Crop area estimated within 18% of official statistics, and 75% of yield variation explained, from satellite imagery alone in Córdoba, Argentina. A faster, cheaper complement to farm-by-farm crop surveys."
stats:
  - value: "18%"
    label: area difference vs official statistics
  - value: "0.78"
    label: "R² for yield prediction"
  - value: "4"
    label: crops mapped
impact_title: "Why it matters"
impact:
  - "**Earlier, fuller crop statistics:** governments plan food security, trade and input support around crop data. A satellite estimate covers every field and can be produced during the season."
  - "**Less reliance on slow surveys:** field officers travelling farm to farm and extrapolating from samples is slow, costly and often too coarse to rely on."
  - "**Room to improve:** adding soil, rainfall and temperature data alongside NDVI would tighten the estimates further."
links:
  - label: Code
    url: https://github.com/japhethkimeu/crop-production
    icon: github
---

## The challenge
Acreage and yield figures drive decisions across the agriculture sector. Most countries still collect them by sending field officers to farms to interview farmers, then extrapolating from samples. The results come late, cost a lot, and are often too generalised to rely on.

## Approach
I estimated planted area and yield for soybean, maize, millet and peanut in Córdoba for the 2019/20 season. NDVI follows the crop calendar: low from planting in September–December, peaking in mid-February, then falling as crops mature. I used Sentinel-2 imagery from the January–March peak to classify land cover and measure planted area. I then regressed mean NDVI per region against reported yields from the [Ministry of Agriculture, Livestock and Fisheries](https://datos.magyp.gob.ar/dataset).

<img src="../crop_images/combined.PNG">

## Results
Estimated crop area came **within 18% of official figures**. A single satellite measure of crop vigour explained **75% of the variation in yield** between regions (R² = 0.78, adjusted R² = 0.75).

<img src="../crop_images/combined1.PNG">
