# react-2
Mana, siz aytgan barcha useEffect va hayotiy sikl (lifecycle) qoidalariga amal qilgan holda tayyorlangan, to'liq va optimal React ilovasi. Kod ichida har bir effektning ishga tushishi va tozalanishi (cleanup) console.log orqali ko'rsatilgan.

EffectsApp.js kodi
JavaScript
import React, { useState, useEffect } from 'react';
import './EffectsApp.css';

export default function EffectsApp() {
  // --- 1. State'lar ---
  const [selectedProfileId, setSelectedProfileId] = useState(1);
  const [theme, setTheme] = useState(() => {
    // LocalStorage'dan temani birinchi marta o'qib olish
    return localStorage.getItem('app-theme') || 'light';
  });

  // --- 2. LocalStorage'da Tema saqlash Effekti ---
  useEffect(() => {
    console.log(`%c[Theme Effect] Tema o'zgardi: ${theme}`, 'color: #ca8a04');
    localStorage.setItem('app-theme', theme);
    document.body.className = theme; // Butun sahna klassini o'zgartirish
  }, [theme]);

  return (
    <div className={`effects-container ${theme}`}>
      <div className="header">
        <h1>React useEffect Amaliyoti</h1>
        <button 
          className="theme-toggle-btn" 
          onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
        >
          Tema: {theme === 'light' ? '☀️ Light' : '🌙 Dark'}
        </button>
      </div>

      <div className="grid-layout">
        {/* Soat va Oyna o'lchami */}
        <div className="card">
          <Soat />
        </div>
        <div className="card">
          <OynaOlchami />
        </div>

        {/* Onlayn foydalanuvchilar (Polling) */}
        <div className="card col-span-2">
          <OnlaynUserlar />
        </div>

        {/* Profil yuklash (Dynamic Fetch + AbortController) */}
        <div className="card col-span-2 profile-section">
          <h2>Profil Ma'lumotlari (Race Condition Yechimi)</h2>
          <div className="profile-actions">
            <button onClick={() => setSelectedProfileId(1)} className={selectedProfileId === 1 ? 'active' : ''}>User 1</button>
            <button onClick={() => setSelectedProfileId(2)} className={selectedProfileId === 2 ? 'active' : ''}>User 2</button>
            <button onClick={() => setSelectedProfileId(3)} className={selectedProfileId === 3 ? 'active' : ''}>User 3</button>
          </div>
          <Profil id={selectedProfileId} />
        </div>
      </div>
    </div>
  );
}

// ==========================================
// KICHIK KOMPONENTLAR
// ==========================================

// --- A. Soat Komponenti (setInterval + cleanup) ---
function Soat() {
  const [vaqt, setVaqt] = useState(new Date().toLocaleTimeString());

  useEffect(() => {
    console.log("%c[Soat Effect] Taymer ishga tushdi", "color: #0ea5e9");
    
    const intervalId = setInterval(() => {
      setVaqt(new Date().toLocaleTimeString());
    }, 1000);

    // Cleanup funksiyasi - xotirani tozalash uchun shart!
    return () => {
      console.log("%c[Soat Cleanup] Taymer o'chirildi", "color: #ef4444");
      clearInterval(intervalId);
    };
  }, []);

  return (
    <div>
      <h3>Jonli Soat</h3>
      <p className="clock-text">🕒 {vaqt}</p>
    </div>
  );
}

// --- B. OynaOlchami Komponenti (resize listener + cleanup) ---
function OynaOlchami() {
  const [olcham, setOlcham] = useState({
    width: window.innerWidth,
    height: window.innerHeight
  });

  useEffect(() => {
    console.log("%c[Resize Effect] Listener qo'shildi", "color: #10b981");

    const handleResize = () => {
      setOlcham({
        width: window.innerWidth,
        height: window.innerHeight
      });
    };

    window.addEventListener('resize', handleResize);

    // Cleanup funksiyasi
    return () => {
      console.log("%c[Resize Cleanup] Listener olib tashlandi", "color: #ef4444");
      window.removeEventListener('resize', handleResize);
    };
  }, []);

  return (
    <div>
      <h3>Oyna O'lchami</h3>
      <p className="size-text">📐 {olcham.width}px x {olcham.height}px</p>
    </div>
  );
}

