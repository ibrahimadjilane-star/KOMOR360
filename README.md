# Discover Comoros — Mobile App Prototype

### 🌍 Concept
**Discover Comoros** est une application mobile bilingue (FR/EN) conçue pour promouvoir le tourisme, la culture et le patrimoine des Comores 🇰🇲. L’app offre une carte interactive, des guides de voyage, des informations culturelles et la possibilité de réserver des services locaux.

---

## 📱 Stack Technique

- **Framework UI :** React + Tailwind CSS (prototype web mobile responsive)
- **Langages :** JavaScript / JSX
- **Hébergement :** Vercel, Netlify ou GitHub Pages (pour la démo)
- **Back-end prévu :** Node.js + Firebase (authentification, base de données, hébergements)
- **API externes :** Google Maps API, système de paiement (Mvola / Orange Money / PayPal)

---

## 🧭 Fonctionnalités principales

1. 🏠 **Accueil** — Présentation des îles, navigation vers les autres sections
2. 🗺️ **Carte interactive** — Exploration géographique, filtres par thème (nature, culture, aventure)
3. 📍 **Fiche d’un site touristique** — Informations, photos, descriptions bilingues
4. 🏨 **Réservation** — Formulaire de réservation (hébergement ou guide local)
5. 🎭 **Culture & Traditions** — Articles courts sur la gastronomie, la musique, l’artisanat, et le shikomori

---

## 🗂️ Structure Git du projet

```
DiscoverComoros/
│
├── README.md                    # Documentation principale
├── package.json                 # Dépendances et scripts
├── tailwind.config.js           # Configuration Tailwind
├── postcss.config.js            # PostCSS
├── vite.config.js               # Si utilisation de Vite (recommandé)
│
├── public/                      # Images et icônes
│   ├── icons/
│   ├── logo.svg
│   └── manifest.json
│
├── src/
│   ├── assets/                  # Ressources statiques (images, motifs)
│   ├── components/              # Composants réutilisables (boutons, cartes, etc.)
│   ├── pages/                   # Écrans principaux (Home, Map, Detail, Booking, Culture)
│   ├── i18n/                    # Fichiers de traduction FR/EN (JSON)
│   ├── App.jsx                  # Composant principal
│   ├── main.jsx                 # Point d’entrée React
│   └── styles/                  # Fichiers CSS globaux
│
└── .gitignore                   # Ignorer node_modules, logs, etc.
```

---

## 🚀 Installation & lancement

### 1️⃣ Cloner le dépôt
```bash
git clone https://github.com/ton-utilisateur/discover-comoros.git
cd discover-comoros
```

### 2️⃣ Installer les dépendances
```bash
npm install
```

### 3️⃣ Lancer le serveur de développement
```bash
npm run dev
```
> L’application sera accessible à l’adresse : http://localhost:5173/

---

