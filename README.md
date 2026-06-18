# react-2
Mana, barcha talablaringizga (Controlled select, Open-Meteo bepul API, 5 kunlik prognoz, Refresh pattern, AbortController va chiroyli dizayn) javob beradigan to'liq Ob-havo ilovasi (WeatherApp.js).

Ob-havo kodlarini aniqlash (Emoji uchun)
Open-Meteo API ob-havo holatini WMO Weather interpretation codes (WW) orqali raqamlarda qaytaradi. Quyidagi kodda ushbu raqamlarni emojilarga o'giruvchi yordamchi funksiya ham kiritilgan.

WeatherApp.js kodi
JavaScript
import React, { useState, useEffect } from 'react';
import './WeatherApp.css';

// 1. 4 ta shahar koordinatalari (Lat/Lon) bilan
const CITIES = [
  { id: 'tashkent', name: 'Toshkent', lat: 41.2646, lon: 69.2163 },
  { id: 'samarkand', name: 'Samarqand', lat: 39.6542, lon: 66.9597 },
  { id: 'london', name: 'London', lat: 51.5085, lon: -0.1257 },
  { id: 'tokyo', name: 'Tokio', lat: 35.6895, lon: 139.6917 }
];

// WMO kodlarini emojilarga o'girish funksiyasi
const getWeatherEmoji = (code) => {
  if (code === 0) return '☀️'; // Musaffo
  if (code >= 1 && code <= 3) return '🌤️'; // Qisman bulutli
  if (code >= 45 && code <= 48) return '🌫️'; // Tuman
  if (code >= 51 && code <= 67) return '🌧️'; // Yomon yomg'ir
  if (code >= 71 && code <= 77) return '❄️'; // Qor
  if (code >= 80 && code <= 82) return '🌦️'; // Jala yomg'ir
  if (code >= 95 && code <= 99) return '⛈️'; // Momaqaldiroq
  return '☁️'; // Bulutli
};

