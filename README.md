# Football Betting Markets Predictive Model

Predictive model for **English Premier League (EPL) match outcomes**, focusing on estimating probabilities of match events and evaluating potential betting strategies using concepts from game theory and bankroll management.

---

## Overview

The system can be conceptually broken down into several components:

1. **Match Outcome Prediction**  
   - Estimates the **true probability** of match outcomes (win, draw, loss) using historical data.  
   - Model performance is evaluated with **log loss** on unseen test data.

2. **Competitor Estimates**  
   - Tracks bookmaker odds or competitor predictions to evaluate their expected accuracy.  
   - Competitor prediction quality is measured using **log loss**.

3. **Edge Calculation**  
   - The **edge** is defined as the difference between the model’s expected error and the competitor’s expected error:

   ```math
   \text{Edge} = \text{Competitor Expected Error} - \text{Model Expected Error}


## Bet Allocation

- Uses the **Fractional Kelly Criterion** to allocate budget based on the calculated edge, balancing risk and expected return.

---

## Methodology

- **Data Collection**: Gathered historical EPL match results using APIs and web scraping.  
- **Feature Engineering**: Identified variables most predictive of match outcomes.  
- **Modeling**: Applied statistical models (e.g., logistic regression, Poisson models) to estimate outcome probabilities.  
- **Evaluation**: Measured model accuracy and probability calibration using log loss on unseen data.  
- **Simulation**: Applied edge-based betting strategies and fractional Kelly allocation to evaluate potential returns.

---

## Usage

1. **Data Preparation**  
   - Collect historical match data and preprocess features for modelling.

2. **Model Training**  
   - Fit predictive models on training data using selected features.

3. **Evaluation**  
   - Assess prediction quality with log loss on test data.

4. **Edge & Betting Simulation**  
   - Calculate the edge against competitor estimates.  
   - Simulate budget allocation using the Fractional Kelly Criterion.

---

## Tools & Libraries

- Python 3.x  
- pandas, NumPy  
- scikit-learn for modelling and evaluation  
- Matplotlib / Seaborn (optional for data visualisation)
