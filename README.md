# 📊 Motorsport Telemetry Dashboard

_A Visual Analytics & Machine Learning System for Formula 1 Insights_

## 🏎️ Overview

The Motorsport Telemetry Dashboard is an end-to-end visual analytics and predictive modeling platform built using **FastF1**, **Python**, and **Dash** to extract, analyze, and visualize real Formula 1 telemetry data.

The system provides a suite of analytical tools including:

- Lap time comparison and prediction
- Driver racing line visualization
- Overtake prediction
- Tire degradation modeling and strategy optimization
- Pit stop efficiency analysis
- Race pace evolution forecasting

This dashboard transforms raw telemetry data into actionable insights for teams, engineers, and F1 enthusiasts.

---

## 📂 Features

### **1. Lap Time Comparison & Prediction**

- Retrieves lap-by-lap timing data using FastF1
- Removes outliers (pit stops, yellow flags) using **Isolation Forest**
- Predicts future lap times using sequential **XGBoost regression**
- Visualizes average lap times and predicted vs. actual performance

![Lap Time Prediction](./Images/Laptimecomp.png)

### **2. Driver Line Comparison**

- Plots complete racing trajectories using car telemetry (X,Y,Z)
- Animates full laps for two drivers
- Highlights differences in driving styles and car aerodynamics

![DriverLine](./Images/Driverline.png)
![Timediffanimation](./Images/AnimatedTimeComp.png)

### **3. Overtake Prediction**

- Predicts overtaking opportunities using speed and distance deltas
- Highlights high-probability overtaking zones on the track
- Displays lap-by-lap overtake likelihood

![OvertakePred](./Images/Overtakepred.png)
![Lapview](./Images/overlap.png)

### **4. Tire Strategy Optimization**

- Trains an XGBoost model on 2021–2024 historic data
- One-hot encodes tire compounds for accurate degradation modeling
- Simulates all possible strategy combinations
- Identifies the optimal race strategy with lowest predicted race time

![TimeStratModel](./Images/TireStratModel.png)

### **5. Pit Stop Efficiency Analysis**

- Evaluates undercut vs. overcut effectiveness
- Visualizes how pit timing impacts race position
- Allows driver-by-driver exploration

![PitStop Efficiency](./Images/Pitstopefficiency.png)

### **6. Race Pace Evolution**

- Visualizes lap time and sector improvements over the race
- Shows fuel-burn impact and pace evolution
- Includes sector-wise distribution graphs

![RacePaceEvo](./Images/laptime.png)

---

## 📦 Tech Stack

**Languages & Libraries**

- Python
- Pandas, NumPy
- Matplotlib, Plotly Dash
- FastF1
- Scikit-learn (Isolation Forest)
- XGBoost

---