// --- C. OnlaynUserlar Komponenti (Polling - har 5 sekundda fetch) ---
function OnlaynUserlar() {
  const [count, setCount] = useState(12); // Boshlang'ich onlayn odamlar soni

  useEffect(() => {
    console.log("%c[Polling Effect] Polling boshlandi (5s)", "color: #8b5cf6");

    const pollUsers = () => {
      // Haqiqiy API bo'lmagani uchun simulyatsiya qilamiz
      console.log("[Fetch] Onlayn foydalanuvchilar soni yangilanmoqda...");
      setCount(Math.floor(Math.random() * 20) + 10);
    };

    const intervalId = setInterval(pollUsers, 5000);

    return () => {
      console.log("%c[Polling Cleanup] Polling to'xtatildi", "color: #ef4444");
      clearInterval(intervalId);
    };
  }, []);

  return (
    <div>
      <h3>Onlayn Foydalanuvchilar (Polling)</h3>
      <p className="users-text">🟢 Hozir saytda: <strong>{count} ta foydalanuvchi</strong></p>
      <small style={{ color: '#888' }}>Har 5 sekundda yangilanadi (Console'ga qarang)</small>
    </div>
  );
}

// --- D. Profil Komponenti (ID bo'yicha fetch + AbortController) ---
function Profil({ id }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // AbortController yordamida Race Condition oldini olish
    const controller = new AbortController();
    const signal = controller.signal;

    console.log(`%c[Profil Effect] Fetch boshlandi. ID: ${id}`, "color: #ec4899");
    
    setLoading(true);
    setError(null);

    // JSONPlaceholder bepul API'sidan foydalanamiz
    fetch(`https://jsonplaceholder.typicode.com/users/${id}`, { signal })
      .then((res) => {
        if (!res.ok) throw new Error("Ma'lumot topilmadi");
        return res.json();
      })
      .then((user) => {
        console.log(`%c[Profil Fetch Success] ID uchun ma'lumot keldi: ${id}`, "color: #22c55e");
        setData(user);
        setLoading(false);
      })
      .catch((err) => {
        if (err.name === 'AbortError') {
          console.log(`%c[Profil Abort] Eski so'rov bekor qilindi. ID: ${id}`, "color: #f97316");
        } else {
          setError(err.message);
          setLoading(false);
        }
      });

    // Cleanup: Agar ID tez o'zgarib ketsa, eski so'rovni bekor qilamiz
    return () => {
      console.log(`%c[Profil Cleanup] Abort chaqirildi. ID: ${id}`, "color: #ef4444");
      controller.abort();
    };
  }, [id]); // ID o'zgarganda effekt qayta ishlaydi

  // --- Early Return Pattern (3 ta holat) ---
  if (loading) return <div className="p-status loading">⏳ Profil yuklanmoqda...</div>;
  if (error) return <div className="p-status error">❌ Xatolik: {error}</div>;

  return (
    <div className="profile-card">
      <h4>👤 {data.name}</h4>
      <p>📧 Email: {data.email}</p>
      <p>🏢 Kompaniya: {data.company?.name}</p>
      <p>📍 Shahar: {data.address?.city}</p>
    </div>
  );
}
EffectsApp.css kodi
CSS
:root {
  --bg-color: #f8fafc;
  --card-bg: #ffffff;
  --text-color: #1e293b;
  --border-color: #e2e8f0;
}

body.dark {
  --bg-color: #0f172a;
  --card-bg: #1e293b;
  --text-color: #f8fafc;
  --border-color: #334155;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
  font-family: 'Segoe UI', system-ui, sans-serif;
  margin: 0;
  transition: background 0.3s, color 0.3s;
}

.effects-container {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.theme-toggle-btn {
  padding: 10px 16px;
  border-radius: 8px;
  border: 1px solid var(--border-color);
  background: var(--card-bg);
  color: var(--text-color);
  cursor: pointer;
  font-weight: 600;
}

/* Grid dizayn */
.grid-layout {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

.card {
  background: var(--card-bg);
  border: 1px solid var(--border-color);
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.col-span-2 {
  grid-column: span 2;
}

/* Matn stillari */
.clock-text { font-size: 1.5rem; font-weight: bold; color: #0ea5e9; margin: 5px 0; }
.size-text { font-size: 1.3rem; font-weight: bold; color: #10b981; margin: 5px 0; }
.users-text { font-size: 1.1rem; margin: 10px 0; }

/* Profil Bo'limi */
.profile-actions {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.profile-actions button {
  padding: 8px 16px;
  border: 1px solid var(--border-color);
  background: var(--card-bg);
  color: var(--text-color);
  border-radius: 6px;
  cursor: pointer;
}

.profile-actions button.active {
  background: #ec4899;
  color: white;
  border-color: #ec4899;
}

.profile-card {
  background: var(--bg-color);
  padding: 15px;
  border-radius: 8px;
  border: 1px solid var(--border-color);
}

.profile-card h4 { margin: 0 0 10px 0; font-size: 1.2rem; }
.profile-card p { margin: 5px 0; color: var(--text-color); opacity: 0.9; }

/* 3 xil holat (Loading, Error) */
.p-status {
  padding: 20px;
  text-align: center;
  font-weight: 600;
  border-radius: 8px;
}
.p-status.loading { background: #e0f2fe; color: #0369a1; }
.p-status.error { background: #fee2e2; color: #b91c1c; }
Ishlash mexanizmi va muhim jihatlari:
Race Condition Yechimi (AbortController): Agar siz User 1 tugmasini bosib, u yuklanib ulgurmasdan darhol User 2 tugmasini bossangiz, useEffectning eski hayoti tugaydi va cleanup qismidagi controller.abort() chaqiriladi. Bu tarmoqdagi eski so'rovni bekor qiladi va natijalar chalkashib ketishini butunlay bartaraf etadi.

Xotira tozalash (Cleanup): Soat va Polling qismlarida clearInterval, oyna o'lchamini kuzatishda esa removeEventListener ishlatilgan. Agar bu komponentlar ekrandan yo'qolsa, ular xotirani egallab (memory leak hosil qilib) orqada ishlab turmaydi.

Sinxron Kuzatuv (console.log): Loyihani ishga tushirib, brauzer konsolini ochsangiz, qaysi effekt qachon yaratilgani va qachon tozalanganini (cleanup) rangli matnlarda aniq kuzatishingiz mumkin.
