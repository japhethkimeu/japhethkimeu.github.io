---
layout: project
type: project
image: images/change12-22.PNG
title: "Two-Decade Wetland Loss Analysis in the Lake Victoria Basin Using Landsat Time-Series"
permalink: projects/wetland_change_detection
date: 2023-03-25
location: "Kampala, Lake Victoria Basin, Uganda"
tools: [Landsat 5 / 7 / 8, Google Earth Engine, NDVI / NDWI / EVI, Land cover classification, Change detection]
labels:
  - wetlands
  - land cover change
  - Landsat
  - Google Earth Engine
  - ecosystem restoration
summary: "Over 14,000 hectares of Lake Victoria wetlands around Kampala lost to urban growth and farming in 20 years, with most of the loss after 2012. Evidence to target Uganda's wetland protection and restoration."
stats:
  - value: "14,000+ ha"
    label: of wetland lost
  - value: "20 yrs"
    label: of Landsat record analysed
  - value: "2012–22"
    label: the decade of fastest loss
impact_title: "Why it matters"
impact:
  - "**Makes loss visible:** regulators can't act on wetland loss they can't see. These maps show where wetlands disappeared and how fast."
  - "**Targets enforcement:** Uganda's wetland policy can be aimed at the places under most pressure from urban expansion."
  - "**Tracks progress:** the method runs on the free Landsat archive, so it can be repeated to check whether protection is working."
links:
  - label: Code
    url: https://github.com/japhethkimeu/wetlands-change-detection
    icon: github
---

## The challenge
Lake Victoria's wetlands supply food and water, shelter rich bird and animal life, buffer floods and purify water. They are under pressure from encroachment for farming and settlement, pollution and overfishing. Uganda is working to protect and restore them, but without long-term data the scale and pace of loss is hard to see.

## Approach
I built cloud-free Landsat median composites for three periods: 1999–2002 (Landsat 7), 2009–2012 (Landsat 5) and 2019–2022 (Landsat 8). I added NDVI, NDWI and EVI to sharpen the difference between wetland, water, cropland and built-up land, then classified each composite in Google Earth Engine. Comparing the three maps showed what each hectare of wetland had become.

<img src="../images/wetland_classified.PNG">

## Results
**More than 14,000 hectares of wetland were converted to urban land and cropland between 2002 and 2022.** The loss accelerated sharply after 2012 as Kampala expanded under population pressure. Over the same decade, the city also absorbed much of the surrounding cropland.

<img src="../images/wetland_changes.PNG">
