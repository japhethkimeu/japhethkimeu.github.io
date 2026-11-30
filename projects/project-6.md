---
layout: project
type: project
image: images/mndwi.PNG
title: "Flood Extent Mapping and Damage Assessment in Peru Using Sentinel-2"
permalink: projects/flood_analysis
date: 2023-03-05
location: "Piura Province, Peru"
tools: [Sentinel-2, MNDWI, Google Earth Engine, GHSL population, MODIS / ESA land cover]
labels:
  - flood mapping
  - damage assessment
  - Sentinel-2
  - Google Earth Engine
  - humanitarian
summary: "More than 16,000 people affected and 877 hectares of cropland under water: a rapid damage assessment of the 2021 Piura floods in Peru, produced from free satellite imagery without a single field visit."
stats:
  - value: "16,000+"
    label: people in the flood zone
  - value: "877 ha"
    label: of cropland under water
  - value: "0"
    label: field visits needed
impact_title: "Why it matters"
impact:
  - "**Answers in the first days:** responders learn who and what is affected, and where, before field teams can get in."
  - "**Targeted relief:** relief, recovery and agricultural support can go where the damage actually is. Farmland was the hardest-hit land use."
  - "**Repeatable anywhere:** the same workflow works for any flood with clear-sky imagery, supporting humanitarian response, insurance and climate adaptation planning."
links:
  - label: Code
    url: https://github.com/japhethkimeu/flood_analysis
    icon: github
---

## The challenge
In March 2021, El Niño-like rains caused severe flooding across Peru, damaging more than 3,000 homes and killing dozens of people. Piura Province was among the worst hit. In the first days after a disaster, responders can't wait for field surveys to know who is affected and which land is under water.

## Approach
I compared Sentinel-2 imagery from before and after the flood in Google Earth Engine. A Modified Normalised Difference Water Index (MNDWI) separated new floodwater from normal water, giving a flood footprint. I overlaid that footprint on the Global Human Settlement Layer to count the people inside it, and on MODIS/ESA land cover to measure the cropland it covered.

## Results
The flood put **more than 16,000 people's homes** under water and inundated **over 877 hectares of cropland**, making agriculture the hardest-hit land use.

<img src="../images/combined_flood.PNG">
