---
layout: project
type: project
image: images/Classified11.JPG
title: "Land Degradation Mapping Using Machine Learning and Sentinel-2 Imagery"
permalink: projects/gully
date: 2022-11-15
tools: [Sentinel-2, Sen2Cor, Random Forest, Support Vector Machines]
labels:
  - land degradation
  - machine learning
  - Random Forest
  - Sentinel-2
  - soil erosion
summary: "Gullies, the most destructive form of soil erosion, mapped from free satellite imagery, so restoration programmes can find their worst-eroding land without walking every hillside."
stats:
  - value: "⅔"
    label: "of Africa's productive land is degraded (UNCCD)"
  - value: "46%"
    label: of sub-Saharan degradation is caused by water erosion
  - value: "2"
    label: machine learning models compared
impact_title: "Why it matters"
impact:
  - "**Finds the worst damage first:** gullies strip away huge volumes of soil and cut farmland out of production. Mapping them shows restoration programmes where to start."
  - "**Scales beyond field surveys:** locating gullies on foot is slow. Free satellite imagery covers whole landscapes."
  - "**Supports reporting:** gully maps can feed land degradation neutrality targets and track restoration over time."
links:
  - label: Code
    url: https://github.com/japhethkimeu/gully_feature_mapping
    icon: github
---

## The challenge
About two-thirds of Africa's productive land is degraded (UNCCD 2013), and water erosion causes 46% of land degradation in sub-Saharan Africa (Jones et al. 2013). Gullies are its most severe form, carrying off huge volumes of soil (Daba, Rieger and Strauss 2003). Restoration programmes need to know where gullies are before they can target check dams, revegetation or land-use changes. Finding them on the ground is slow and hard to scale.

## Approach
I atmospherically corrected Sentinel-2 imagery with Sen2Cor and digitised reference samples of gully and non-gully land. I then trained and compared two machine learning classifiers:

- **Random Forest:** an ensemble of decision trees whose combined vote outperforms any single tree (Breiman 2001)
- **Support Vector Machines:** which find the optimal boundary separating gully from non-gully pixels (Vapnik 1982)

## Results
The classifiers produce landscape-scale maps that separate active gullies from surrounding land, from freely available imagery. That gives restoration and soil conservation programmes a starting map for targeting their work.

<img src="../images/Classified11.JPG">
