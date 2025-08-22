# 🌡️ Death Valley Temperature Display

Eine minimalistische Web-App, die die **aktuelle Temperatur im Death Valley (Furnace Creek, CA)** in **starker, präsenter Typografie** anzeigt.  
Die Daten stammen von der [Open-Meteo API](https://open-meteo.com/), die keine API-Keys benötigt.

## ✨ Features

- Große, klare Typografie (Bebas Neue + Inter)
- Dynamischer Farbverlauf abhängig von der Temperatur
- Anzeige in °C und °F (umschaltbar per Button)
- Aktualisieren-Button zum Neuladen der Werte
- Zeitstempel der letzten Messung
- Share-Link-Funktion (kopiert aktuelle Ansicht in die Zwischenablage)
- Komplett clientseitig – kein Backend notwendig

## 🛠️ Installation & Nutzung

1. Repository clonen oder ZIP herunterladen.
2. Datei `index.html` im Browser öffnen.  
   Alternativ die Datei auf einen Webserver (z. B. GitHub Pages, Netlify, Vercel) hochladen.
3. Fertig ✅

## ⚙️ Konfiguration

Im JavaScript-Teil (`CONFIG`) kannst du folgende Werte anpassen:

```js
const CONFIG = {
  latitude: 36.46263,
  longitude: -116.86720,
  place: "Furnace Creek, Death Valley, CA",
  timezone: "America/Los_Angeles"
};
