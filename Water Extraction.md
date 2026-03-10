# Project1 Automatic Water Extraction from Landsat/Sentinel using Google Earth Engine

## Codelinks

https://code.earthengine.google.com/ab2b6b0a80afefb0d1fbafc077e067f7

## Introduction

This project demonstrates an automatic method for extracting water bodies from satellite imagery using the Google Earth Engine (GEE) platform. The workflow uses Landsat/sentinel multispectral imagery and the Normalized Difference Water Index (NDWI) or other index to detect surface water.

The project is designed as a simple example of remote sensing analysis using cloud-based geospatial processing.

## Background

Water body detection is an important task in remote sensing and environmental monitoring. Accurate extraction of lakes, rivers, and reservoirs can support applications such as:

- hydrological monitoring
- flood detection
- environmental protection
- water resource management

In this project, indexs is used to distinguish water from other land cover types based on spectral reflectance.

## Method

The water extraction process consists of the following steps:

1. Select imagery from Google Earth Engine.
2. Apply cloud masking if necessary.
3. Calculate the Index.
4. Apply a threshold to identify water pixels.
5. Generate a binary water mask.

e.g NDWI formula:

NDWI = (Green − NIR) / (Green + NIR)

Where:

Green = Sentinel-2 Band 3  
NIR = Sentinel-2 Band 8

Water bodies typically produce higher NDWI values compared to vegetation or soil.
