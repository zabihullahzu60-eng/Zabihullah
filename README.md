# Peshawar Agri-Doctor
Building AI course project

## Summary
An AI mobile app that helps farmers in KPK detect wheat diseases early. Farmer takes photo of leaf, AI gives diagnosis Yellow Rust 92%, and suggests treatment in Urdu/Pashto voice. Works offline on low-end phones.

## Background
Problem: 40% crop loss in KPK due to late detection of wheat rust and leaf blight. No access to agronomists. I am from Peshawar and saw farmers lose crops. Important because agriculture supports millions.

## How is it used?
1. Farmer takes photo of leaf.
2. AI gives diagnosis: Yellow Rust 92%
3. App suggests treatment in Urdu/Pashto voice. Used offline on low-end Android phones.

## Data sources and AI methods
Data: PlantVillage 50k images + 500 local images Peshawar farms + PMD weather data.
AI: CNN MobileNetV2, Transfer Learning, TensorFlow Lite. Image Classification.

## Challenges
Does NOT solve water, soil, market price. Accuracy not 100%, needs agronomist validation. Ethical: privacy, pesticide misuse risk.

## What next?
Make MVP for 3 wheat diseases >85% accuracy. Add Pashto voice + offline mode. Partner with KP Agriculture Dept to reach 10,000 farmers.
