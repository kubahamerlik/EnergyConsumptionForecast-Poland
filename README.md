# EnergyConsumptionForecast-Poland

## Project Overview
This project delivers daily electricity consumption forecasting for Poland using advanced machine learning techniques and extensive feature engineering. The system automatically detects the forecast range and employs a Gradient Boosting Regressor model for accurate time series prediction. It includes comprehensive feature creation capturing seasonal, climatological, and autoregressive factors, with robust chronological validation. The solution emphasizes automation and scalability, making it suitable for real-world applications in energy demand forecasting.

## Features
- Automatic detection of forecasting horizons  
- Engineering of 100+ features including calendar, climatic, seasonal, and lag-based features  
- Use of Gradient Boosting Regressor optimized for sequential time series data  
- Chronological train-validation split ensuring no data leakage  
- Monthly aggregated consumption calculations  
- Exportable results for reporting and further analysis

## Technologies
- Python 3  
- pandas, numpy for data manipulation  
- scikit-learn for machine learning modeling  
- holidays for automatic public holiday detection in Poland  
- statsmodels for time series decomposition  

## Usage
1. Clone this repository  
2. Prepare your daily electricity consumption data in CSV or Excel format  
3. Adjust the data path in the Jupyter notebook  
4. Run the notebook cells sequentially to train, validate, and generate forecasts  
5. Review the results and export as Excel files if needed

## Notes
- This repository does not include the original confidential data. Replace it with your own dataset formatted similarly.  
- Detailed code comments are provided to facilitate understanding and adaptation.

## Author
Jakub Hamerlik

## License
MIT License
