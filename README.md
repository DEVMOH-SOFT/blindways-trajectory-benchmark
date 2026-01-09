# BlindWays Trajectory-Level Safety Benchmark

This repository contains an offline, trajectory-level implementation of the BlindWays–CARLA benchmark for evaluating safety in visually impaired pedestrian navigation.

## 📌 Overview

- Uses real BlindWays motion capture data
- Models GPS uncertainty (noise)
- Simulates environmental hazards (vehicles, obstacles, crossings, dynamic hazards)
- Computes explainable safety metrics

## 🧠 What’s Included

- `carlabenchmark.ipynb`: Main Colab notebook with experiments
- Functions for:
  - Trajectory extraction
  - Noise modeling
  - Hazard modeling
  - Safety scoring

## 📁 Dataset

The BlindWays dataset is **not included** due to size and licensing.  
You must download it separately and mount it in Google Drive.

## ⚙ Running the Code

1. Open the notebook in Google Colab
2. Mount your Google Drive
3. Place the BlindWays dataset path correctly
4. Run all cells

## 📊 Results

This project demonstrates:
- Safety score degradation with increasing noise
- Multi-trajectory benchmarking
- Hazard interaction scenarios

## 🧾 Author

DEVMOH-SOFT  
Project completed as part of an academic research implementation.
