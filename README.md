[![Netlify Status](https://api.netlify.com/api/v1/badges/fbb32763-462b-4ade-b475-ff7693af8b52/deploy-status)](https://app.netlify.com/projects/forest-gumz/deploys)
# Friedemann Gumz - Forstbewertung Schorndorf

Eine Single Page Application für das Forstbewertungsunternehmen Friedemann Gumz in Schorndorf, Baden-Württemberg.

## 🌲 Über das Projekt

Diese Website präsentiert die Dienstleistungen von Forest-Gumz, einem spezialisierten Unternehmen für die Bewertung von Forstgrundstücken.

## ✨ Features

- **Single Page Application**: Flüssige Navigation ohne Seitenreload
- **Moderne UI/UX**: Professionelles Design mit natürlichen Farben
- **Kontaktformular**: Interaktives Formular für Kundenanfragen
- **Smooth Scrolling**: Sanfte Navigation zwischen Sektionen
- **Accessibility**: Barrierefreie Bedienung

## 🚀 Technologie-Stack

- **Frontend**: React 19.1.0 mit TypeScript
- **Build Tool**: Vite 7.0.0
- **Styling**: CSS3 mit CSS Grid und Flexbox
- **Linting**: ESLint mit TypeScript-Unterstützung
- **Type Checking**: TypeScript 5.8.3


## 🏗️ Projekt-Struktur

```
forst/
├── src/
│   ├── components/          # React Komponenten
│   │   ├── About.tsx       # Über mich Sektion
│   │   ├── Contact.tsx     # Kontaktformular
│   │   ├── Footer.tsx      # Footer
│   │   ├── Header.tsx      # Navigation
│   │   ├── Hero.tsx        # Hero Sektion
│   │   ├── Services.tsx    # Dienstleistungen
│   │   └── WhyChooseMe.tsx # Vorteile Sektion
│   ├── App.tsx             # Hauptkomponente
│   ├── App.css             # Globale Styles
│   └── main.tsx            # Entry Point
├── public/                 # Statische Assets
├── index.html              # HTML Template
└── package.json            # Abhängigkeiten
```

## 🎨 Design-Konzept

- **Farbschema**: Natürliche Grün- und Erdtöne
- **Typografie**: Open Sans für Lesbarkeit
- **Layout**: CSS Grid und Flexbox 


### Inhalt

jeweiligen Komponenten

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🚀 Deployment

### Vercel (Empfohlen)

```bash
# Vercel CLI installieren
npm i -g vercel

# Deployen
vercel
```

### Netlify
[![Netlify Status](https://api.netlify.com/api/v1/badges/fbb32763-462b-4ade-b475-ff7693af8b52/deploy-status)](https://app.netlify.com/projects/forest-gumz/deploys)
```bash
# Build erstellen
npm run build

# dist/ Ordner zu Netlify hochladen
```

### GitHub Pages

```bash
# Build erstellen
npm run build

# dist/ Ordner zu gh-pages branch pushen
```

## 🔒 Umgebungsvariablen

Für zusätzliche Konfigurationen erstellen Sie eine `.env` Datei:

```env
VITE_CONTACT_EMAIL=info@forst-gumz.de
VITE_CONTACT_PHONE=+49123456789
VITE_GOOGLE_MAPS_API_KEY=your_api_key_here
```

## 📈 SEO-Optimierung

- Semantische HTML-Struktur
- Meta-Tags in `index.html`
- Alt-Tags für Bilder
- Strukturierte Daten (Schema.org)
- Optimierte Ladezeiten


## 📄 Lizenz

Dieses Projekt ist urheberrechtlich geschützt. Alle Rechte vorbehalten.

---

Entwickelt mit ❤️ für nachhaltige Forstwirtschaft in Baden-Württemberg
