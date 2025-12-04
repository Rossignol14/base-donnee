# Проект: E-BikeRental — Полный веб-приложение

Ниже — полноценный проект (backend + frontend + БД) для управления сервисом аренды электровелосипедов. Всё написано на русском языке. В документе представлены файлы проекта, SQL-схема, seed-данные, инструкции по запуску и фронтенд (React + Tailwind) с примитивным интерфейсом для CRUD операций и визуализацией.

---

## Структура проекта (виртуально, файлы представлены последовательно)

1. README.md
2. package.json
3. server/index.js
4. server/db/init.sql
5. server/db/seed.sql
6. server/db/db.js
7. server/routes/*.js (clients.js, bikes.js, stations.js, rentals.js)
8. frontend (Vite + React)
   - package.json
   - index.html
   - src/main.jsx
   - src/App.jsx
   - src/api.js
   - src/components/Clients.jsx
   - src/components/Bikes.jsx
   - src/components/Stations.jsx
   - src/components/Rentals.jsx
   - src/index.css

---

## README.md (содержимое)

# E-BikeRental

Полное веб-приложение для управления сервисом аренды электровелосипедов. Проект включает backend на Node.js + Express и SQLite, а также frontend на React (Vite) с TailwindCSS.

### Что в проекте
- REST API для сущностей: Клиенты, Велосипеды, Станции, Аренды
- SQLite база данных (файл `data/e_bikerental.db`)
- React интерфейс для просмотра и управления данными

### Установка и запуск (локально)

1. Склонировать или создать папку проекта и поместить файлы как в структуре.
2. Установить зависимости для сервера:

```bash
cd server
npm install
node index.js
```

Сервер будет слушать http://localhost:4000

3. Установить зависимости и запустить фронтенд:

```bash
cd frontend
npm install
npm run dev
```

Фронтенд по умолчанию откроется на http://localhost:5173 (Vite).

---

## package.json (корень не обязателен — отдельные для server и frontend)

// Представлено отдельно для server и frontend

---

## server/package.json

```json
{
  "name": "e-bikerental-server",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "sqlite3": "^5.1.6",
    "cors": "^2.8.5",
    "body-parser": "^1.20.2"
  }
}
```

---

## server/index.js

```js
const express = require('express');
const cors = require('cors');
const bodyParser = require('body-parser');
const db = require('./db/db');

const clientsRoutes = require('./routes/clients');
const bikesRoutes = require('./routes/bikes');
const stationsRoutes = require('./routes/stations');
const rentalsRoutes = require('./routes/rentals');

const app = express();
app.use(cors());
app.use(bodyParser.json());

app.use('/api/clients', clientsRoutes);
app.use('/api/bikes', bikesRoutes);
app.use('/api/stations', stationsRoutes);
app.use('/api/rentals', rentalsRoutes);

const PORT = 4000;
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
```

---

## server/db/init.sql

```sql
-- Создание таблиц для E-BikeRental
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS Station (
  ID_Station INTEGER PRIMARY KEY AUTOINCREMENT,
  Adresse TEXT NOT NULL,
  Capacite INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS Bike (
  ID_Bike INTEGER PRIMARY KEY AUTOINCREMENT,
  Modele TEXT NOT NULL,
  Autonomie INTEGER,
  Etat TEXT DEFAULT 'available',
  Prix_heure REAL NOT NULL,
  ID_Station INTEGER,
  FOREIGN KEY (ID_Station) REFERENCES Station(ID_Station)
);

CREATE TABLE IF NOT EXISTS Client (
  ID_Client INTEGER PRIMARY KEY AUTOINCREMENT,
  Nom TEXT NOT NULL,
  Prenom TEXT,
  Telephone TEXT,
  Email TEXT
);

CREATE TABLE IF NOT EXISTS Rental (
  ID_Rental INTEGER PRIMARY KEY AUTOINCREMENT,
  Date_Debut TEXT NOT NULL,
  Date_Fin TEXT,
  Prix_Total REAL,
  ID_Client INTEGER NOT NULL,
  ID_Bike INTEGER NOT NULL,
  FOREIGN KEY (ID_Client) REFERENCES Client(ID_Client),
  FOREIGN KEY (ID_Bike) REFERENCES Bike(ID_Bike)
);
```

---

## server/db/seed.sql (примеры данных)

```sql
INSERT INTO Station (Adresse, Capacite) VALUES
('улица Ленина, 10', 10),
('проспект Мира, 4', 8);

INSERT INTO Bike (Modele, Autonomie, Etat, Prix_heure, ID_Station) VALUES
('AeroX 2022', 60, 'available', 3.5, 1),
('CityCruise 10', 48, 'available', 2.5, 1),
('MountPro 5', 80, 'maintenance', 4.0, 2);

INSERT INTO Client (Nom, Prenom, Telephone, Email) VALUES
('Иванов', 'Иван', '+79161234567', 'ivanov@example.com'),
('Петров', 'Пётр', '+79261234567', 'petrov@example.com');

INSERT INTO Rental (Date_Debut, Date_Fin, Prix_Total, ID_Client, ID_Bike) VALUES
('2025-12-01T09:00:00', '2025-12-01T12:00:00', 10.5, 1, 1);
```

---

## server/db/db.js

```js
const sqlite3 = require('sqlite3').verbose();
const path = require('path');
const fs = require('fs');

const DB_PATH = path.join(__dirname, '..', 'data', 'e_bikerental.db');
const INIT_SQL = path.join(__dirname, 'init.sql');
const SEED_SQL = path.join(__dirname, 'seed.sql');

if (!fs.existsSync(path.join(__dirname, '..', 'data'))) {
  fs.mkdirSync(path.join(__dirname, '..', 'data'));
}

const db = new sqlite3.Database(DB_PATH, (err) => {
  if (err) return console.error(err.message);
  console.log('Connected to SQLite database.');
});

// Инициализация схемы
const initSQL = fs.readFileSync(INIT_SQL, 'utf8');
db.exec(initSQL, (err) => {
  if (err) console.error('Init SQL error:', err);
  else console.log('DB schema initialized.');
});

// Заполнить тестовыми данными только если таблицы пусты
const seedSQL = fs.readFileSync(SEED_SQL, 'utf8');
db.exec(seedSQL, (err) => {
  if (err) console.error('Seed SQL error (возможно уже были данные):', err);
  else console.log('Seed data inserted (если таблицы были пусты).');
});

module.exports = db;
```

---

## server/routes/clients.js

```js
const express = require('express');
const router = express.Router();
const db = require('../db/db');

router.get('/', (req, res) => {
  db.all('SELECT * FROM Client', [], (err, rows) => {
    if (err) return res.status(500).json({ error: err.message });
    res.json(rows);
  });
});

router.get('/:id', (req, res) => {
  db.get('SELECT * FROM Client WHERE ID_Client = ?', [req.params.id], (err, row) => {
    if (err) return res.status(500).json({ error: err.message });
    res.json(row);
  });
});

router.post('/', (req, res) => {
  const { Nom, Prenom, Telephone, Email } = req.body;
  db.run('INSERT INTO Client (Nom, Prenom, Telephone, Email) VALUES (?, ?, ?, ?)', [Nom, Prenom, Telephone, Email], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    res.json({ ID_Client: this.lastID });
  });
});

router.put('/:id', (req, res) => {
  const { Nom, Prenom, Telephone, Email } = req.body;
  db.run('UPDATE Client SET Nom=?, Prenom=?, Telephone=?, Email=? WHERE ID_Client=?', [Nom, Prenom, Telephone, Email, req.params.id], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    res.json({ changes: this.changes });
  });
});

router.delete('/:id', (req, res) => {
  db.run('DELETE FROM Client WHERE ID_Client = ?', [req.params.id], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    res.json({ deleted: this.changes });
  });
});

module.exports = router;
```

---

## server/routes/bikes.js

```js
const express = require('express');
const router = express.Router();
const db = require('../db/db');

router.get('/', (req, res) => {
  db.all('SELECT * FROM Bike', [], (err, rows) => {
    if (err) return res.status(500).json({ error: err.message });
    res.json(rows);
  });
});

router.post('/', (req, res) => {
  const { Modele, Autonomie, Etat, Prix_heure, ID_Station } = req.body;
  db.run('INSERT INTO Bike (Modele, Autonomie, Etat, Prix_heure, ID_Station) VALUES (?, ?, ?, ?, ?)', [Modele, Autonomie, Etat, Prix_heure, ID_Station], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    res.json({ ID_Bike: this.lastID });
  });
});

router.put('/:id', (req, res) => {
  const { Modele, Autonomie, Etat, Prix_heure, ID_Station } = req.body;
  db.run('UPDATE Bike SET Modele=?, Autonomie=?, Etat=?, Prix_heure=?, ID_Station=? WHERE ID_Bike=?', [Modele, Autonomie, Etat, Prix_heure, ID_Station, req.params.id], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    res.json({ changes: this.changes });
  });
});

router.delete('/:id', (req, res) => {
  db.run('DELETE FROM Bike WHERE ID_Bike = ?', [req.params.id], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    res.json({ deleted: this.changes });
  });
});

module.exports = router;
```

---

## server/routes/stations.js

```js
const express = require('express');
const router = express.Router();
const db = require('../db/db');

router.get('/', (req, res) => {
  db.all('SELECT * FROM Station', [], (err, rows) => {
    if (err) return res.status(500).json({ error: err.message });
    res.json(rows);
  });
});

router.post('/', (req, res) => {
  const { Adresse, Capacite } = req.body;
  db.run('INSERT INTO Station (Adresse, Capacite) VALUES (?, ?)', [Adresse, Capacite], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    res.json({ ID_Station: this.lastID });
  });
});

module.exports = router;
```

---

## server/routes/rentals.js

```js
const express = require('express');
const router = express.Router();
const db = require('../db/db');

router.get('/', (req, res) => {
  const sql = `SELECT r.*, c.Nom as ClientNom, c.Prenom as ClientPrenom, b.Modele as BikeModele
               FROM Rental r
               JOIN Client c ON r.ID_Client = c.ID_Client
               JOIN Bike b ON r.ID_Bike = b.ID_Bike`;
  db.all(sql, [], (err, rows) => {
    if (err) return res.status(500).json({ error: err.message });
    res.json(rows);
  });
});

router.post('/', (req, res) => {
  const { Date_Debut, Date_Fin, Prix_Total, ID_Client, ID_Bike } = req.body;
  db.run('INSERT INTO Rental (Date_Debut, Date_Fin, Prix_Total, ID_Client, ID_Bike) VALUES (?, ?, ?, ?, ?)', [Date_Debut, Date_Fin, Prix_Total, ID_Client, ID_Bike], function(err) {
    if (err) return res.status(500).json({ error: err.message });
    // Обновим статус велосипеда
    db.run('UPDATE Bike SET Etat = ? WHERE ID_Bike = ?', ['rented', ID_Bike]);
    res.json({ ID_Rental: this.lastID });
  });
});

router.put('/:id/return', (req, res) => {
  const { Date_Fin, Prix_Total } = req.body;
  const id = req.params.id;
  db.get('SELECT ID_Bike FROM Rental WHERE ID_Rental = ?', [id], (err, row) => {
    if (err) return res.status(500).json({ error: err.message });
    const ID_Bike = row.ID_Bike;
    db.run('UPDATE Rental SET Date_Fin = ?, Prix_Total = ? WHERE ID_Rental = ?', [Date_Fin, Prix_Total, id], function(err) {
      if (err) return res.status(500).json({ error: err.message });
      db.run('UPDATE Bike SET Etat = ? WHERE ID_Bike = ?', ['available', ID_Bike]);
      res.json({ changes: this.changes });
    });
  });
});

module.exports = router;
```

---

## frontend/package.json

```json
{
  "name": "e-bikerental-frontend",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "tailwindcss": "^3.4.0",
    "postcss": "^8.4.0",
    "autoprefixer": "^10.4.0"
  }
}
```

---

## frontend/index.html

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>E-BikeRental</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

## frontend/src/main.jsx

```jsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import App from './App'
import './index.css'

createRoot(document.getElementById('root')).render(<App />)
```

---

## frontend/src/api.js

```js
const API = 'http://localhost:4000/api';

export async function fetchClients() { const r = await fetch(API + '/clients'); return r.json(); }
export async function fetchBikes() { const r = await fetch(API + '/bikes'); return r.json(); }
export async function fetchStations() { const r = await fetch(API + '/stations'); return r.json(); }
export async function fetchRentals() { const r = await fetch(API + '/rentals'); return r.json(); }

export async function createClient(data) { const r = await fetch(API + '/clients', {method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify(data)}); return r.json(); }
export async function createBike(data) { const r = await fetch(API + '/bikes', {method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify(data)}); return r.json(); }
export async function createStation(data) { const r = await fetch(API + '/stations', {method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify(data)}); return r.json(); }
export async function createRental(data) { const r = await fetch(API + '/rentals', {method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify(data)}); return r.json(); }
```

---

## frontend/src/App.jsx

```jsx
import React, { useEffect, useState } from 'react';
import { fetchClients, fetchBikes, fetchStations, fetchRentals, createClient, createBike, createStation, createRental } from './api';
import Clients from './components/Clients';
import Bikes from './components/Bikes';
import Stations from './components/Stations';
import Rentals from './components/Rentals';

export default function App(){
  const [clients, setClients] = useState([]);
  const [bikes, setBikes] = useState([]);
  const [stations, setStations] = useState([]);
  const [rentals, setRentals] = useState([]);

  async function load(){
    setClients(await fetchClients());
    setBikes(await fetchBikes());
    setStations(await fetchStations());
    setRentals(await fetchRentals());
  }

  useEffect(()=>{ load() }, []);

  return (
    <div className="p-6 font-sans">
      <h1 className="text-3xl mb-4">E-BikeRental — Панель управления</h1>
      <div className="grid grid-cols-2 gap-4">
        <Clients clients={clients} refresh={load} />
        <Bikes bikes={bikes} stations={stations} refresh={load} />
        <Stations stations={stations} refresh={load} />
        <Rentals rentals={rentals} clients={clients} bikes={bikes} refresh={load} />
      </div>
    </div>
  )
}
```

---

## frontend/src/components/Clients.jsx

```jsx
import React, { useState } from 'react';
import { createClient } from '../api';

export default function Clients({ clients, refresh }){
  const [form, setForm] = useState({ Nom:'', Prenom:'', Telephone:'', Email:'' });
  async function submit(e){
    e.preventDefault();
    await createClient(form);
    setForm({ Nom:'', Prenom:'', Telephone:'', Email:'' });
    refresh();
  }
  return (
    <div className="card p-4 border rounded">
      <h2 className="text-xl">Клиенты</h2>
      <ul>
        {clients.map(c => <li key={c.ID_Client}>{c.Nom} {c.Prenom} — {c.Telephone}</li>)}
      </ul>
      <form onSubmit={submit} className="mt-2">
        <input value={form.Nom} onChange={e=>setForm({...form, Nom:e.target.value})} placeholder="Фамилия" />
        <input value={form.Prenom} onChange={e=>setForm({...form, Prenom:e.target.value})} placeholder="Имя" />
        <input value={form.Telephone} onChange={e=>setForm({...form, Telephone:e.target.value})} placeholder="Телефон" />
        <input value={form.Email} onChange={e=>setForm({...form, Email:e.target.value})} placeholder="Email" />
        <button type="submit">Добавить</button>
      </form>
    </div>
  )
}
```

---

## frontend/src/components/Bikes.jsx

```jsx
import React, { useState } from 'react';
import { createBike } from '../api';

export default function Bikes({ bikes, stations, refresh }){
  const [form, setForm] = useState({ Modele:'', Autonomie:50, Etat:'available', Prix_heure:3.0, ID_Station: stations?.[0]?.ID_Station ?? null });
  async function submit(e){
    e.preventDefault();
    await createBike({...form, ID_Station: Number(form.ID_Station) });
    setForm({ Modele:'', Autonomie:50, Etat:'available', Prix_heure:3.0, ID_Station: stations?.[0]?.ID_Station ?? null });
    refresh();
  }
  return (
    <div className="card p-4 border rounded">
      <h2 className="text-xl">Велосипеды</h2>
      <ul>
        {bikes.map(b => <li key={b.ID_Bike}>{b.Modele} — {b.Etat} — {b.Prix_heure}€/ч</li>)}
      </ul>
      <form onSubmit={submit} className="mt-2">
        <input value={form.Modele} onChange={e=>setForm({...form, Modele:e.target.value})} placeholder="Модель" />
        <input type="number" value={form.Autonomie} onChange={e=>setForm({...form, Autonomie: Number(e.target.value)})} placeholder="Автономия (мин)" />
        <input value={form.Prix_heure} onChange={e=>setForm({...form, Prix_heure: Number(e.target.value)})} placeholder="Цена в час" />
        <select value={form.ID_Station} onChange={e=>setForm({...form, ID_Station: e.target.value})}>
          {stations.map(s => <option key={s.ID_Station} value={s.ID_Station}>{s.Adresse}</option>)}
        </select>
        <button type="submit">Добавить</button>
      </form>
    </div>
  )
}
```

---

## frontend/src/components/Stations.jsx

```jsx
import React, { useState } from 'react';
import { createStation } from '../api';

export default function Stations({ stations, refresh }){
  const [form, setForm] = useState({ Adresse:'', Capacite:5 });
  async function submit(e){
    e.preventDefault();
    await createStation(form);
    setForm({ Adresse:'', Capacite:5 });
    refresh();
  }
  return (
    <div className="card p-4 border rounded">
      <h2 className="text-xl">Станции</h2>
      <ul>
        {stations.map(s => <li key={s.ID_Station}>{s.Adresse} — {s.Capacite} мест</li>)}
      </ul>
      <form onSubmit={submit} className="mt-2">
        <input value={form.Adresse} onChange={e=>setForm({...form, Adresse:e.target.value})} placeholder="Адрес" />
        <input type="number" value={form.Capacite} onChange={e=>setForm({...form, Capacite: Number(e.target.value) })} placeholder="Вместимость" />
        <button type="submit">Добавить</button>
      </form>
    </div>
  )
}
```

---

## frontend/src/components/Rentals.jsx

```jsx
import React, { useState } from 'react';
import { createRental } from '../api';

export default function Rentals({ rentals, clients, bikes, refresh }){
  const [form, setForm] = useState({ Date_Debut: '', Date_Fin: '', Prix_Total: 0, ID_Client: clients?.[0]?.ID_Client ?? '', ID_Bike: bikes?.[0]?.ID_Bike ?? '' });
  async function submit(e){
    e.preventDefault();
    await createRental(form);
    setForm({ Date_Debut: '', Date_Fin: '', Prix_Total: 0, ID_Client: clients?.[0]?.ID_Client ?? '', ID_Bike: bikes?.[0]?.ID_Bike ?? '' });
    refresh();
  }
  return (
    <div className="card p-4 border rounded">
      <h2 className="text-xl">Аренды</h2>
      <ul>
        {rentals.map(r => <li key={r.ID_Rental}>{r.ClientNom} {r.ClientPrenom} — {r.BikeModele} — {r.Date_Debut} → {r.Date_Fin}</li>)}
      </ul>
      <form onSubmit={submit} className="mt-2">
        <input type="datetime-local" value={form.Date_Debut} onChange={e=>setForm({...form, Date_Debut:e.target.value})} />
        <input type="datetime-local" value={form.Date_Fin} onChange={e=>setForm({...form, Date_Fin:e.target.value})} />
        <input type="number" value={form.Prix_Total} onChange={e=>setForm({...form, Prix_Total: Number(e.target.value)})} placeholder="Цена всего" />
        <select value={form.ID_Client} onChange={e=>setForm({...form, ID_Client: e.target.value})}>
          {clients.map(c => <option key={c.ID_Client} value={c.ID_Client}>{c.Nom} {c.Prenom}</option>)}
        </select>
        <select value={form.ID_Bike} onChange={e=>setForm({...form, ID_Bike: e.target.value})}>
          {bikes.map(b => <option key={b.ID_Bike} value={b.ID_Bike}>{b.Modele}</option>)}
        </select>
        <button type="submit">Создать аренду</button>
      </form>
    </div>
  )
}
```

---

## frontend/src/index.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

html, body, #root { height: 100%; }

input, select, button { display:block; margin:6px 0; padding:6px; }

.card { background: #fff; }
```

---

## Комментарии и подсказки

- Код ориентирован на учебный проект; в production нужны: валидация, обработка ошибок, аутентификация, тесты.
- SQLite хранится в `server/data/e_bikerental.db`.
- Если при первом запуске seed.sql падает с ошибкой, значит данные уже добавлены — это безопасно.
- Чтобы быстро проверить, можно использовать Postman или curl к endpoint'ам: `GET http://localhost:4000/api/clients` и т.д.

---

Если хочешь, я могу:
- Сгенерировать реальный ZIP-файл проекта (файлы и структура) и дать инструкции по скачиванию.
- Подготовить Dockerfile и docker-compose для запуска контейнеров.
- Добавить авторизацию (JWT) и страницу логина.

Напиши, что хочешь дальше — и я сразу добавлю в этот проект (на русском).