## 🌿 Thème et identité visuelle
- **Palette principale :** Vert palmier (#1F5A3D), Or (#EBDFA8), Sable (#F6EFE0)
- **Style :** Culturel, chaleureux, avec motifs comoriens inspirés des tissus traditionnels
- **Typographie :** Poppins / Noto Sans (pour un rendu moderne et lisible)

---

## 💬 Langues et internationalisation (i18n)
Structure JSON simple pour gérer les traductions :

```json
{
  "home.title": {
    "fr": "Explorez les Îles de la Lune",
    "en": "Explore the Islands of the Moon"
  },
  "button.discover": {
    "fr": "Découvrir les îles",
    "en": "Explore the Islands"
  }
}
```

---

## 💼 Prochaines étapes

- [ ] Intégrer une vraie carte (Leaflet ou Google Maps)
- [ ] Connecter Firebase pour gérer les réservations et comptes utilisateurs
- [ ] Ajouter l’authentification (email + mobile)
- [ ] Créer une API Node.js pour la gestion des contenus culturels
- [ ] Publier la version bêta sur Play Store (via Expo ou React Native)

---

## 👥 Équipe suggérée

| Rôle | Compétences requises |
|------|-----------------------|
| Chef de projet | Gestion, coordination, marketing |
| Développeur Front | React, Tailwind, UI/UX |
| Développeur Back | Node.js, Firebase, API REST |
| Designer UI | Identité visuelle, illustration, iconographie |
| Rédacteur / Traducteur | FR / EN / Shikomori |

---

## 📈 Objectifs à moyen terme
- Promouvoir le tourisme durable aux Comores
- Soutenir les guides et artisans locaux
- Créer une passerelle entre les Comores, la diaspora et les voyageurs

---

© 2025 Discover Comoros — Une initiative pour célébrer la beauté et la culture comorienne 🌴

---

## 🧩 Starter React Project — Fichiers générés

J'ai ajouté ci-dessous un ensemble de fichiers prêt à être copié dans un dépôt Git. Tu peux prendre ces fichiers tels quels et les pousser sur GitHub.

> **Remarque** : Le contenu complet de chaque fichier est inclus dans ce document (canva). Copie-colle dans les fichiers correspondants localement puis exécute `npm install` puis `npm run dev`.


### Arborescence fournie
```
DiscoverComoros-starter/
├── package.json
├── index.html
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── i18n/
│   │   ├── fr.json
│   │   └── en.json
│   ├── components/
│   │   ├── SiteCard.jsx
│   │   └── NavBar.jsx
│   └── pages/
│       ├── Home.jsx
│       ├── Map.jsx
│       ├── Detail.jsx
│       ├── Booking.jsx
│       └── Culture.jsx
└── public/
    └── logo.svg
```

---

## Contenu des fichiers

### package.json
```json
{
  "name": "discover-comoros-starter",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.14.1"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "tailwindcss": "^4.0.0",
    "postcss": "^8.4.0",
    "autoprefixer": "^10.4.0"
  }
}
```

### index.html
```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Discover Comoros</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### vite.config.js
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

### tailwind.config.js
```js
module.exports = {
  content: ['./index.html', './src/**/*.{js,jsx}'],
  theme: {
    extend: {
      colors: {
        greenPalm: '#1F5A3D',
        gold: '#EBDFA8',
        sand: '#F6EFE0'
      }
    }
  },
  plugins: []
}
```

### postcss.config.js
```js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  }
}
```

### src/main.jsx
```jsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App'
import './styles.css'

createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
)
```

### src/App.jsx
```jsx
import React from 'react'
import { Routes, Route } from 'react-router-dom'
import Home from './pages/Home'
import Map from './pages/Map'
import Detail from './pages/Detail'
import Booking from './pages/Booking'
import Culture from './pages/Culture'

export default function App() {
  return (
    <div className="min-h-screen bg-sand">
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/map" element={<Map />} />
        <Route path="/detail/:id" element={<Detail />} />
        <Route path="/booking" element={<Booking />} />
        <Route path="/culture" element={<Culture />} />
      </Routes>
    </div>
  )
}
```

### src/i18n/fr.json
```json
{
  "home.title": "Explorez les Îles de la Lune",
  "home.subtitle": "Guide local et contenus culturels",
  "button.explore": "Découvrir les îles",
  "nav.home": "Accueil",
  "nav.map": "Carte",
  "nav.culture": "Culture"
}
```

### src/i18n/en.json
```json
{
  "home.title": "Explore the Islands of the Moon",
  "home.subtitle": "Local guide & cultural content",
  "button.explore": "Explore the Islands",
  "nav.home": "Home",
  "nav.map": "Map",
  "nav.culture": "Culture"
}
```

### src/components/SiteCard.jsx
```jsx
import React from 'react'
import { useNavigate } from 'react-router-dom'

export default function SiteCard({ site }) {
  const nav = useNavigate()
  return (
    <div className="rounded-xl bg-white p-3 shadow-md border">
      <div className="flex items-center gap-3">
        <div className="w-20 h-14 rounded-md bg-greenPalm flex items-center justify-center text-white font-bold">IMG</div>
        <div className="flex-1">
          <div className="font-semibold text-greenPalm">{site.title}</div>
          <div className="text-xs text-gray-600">{site.subtitle}</div>
        </div>
        <button onClick={() => nav(`/detail/${site.id}`)} className="text-sm text-gold">Voir</button>
      </div>
    </div>
  )
}
```

### src/components/NavBar.jsx
```jsx
import React from 'react'
import { Link } from 'react-router-dom'

export default function NavBar() {
  return (
    <div className="fixed bottom-4 left-4 right-4 flex gap-3 bg-white p-3 rounded-2xl shadow-lg border">
      <Link to="/" className="flex-1 text-center">Accueil</Link>
      <Link to="/map" className="flex-1 text-center">Carte</Link>
      <Link to="/culture" className="flex-1 text-center">Culture</Link>
    </div>
  )
}
```

### src/pages/Home.jsx
```jsx
import React from 'react'
import SiteCard from '../components/SiteCard'
import NavBar from '../components/NavBar'
import fr from '../i18n/fr.json'

