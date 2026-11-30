---
layout: project
type: project
image: images/annual_soil_loss.JPG
title: "Soil Erosion Risk Assessment Using RUSLE in Google Earth Engine"
permalink: projects/soil_loss_assessment
date: 2022-12-04
location: "North-Western Somalia"
tools: [RUSLE, Google Earth Engine, Rainfall erosivity, Soil erodibility, DEM slope analysis, Land cover]
labels:
  - soil erosion
  - RUSLE
  - land degradation
  - Google Earth Engine
  - Somalia
summary: "North-Western Somalia is losing an average of 36 tonnes of soil per hectare every year, concentrated on its steep highlands. The analysis shows land managers where conservation will save the most soil, and later became a public erosion app."
stats:
  - value: "36 t/ha/yr"
    label: average annual soil loss
  - value: "5"
    label: erosion factors combined
  - value: "1"
    label: public app built from the workflow
impact_title: "Why it matters"
impact:
  - "**A clear starting point:** soil and water conservation works best on the slopes losing the most soil. The map shows where those slopes are."
  - "**Supports national targets:** evidence for land degradation neutrality and natural resource planning in a region where field data is scarce."
  - "**Scaled into a tool:** the workflow became a public [Soil Erosion Risk Estimation app](https://ee-kimeu.projects.earthengine.app/view/soil-erosion-estimation) that anyone can run for their own area."
links:
  - label: Try the app
    url: https://ee-kimeu.projects.earthengine.app/view/soil-erosion-estimation
    icon: map outline
  - label: Code
    url: https://github.com/japhethkimeu/soil_loss_assessment
    icon: github
---

## The challenge
Soil erosion strips the topsoil that farming and grazing depend on. In North-Western Somalia, field measurements are scarce, so land managers have little evidence about where erosion is worst or where conservation would make the biggest difference.

## Approach
I implemented the Revised Universal Soil Loss Equation (RUSLE; Renard et al. 1996) in Google Earth Engine:

> **A = R × K × LS × C × P**

The equation multiplies five factors to give annual soil loss (A) in tonnes per hectare: rainfall erosivity (R), soil erodibility (K), slope length-steepness (LS), cover management (C) and support practice (P).

<div class="ui small rounded images">
  <img class="ui image" src="../images/combined.PNG">
</div>

## Results
**The region loses an average of 36.05 tonnes of soil per hectare every year.** The losses concentrate on steep mountainous and hilly terrain, where rainfall washes topsoil off exposed slopes.

<img src="../images/annual_soil_loss.JPG">
