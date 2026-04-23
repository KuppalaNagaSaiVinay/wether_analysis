# 🌦️ India Weather Analytics Dashboard

A Power BI weather analytics project that collects and visualizes real-time and forecasted weather data for major Indian cities using the [WeatherAPI](https://www.weatherapi.com/).

---

## 📊 Project Overview

This project fetches live weather data via the WeatherAPI and stores it in structured Excel files, which are then loaded into a Power BI dashboard (`wether_project.pbix`) for interactive visualization and analysis.

### Cities Covered
Jaipur, Lucknow, Ajmer, Hyderabad, Bangalore, Kolkata, Mumbai, Kochi, Pune, Chennai, New Delhi, Surat, Bhopal

---

## 📁 File Structure

```
weather-project/
│
├── Current.xlsx          # Real-time current weather conditions per city
├── Forcast_Day.xlsx      # 7-day daily weather forecast per city
├── Forcast_Hour.xlsx     # Hourly weather forecast per city
├── MasterReport.xlsx     # Combined master dataset (current + forecast)
├── wether_project.pbix   # Power BI dashboard file
├── requirements.txt      # Python dependencies
└── README.md
```

---

## 📋 Data Fields

### Current Weather (`Current.xlsx`)
- Location details: city, region, country, lat/lon, timezone
- Temperature (°C and °F), feels like, heat index, wind chill, dew point
- Wind speed, direction, gusts
- Precipitation, humidity, cloud cover, visibility, UV index, pressure
- Air quality: CO, NO₂, O₃, SO₂, PM2.5, PM10, US EPA Index, GB DEFRA Index

### Daily Forecast (`Forcast_Day.xlsx`)
- Max/min/avg temperature, max wind speed, total precipitation
- Rain/snow probability, average humidity and visibility
- Astronomy data: sunrise, sunset, moonrise, moonset, moon phase

### Hourly Forecast (`Forcast_Hour.xlsx`)
- Hour-by-hour temperature, wind, precipitation, visibility
- Rain/snow probability per hour
- Air quality metrics per hour

### Master Report (`MasterReport.xlsx`)
- Combined dataset merging current conditions with forecast data
- Used as the primary data source for the Power BI dashboard

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Power BI Desktop (to open `.pbix` file)
- A free [WeatherAPI](https://www.weatherapi.com/) API key

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/weather-project.git
   cd weather-project
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Add your WeatherAPI key to your environment:
   ```bash
   export WEATHER_API_KEY="your_api_key_here"
   ```

4. Run the data collection script to refresh the Excel files:
   ```bash
   python fetch_weather.py
   ```

5. Open `wether_project.pbix` in Power BI Desktop and refresh the data source.

---

## 📈 Dashboard Features

- **Current Conditions** — Live temperature, AQI, wind, and humidity for all cities
- **7-Day Forecast** — Daily high/low temperatures and rain probability trends
- **Hourly Breakdown** — Detailed hour-by-hour weather for the day
- **Air Quality Monitor** — City-wise AQI status with US EPA index classification
- **City Comparison** — Side-by-side weather metrics across all 13 cities

---

## 🔌 Data Source

Data is sourced from [WeatherAPI.com](https://www.weatherapi.com/), which provides:
- Current weather conditions
- Up to 14-day forecasts
- Historical weather data
- Real-time air quality data

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Data fetching & transformation |
| WeatherAPI | Weather data source |
| Pandas | Data processing |
| OpenPyXL | Excel file generation |
| Requests | HTTP API calls |
| Power BI Desktop | Data visualization |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙋 Author

Made with ☀️ and 🌧️ — feel free to fork and extend with more cities or metrics!