export default function WeatherApp() {
  // State'lar
  const [selectedCityId, setSelectedCityId] = useState('tashkent');
  const [refreshCount, setRefreshCount] = useState(0); // Refresh tugmasi uchun pattern
  
  const [weatherData, setWeatherData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Tanlangan shahar obyektini topish
  const currentCity = CITIES.find(c => c.id === selectedCityId);

  // 2. Ma'lumotlarni Fetch qilish (Open-Meteo API)
  useEffect(() => {
    // AbortController orqali Race Condition oldini olish
    const controller = new AbortController();
    const signal = controller.signal;

    setLoading(true);
    setError(null);

    const url = `https://api.open-meteo.com/v1/forecast?latitude=${currentCity.lat}&longitude=${currentCity.lon}&current_weather=true&daily=temperature_2m_max,temperature_2m_min,weathercode&timezone=auto`;

    fetch(url, { signal })
      .then((res) => {
        if (!res.ok) throw new Error("Ob-havo ma'lumotlarini yuklashda xatolik yuz berdi");
        return res.json();
      })
      .then((data) => {
        setWeatherData(data);
        setLoading(false);
      })
      .catch((err) => {
        if (err.name === 'AbortError') {
          console.log("Eski so'rov bekor qilindi");
        } else {
          setError(err.message);
          setLoading(false);
        }
      });

    // Cleanup: Shahar o'zgarsa yoki Refresh bosilsa eski fetch bekor bo'ladi
    return () => controller.abort();
  }, [selectedCityId, refreshCount]); // Qaramliklar: shahar o'zgarganda yoki refreshCount ortganda ishlaydi

  // Refresh tugmasi bosilganda state'ni bittaga oshirish patterni
  const handleRefresh = () => {
    setRefreshCount(prev => prev + 1);
  };

  return (
    <div className="weather-container">
      <h2>🌦️ Ob-havo Ma'lumotlari</h2>

      {/* Shahar tanlash (Controlled Select) */}
      <div className="controls">
        <select 
          value={selectedCityId} 
          onChange={(e) => setSelectedCityId(e.target.value)}
          className="city-select"
        >
          {CITIES.map(city => (
            <option key={city.id} value={city.id}>{city.name}</option>
          ))}
        </select>

        <button onClick={handleRefresh} className="refresh-btn">
          🔄 Yangilash
        </button>
      </div>

      {/* 3 ta holat (Loading / Error / Data) */}
      {loading && <div className="status-msg info">⏳ Ma'lumotlar yuklanmoqda...</div>}
      
      {error && <div className="status-msg error">❌ Xatolik: {error}</div>}

      {!loading && !error && weatherData && (
        <div className="weather-card">
          {/* Joriy ob-havo */}
          <div className="current-weather">
            <h3>{currentCity.name}</h3>
            <div className="weather-main">
              <span className="weather-emoji">
                {getWeatherEmoji(weatherData.current_weather.weathercode)}
              </span>
              <span className="temperature">
                {Math.round(weatherData.current_weather.temperature)}°C
              </span>
            </div>
            <p className="wind-speed">💨 Shamol tezligi: {weatherData.current_weather.windspeed} km/s</p>
          </div>

          <hr className="divider" />

          {/* 5 kunlik prognoz */}
          <div className="forecast-section">
            <h4>5 Kunlik Prognoz</h4>
            <div className="forecast-list">
              {weatherData.daily.time.slice(0, 5).map((date, index) => (
                <div key={date} className="forecast-item">
                  <span className="forecast-date">
                    {new Date(date).toLocaleDateString('uz-UZ', { weekday: 'short', day: 'numeric' })}
                  </span>
                  <span className="forecast-emoji">
                    {getWeatherEmoji(weatherData.daily.weathercode[index])}
                  </span>
                  <span className="forecast-temp">
                    🔥 {Math.round(weatherData.daily.temperature_2m_max[index])}° / ❄️ {Math.round(weatherData.daily.temperature_2m_min[index])}°
                  </span>
                </div>
              ))}
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
WeatherApp.css kodi
CSS
body {
  background: linear-gradient(135deg, #e0f2fe 0%, #f0fdf4 100%);
  font-family: 'Segoe UI', system-ui, sans-serif;
  margin: 0;
  padding: 20px;
  display: flex;
  justify-content: center;
}

.weather-container {
  max-width: 450px;
  width: 100%;
  margin-top: 30px;
}

h2 {
  text-align: center;
  color: #1e293b;
  margin-bottom: 20px;
}

/* Boshqaruv elementlari */
.controls {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.city-select {
  flex: 1;
  padding: 12px;
  border-radius: 8px;
  border: 1px solid #cbd5e1;
  font-size: 1rem;
  background: white;
  outline: none;
  cursor: pointer;
  box-shadow: 0 2px 4px rgba(0,0,0,0.02);
}

.refresh-btn {
  padding: 12px 16px;
  background-color: #0ea5e9;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.refresh-btn:hover {
  background-color: #0284c7;
}

/* Status xabarlari */
.status-msg {
  text-align: center;
  padding: 20px;
  border-radius: 12px;
  font-weight: 600;
}
.status-msg.info { background: #e0f2fe; color: #0369a1; }
.status-msg.error { background: #fee2e2; color: #b91c1c; }

/* Ob-havo Kartochkasi */
.weather-card {
  background: white;
  border-radius: 16px;
  padding: 25px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
  border: 1px solid #f1f5f9;
}

.current-weather {
  text-align: center;
}

.current-weather h3 {
  margin: 0 0 10px 0;
  font-size: 1.6rem;
  color: #0f172a;
}

.weather-main {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  margin-bottom: 10px;
}

.weather-emoji {
  font-size: 3.5rem;
}

.temperature {
  font-size: 3rem;
  font-weight: 800;
  color: #0f172a;
}

.wind-speed {
  margin: 0;
  color: #64748b;
  font-size: 0.95rem;
}

.divider {
  border: 0;
  height: 1px;
  background: #e2e8f0;
  margin: 20px 0;
}

/* Prognoz Bo'limi */
.forecast-section h4 {
  margin: 0 0 15px 0;
  color: #334155;
  font-size: 1.1rem;
}

.forecast-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.forecast-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 14px;
  background: #f8fafc;
  border-radius: 8px;
  border: 1px solid #f1f5f9;
}

.forecast-date {
  font-weight: 500;
  color: #475569;
  width: 30%;
}

.forecast-emoji {
  font-size: 1.3rem;
  width: 15%;
  text-align: center;
}

.forecast-temp {
  font-size: 0.9rem;
  color: #334155;
  width: 55%;
  text-align: right;
  font-variant-numeric: tabular-nums;
}
Amaldagi muhim texnikalar:
Incrementing State Pattern (Refresh): refreshCount nomli state ochilgan. "Yangilash" tugmasi bosilganda u shunchaki qiymatni bittaga oshiradi (prev => prev + 1). useEffect deps qismiga refreshCount qo'yilgani sababli, qiymat o'zgarishi bilanoq ob-havo qaytadan fetch qilinadi.

Race Condition Himoyasi: AbortController orqali shahar tez almashtirilganda yoki refresh ketma-ket bosilganda tarmoqdagi ortiqcha so'rovlar avtomatik tarzda bekor qilinadi.

5 kunlik prognoz: API ma'lumotlaridan .slice(0, 5) yordamida dastlabki 5 kun kesib olinadi va .map() yordamida har bir kunga unikal key={date} berilgan holda render qilinadi.
