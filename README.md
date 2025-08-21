# Flight-Price-Prediction
Flight ticket prices vary dynamically based on several factors like airline, source, destination, departure time, duration, and number of stops. Predicting these prices helps travelers make informed decisions and assists businesses in dynamic pricing strategies.


#  Objective
Given flight-related input features such as airline, source, destination, departure/arrival time, duration, and number of stops, the model predicts the price of the flight.
The goal is to help users get an estimated flight price in advance, enabling better travel planning and cost optimization.


# Input

- The following inputs are used:
- Airline (e.g., IndiGo, Air India, SpiceJet)
- Date of Journey
- Source City (e.g., Delhi, Mumbai, Kolkata)
- Destination City
- Departure Time (hour/minute)
- Arrival Time
- Duration of Journey (in hours/minutes)
- Number of Stops (non-stop, 1 stop, 2 stops, etc.)


# Output

- The model provides:
- Predicted Flight Price (numeric value in INR)
- Results displayed in a user-friendly message via the Streamlit app

# Project Structure
├── Travell Domain Project.ipynb   # Jupyter Notebook with data cleaning, EDA & model building
├── app.py                         # Streamlit frontend for deployment
├── flight_price.csv               # Dataset
├── random_forest_regressor.pkl    # Trained ML model
└── README.md 

# Dataset

The dataset contains flight details such as:
- Airline
- Date of Journey
- Source and Destination
- Route
- Departure and Arrival times
- Duration
- Total Stops
- Flight Price (Target variable)
This dataset was sourced from Kaggle’s Flight Price Prediction dataset.
