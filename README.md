# House-Price-Prediction-Using-Linear-Regression
This project predicts house prices (in lakhs) using Linear Regression in Python (Scikit-learn). It covers data cleaning, EDA (histograms, scatter plots, heatmaps), feature selection, 80/20 train-test evaluation (MAE, MSE, RMSE, R²), and an interactive price predictor based on area, rooms, age, and city distance.
1. Objective
To analyze key housing features and build a Linear Regression model that accurately estimates house prices (in lakhs) based on property size, room count, age, and proximity to the city.

2. Dataset & Preprocessing

Dataset Size: 120 records, 6 columns (Area_sqft, Bedrooms, Bathrooms, Age_years, Distance_to_city_km, Price_lakhs).
Target Variable: Price_lakhs.
Cleaning: Checked for missing values, duplicate rows, and invalid/negative entries, and exported the verified dataset as cleaned_houses.csv.

3. Key Insights (5+ Findings)

Area is the strongest price driver: Area_sqft shows the strongest positive relationship with Price_lakhs—larger houses consistently command higher prices.
Room count scales with price: Bedrooms and Bathrooms are positively correlated with Price_lakhs, largely because larger homes naturally include more rooms.
Distance reduces property value: Distance_to_city_km has a negative relationship with Price_lakhs—houses closer to the city center tend to be more expensive than similar-sized houses farther away.
Property age has a mild negative effect: Older homes (Age_years) generally sell for slightly less than newer properties with comparable area and location.
Price range & distribution: House prices in the dataset span from 18.00 lakhs to 121.95 lakhs, with a cluster of properties in the mid-range (40–90 lakhs) and a few minimum-floor listings at 18.00 lakhs.
Linearity suitability: Because the relationships between size/location and price are largely linear, LinearRegression provides an interpretable baseline model.

4. Model Evaluation (80% Train / 20% Test Split)
(Fill in the exact values printed by your Part 6 Colab cell:)

Mean Absolute Error (MAE): [insert value] lakhs
Mean Squared Error (MSE): [insert value]
Root Mean Squared Error (RMSE): [insert value] lakhs
R² Score: [insert value]

5. Conclusion
The Linear Regression model effectively captures how area, room count, age, and distance to the city influence house prices, enabling quick, user-driven price estimation in lakhs.
