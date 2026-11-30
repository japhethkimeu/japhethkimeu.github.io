---
layout: project
type: project
image: images/ndvi.png
title: "Wildlife Corridor Mapping for Human-Elephant Coexistence in Namibia"
permalink: projects/elephant-movement
date: 2024-07-02
client: "Elephant-Human Relations Aid (EHRA)"
location: "Kunene & Erongo, Namibia"
role: "Geospatial & EO analysis, Connected Conservation Foundation"
tools: [Airbus Pléiades Neo (30 cm), GPS collar telemetry, Google Earth Engine, NDVI, Land cover classification]
labels:
  - wildlife corridor
  - human-wildlife conflict
  - Airbus Pleiades Neo
  - conservation
  - Satellites for Biodiversity
summary: "Turned Airbus Pléiades Neo imagery and 27,000+ GPS collar fixes into the maps that EHRA, farmers and Namibia's Ministry of Environment used to plan corridors, validate conflict hotspots and agree on mitigation priorities."
stats:
  - value: "27,167"
    label: GPS collar fixes analysed
  - value: "10"
    label: elephant collars tracked
  - value: "30 cm"
    label: Pléiades Neo imagery resolution
  - value: "90%"
    label: of movement on gentle terrain
impact:
  - "**From analysis to agreement:** EHRA used the maps in community workshops and joint meetings with commercial farmers and the Ministry of Environment, Forestry and Tourism, where farmers validated conflict hotspots, water points and fences through participatory mapping."
  - "**Fairer prioritisation:** communal farmers, conservancies and traditional authorities used the maps to agree which mitigation projects to fund first."
  - "**Land set aside for elephants:** on Otjongoro Farm the data revealed heavy use of a natural spring. The farmer gave that area over to elephants, and EHRA fenced off an \"elephant corner\" that the herd now uses."
  - "**Foundation for corridor design:** the outputs underpin EHRA's corridor planning, its EarthRanger live-tracking platform for farmers, and its Ethical Elephant Tourism campaign."
links:
  - label: Explore the app
    url: https://kimeu.users.earthengine.app/view/elephant-movement
    icon: map outline
  - label: Read the case study
    url: https://connectedconservation.foundation/ecosystem-insights-hub/using-satellite-imagery-to-build-foundation-of-elephant-corridors-in-namibia/
    icon: book
  - label: Code
    url: https://github.com/japhethkimeu/elephant-movement
    icon: github
---

## The challenge
In Namibia's Kunene and Erongo regions, desert-adapted elephants range into commercial farmland in search of water and forage. They break fences and damage crops and infrastructure, and some farmers respond with lethal measures. Elephant-Human Relations Aid (EHRA) needed evidence of *why* elephants move where they do, so it could design a corridor that both farmers and elephants could live with.

EHRA was a winner of the 2023 Satellites for Biodiversity Awards, run by the Connected Conservation Foundation with the Airbus Foundation. Through the award, I provided the geospatial and Earth observation analysis.

## Approach
I classified 30 cm Airbus Pléiades Neo imagery, covering roughly 73 × 32 km, into land cover and habitat maps in Google Earth Engine. I then combined these maps with EHRA's GPS collar data: 10 collars and 27,167 hourly fixes from January to April 2024. Against each fix I tested the landscape factors that could explain movement: slope, vegetation health (NDVI), rivers, fencelines, population density and water points.

<img src="../images/elephant-movement.png">

## Results

- **Water drives movement.** Elephants returned repeatedly to specific water points, including man-made ones.
- **Vegetation pulls them along rivers.** NDVI showed a strong preference for healthy vegetation, especially along river channels.
- **Terrain constrains them.** 90% of movements were on gentle slopes. Elephants avoided steep ground, densely populated areas and deep river sections.
- **Fences redirect but don't stop them.** Elephants followed fence lines when blocked, but sometimes broke through into commercial farms. These crossing points are where conflict happens.

## What's next
EHRA plans to extend the analysis into the wet season, using annual data for corridor planning. It also plans a machine-learning tool to detect man-made water points across a wider area.
