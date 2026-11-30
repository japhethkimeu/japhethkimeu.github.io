---
layout: project
type: project
image: images/vhi_2022.PNG
title: "Drought Early Warning in the Horn of Africa Using MODIS Time-Series in Google Earth Engine"
permalink: projects/drought_monitoring
date: 2022-09-25
location: "Horn of Africa"
tools: [MODIS NDVI, MODIS Land Surface Temperature, Vegetation Health Index, Google Earth Engine]
labels:
  - drought monitoring
  - food security
  - MODIS
  - Google Earth Engine
  - climate resilience
summary: "Pinpointed where the 2022 long-rains drought hit hardest across the Horn of Africa, with severe to extreme conditions in Eritrea, Djibouti, Somalia, Ethiopia and north-eastern Kenya, ranked against 13 seasons of satellite record."
stats:
  - value: "13"
    label: long-rains seasons analysed (2010–2022)
  - value: "5"
    label: countries in severe to extreme drought in 2022
  - value: "100%"
    label: free, open satellite data
impact_title: "Why it matters"
impact:
  - "**Shows where it is worst:** responders need to know where drought is most severe so food, water and livestock support goes there first."
  - "**Shows how bad it is:** each season is measured against its own 13-year history, which turns \"it's dry\" into evidence."
  - "**Repeatable every season:** built entirely on free MODIS data in Earth Engine, so early-warning teams can rerun it each season."
links:
  - label: Code
    url: https://github.com/japhethkimeu/droughtmonitoring
    icon: github
---

## The challenge
Repeated failed rainy seasons have left millions of people and livestock in the Horn of Africa facing hunger and water shortages. Drought responders need more than confirmation that conditions are dry. They need to know where it is worst and how this season compares with past ones, so they can target scarce resources.

## Approach
I computed the Vegetation Health Index (VHI) for every March–June long-rains season from 2010 to 2022 in Google Earth Engine. VHI combines two signals from MODIS, each measured against its own historical range:

- **Vegetation Condition Index (VCI):** how green vegetation is, from NDVI
- **Temperature Condition Index (TCI):** how much heat stress it is under, from land surface temperature

<div class="ui small rounded images">
  <img class="ui image" src="../images/vci.PNG">
  <img class="ui image" src="../images/tci.PNG">
</div>

## Results
**2022 was a regional drought, not a local one.** Vegetation health fell to severe or extreme levels across almost the entire region. The worst and most prolonged conditions were in Eritrea, Djibouti, Somalia, Ethiopia and north-eastern Kenya.

<img src="../images/combined_vhi.PNG">
