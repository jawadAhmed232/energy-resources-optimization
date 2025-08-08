# Hybrid Machine Learning & Rule-Based Energy Optimization for Telecom Sites

## Overview
This project develops a hybrid machine learning and rule-based optimization system to reduce operational costs, improve reliability, and minimize carbon footprint in powering telecommunication sites.  
The approach combines:
- **Load forecasting** using regression models (Random Forest, XGBoost, LightGBM)
- **Rule-based dispatch** to prioritize renewable energy and avoid peak grid costs

## Objectives
- Minimize operational energy costs  
- Maximize solar usage  
- Extend battery life through controlled usage  
- Ensure reliable power supply with zero downtime  

## Dataset
The dataset (`ML Case Study Data.csv`) contains 16,800 hourly observations from multiple sites, including:
- Energy demand (`Load_kWh`)
- Solar generation, grid usage, battery level, generator fuel
- Grid cost
- Weather conditions

## Methodology
1. **Data Preprocessing & Feature Engineering**  
   - Time-based features (hour, day, month)  
   - Lag features and rolling statistics  
   - Ratio features (e.g., Solar-to-Load ratio)
2. **Model Training**  
   - Tested Random Forest, XGBoost, LightGBM  
   - Selected LightGBM for best accuracy and speed
3. **Rule-Based Dispatch**  
   - Prioritize solar  
   - Avoid grid during peak hours  
   - Use battery strategically to preserve life  
   - Use generator only when necessary

## Results
- **43.5%** reduction in total energy cost compared to grid-only  
- **0 kWh** unmet demand (100% reliability)  
- Lower CO₂ emissions from reduced generator usage  

