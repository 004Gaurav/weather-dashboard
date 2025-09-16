# 🌦️ Weather & Air Quality Dashboard (Power BI)

## 📌 Project Overview
This interactive Power BI dashboard provides real-time **weather forecasts** and **air quality insights**.  
It is designed to help users quickly understand temperature trends, air quality index (AQI), and daily weather conditions in a visually appealing way.

---

## 🎯 Features
- 🌡️ **Weather Forecast** (temperature, condition, humidity, wind speed, etc.)
- 🗓️ **Day-wise breakdown** with custom date formatting
- 🟢🔴 **Air Quality Index (AQI)** with:
  - Color-coded categories (Good, Moderate, Unhealthy, etc.)
  - Dynamic health suggestions
- 📊 **Interactive charts** for trend analysis
- 🌍 **City-wise weather comparison**

---

## 🖼️ Dashboard Preview
### Screenshot
![Dashboard Screenshot](data/ss.png)

### GIF Demo
![Dashboard Demo](data/Gif.gif)

---

## 🛠️ Tech Stack
- **Tool:** Power BI  
- **Data Sources:** Weather & Air Quality API  
- **Languages (for DAX):**  
  - `FORMAT()` for custom date (Day_Name)  
  - `SWITCH()` for AQI categories & suggestions  
  - `VAR` for dynamic calculations  

---

## 📊 AQI Color Coding
| AQI Range | Status                        | Color   |
|-----------|-------------------------------|---------|
| 0 – 50    | Good                          | 🟢 Green |
| 51 – 100  | Moderate                      | 🟡 Yellow |
| 101 – 150 | Unhealthy (Sensitive Groups)  | 🟠 Orange |
| 151 – 200 | Unhealthy                     | 🔴 Red |
| 201 – 300 | Very Unhealthy                | 🟣 Purple |
| 301+      | Hazardous                     | 🟤 Dark Maroon |

---

## 🚀 How to Use
1. Clone the repository:
   ```bash
   git clone https://github.com/004Gaurav/weather-dashboard.git