const sampleSites = [{ id: 'karthala', title: 'Mont Karthala', subtitle: 'Volcan actif' }]

export default function Home() {
  return (
    <div className="p-6">
      <header className="mb-4">
        <h1 className="text-2xl font-bold text-greenPalm">{fr['home.title']}</h1>
        <p className="text-sm text-gray-600">{fr['home.subtitle']}</p>
      </header>

      <section className="space-y-3">
        {sampleSites.map((s) => <SiteCard key={s.id} site={s} />)}
      </section>

      <NavBar />
    </div>
  )
}
```

### src/pages/Map.jsx
```jsx
import React from 'react'
import NavBar from '../components/NavBar'

export default function Map() {
  return (
    <div className="p-6">
      <h2 className="text-xl font-semibold text-greenPalm">Carte interactive</h2>
      <div className="mt-4 h-64 rounded-xl bg-amber-50 flex items-center justify-center">[Carte ici]</div>
      <NavBar />
    </div>
  )
}
```

### src/pages/Detail.jsx
```jsx
import React from 'react'
import { useParams } from 'react-router-dom'
import NavBar from '../components/NavBar'

export default function Detail() {
  const { id } = useParams()
  return (
    <div className="p-6">
      <h2 className="text-2xl font-bold text-greenPalm">Détail du site</h2>
      <p className="mt-2">ID : {id}</p>
      <div className="mt-4">
        <button className="px-4 py-2 rounded-lg bg-greenPalm text-white">Réserver un guide</button>
      </div>
      <NavBar />
    </div>
  )
}
```

### src/pages/Booking.jsx
```jsx
import React from 'react'
import NavBar from '../components/NavBar'

export default function Booking() {
  return (
    <div className="p-6">
      <h2 className="text-xl font-semibold text-greenPalm">Réservation</h2>
      <form className="mt-4 space-y-3">
        <input className="w-full p-3 rounded-lg border" placeholder="Nom" />
        <input className="w-full p-3 rounded-lg border" placeholder="Dates" />
        <input className="w-full p-3 rounded-lg border" placeholder="Paiement" />
        <button className="w-full py-3 rounded-lg bg-greenPalm text-white">Confirmer</button>
      </form>
      <NavBar />
    </div>
  )
}
```

### src/pages/Culture.jsx
```jsx
import React from 'react'
import NavBar from '../components/NavBar'

export default function Culture() {
  return (
    <div className="p-6">
      <h2 className="text-2xl font-bold text-greenPalm">Culture & Traditions</h2>
      <div className="mt-4 grid grid-cols-2 gap-3">
        <div className="p-3 bg-amber-50 rounded">Gastronomie</div>
        <div className="p-3 bg-amber-50 rounded">Musique</div>
        <div className="p-3 bg-amber-50 rounded">Mots utiles</div>
        <div className="p-3 bg-amber-50 rounded">Artisanat</div>
      </div>
      <NavBar />
    </div>
  )
}
```

### src/styles.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

:root{
  --green-palm: #1F5A3D;
  --gold: #EBDFA8;
  --sand: #F6EFE0;
}

body{ background-color: var(--sand); }
```

### public/logo.svg
```
<!-- simple placeholder svg logo -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">
  <circle cx="50" cy="50" r="48" fill="#EBDFA8" stroke="#1F5A3D" stroke-width="2" />
  <path d="M20 70 Q50 20 80 70 Z" fill="#1F5A3D" />
</svg>
```

---

## ✅ Prochaines étapes (pousser sur GitHub)

1. Crée un dépôt Git local :
```bash
git init
git add .
git commit -m "Initial commit - Discover Comoros starter"
```
2. Crée un repo sur GitHub et lie-le :
```bash
git remote add origin https://github.com/TON_UTILISATEUR/discover-comoros-starter.git
git push -u origin main
```

---

Si tu veux, je peux maintenant :
- ✅ **Générer un fichier ZIP** du starter et te fournir un lien de téléchargement, ou
- ✅ **Préparer la PR** (fichiers prêts) si tu me donnes le nom d’un repo GitHub existant, ou
- ✅ **Expliquer comment déployer** la démo sur Vercel/Netlify.

Dis-moi quelle option tu veux que je réalise tout de suite.
