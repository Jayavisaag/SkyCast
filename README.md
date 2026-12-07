# 🌤️ SkyCast — Live Weather & AI Assistant

SkyCast is a single-file, zero-dependency live weather web application powered by [Open-Meteo](https://open-meteo.com/) and an optional local AI assistant running via [Ollama](https://ollama.com/).

## ✨ Features

- **Live Weather & Forecasts:** Current conditions (temperature, feels like, humidity, wind speed/direction, pressure, UV index, rain chance), a **24-hour forecast** with an SVG temperature sparkline, and a **7-day outlook**.
- **SkyScore (0–100):** An outdoor comfort score calculated from feels-like temperature, rain probability, wind, UV index, air quality, and severe weather.
- **Smart Daily Advice:** Practical suggestions on what to wear, whether to carry an umbrella, sunscreen needs, and outdoor activity conditions.
- **Air Quality & Daylight Tracking:** Real-time US AQI, PM2.5, and PM10 readings alongside sunrise/sunset times and a live daylight progress bar.
- **Dynamic Themes & Weather FX:** Adaptive background gradients and HTML5 Canvas particle animations (rain, snow, and twinkling night stars) that respect `prefers-reduced-motion`.
- **Search, Geolocation & Favorites:** Autocomplete city search with keyboard navigation, one-click browser geolocation, saved city chips, and persistent `°C` / `°F` preferences via `localStorage`.
- **Auto-Refresh:** Automatically refreshes weather data every 10 minutes.
- **🤖 SkyCast AI Assistant:** A slide-out AI chat panel powered by a local Ollama model (`SkyCast:4b`) that streams answers grounded in live Open-Meteo data. It can extract city names from your questions, fetch their live weather on the fly, compare locations, and update the main dashboard automatically.

## 🚀 Getting Started

### 1. Run the Weather App
No build step, backend, or API key is required for the weather features.

1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo>.git
   cd <your-repo>
