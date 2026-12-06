# Is It Worth It? Calculator

A web app that tells you whether driving farther for a better price is actually worth the trip.

![Is It Worth It calculator showing the route map and cost breakdown](https://github.com/user-attachments/assets/a0de18ee-5698-43d1-9e12-e31fdac71cdf)

## The Problem

A deal at a store across town can look great until you count the gas and the time spent in traffic. This calculator does that math for you, so you know when to go and when to stay home.

## Features

- **Real-time traffic.** Uses the Google Maps API to get your actual driving time based on current traffic.
- **Fuel cost.** Calculates your gas spending from your car's MPG and the current gas price.
- **Time as money.** Optionally counts your hourly wage as an opportunity cost.
- **Interactive map.** Shows the exact route you would take.
- **Clear verdict.** Displays "Worth It" or "Stay Home" based on your total expenses compared to your savings.

## Tech Stack

- **Streamlit** for the interactive web interface
- **Google Maps APIs** (Distance Matrix, Geocoding, and Maps Embed) for routing and location data
- **Pandas** for the cost breakdown table
- **Python** as the main language

## Getting Started

### Prerequisites

- Python 3.10 or newer
- A Google Maps API key with the Distance Matrix, Geocoding, and Maps Embed APIs enabled ([setup guide](https://developers.google.com/maps/get-started))

### Installation

```bash
git clone https://github.com/mOber04/is-it-worth-it.git
cd is-it-worth-it
pip install -r requirements.txt
```

### Configuration

Create a file at `.streamlit/secrets.toml` and add your API key.

```toml
GOOGLE_MAPS_API_KEY = "your_google_maps_key"
```

### Run the App

```bash
streamlit run app.py
```

Streamlit will open the app in your browser, usually at http://localhost:8501.

## How to Use It

1. Enter your car's MPG and the current gas price.
2. Optionally toggle on your hourly wage to count your time as an expense.
3. Enter your starting address and your destination.
4. Enter how much you expect to save at the destination.
5. Click Calculate to see the map, the cost breakdown, and the final verdict.

## Testing

This project does not have automated tests yet. To check it manually, enter two nearby addresses with a small expected savings and confirm the app returns "Stay Home". Then raise the savings and confirm the verdict changes to "Worth It".
