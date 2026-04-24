# AI-Based Earthquake Analysis & Prediction System

## Overview

This project focuses on analyzing earthquake data and predicting earthquake magnitude using machine learning techniques. The goal is to understand patterns in seismic activity and explore how AI can assist in disaster management.

## Dataset

* Earthquake dataset (1995–2023)
* Features used:

  * Year
  * CDI (Community Determined Intensity)
  * MMI (Modified Mercalli Intensity)
  * Tsunami indicator

## Model Used

* Linear Regression
* Random Forest Regressor

## Results

* Linear Regression Error: ~0.30
* Random Forest Error: ~0.33

## Key Insights

* Year was found to be the most important factor in predicting earthquake magnitude
* CDI and MMI also showed significant influence
* Tsunami had minimal impact on prediction

## Real-World Application

This project can contribute to improving early warning systems in earthquake-prone regions like Japan. By identifying patterns and key influencing factors, such systems can help reduce damage and improve disaster preparedness.

## Future Improvements

* Use real-time seismic data
* Apply deep learning models
* Integrate with alert systems
* Focus specifically on Japan region data

## Visualization

![Earthquake Graph](images/graph.png)

## Key Learning

- Understood real-world data handling  
- Built and compared ML models  
- Extracted meaningful insights from data  
- Connected AI with real-world disaster problems

## Tsunami Prediction Extension

The model was extended to classify whether an earthquake could generate a tsunami. This enhances the system’s real-world application in disaster management.

## Author
Avi
