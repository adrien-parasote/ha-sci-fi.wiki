# 🛸 HA SCI-FI: The Cards Collection 🛸

Welcome to the official documentation of the **HA SCI-FI** project.

This is not a monolithic dashboard, but a **collection of custom and independent Lovelace cards** to build your own minimalist "sci-fi" interface in Home Assistant. The goal: a single phone entry point to control your entire home.

You are free to pick only the Weather card, the Bridge card, or the Hexa-Tiles card according to your needs, and assemble them however you like!

<img src="https://raw.githubusercontent.com/adrien-parasote/ha-sci-fi/main/screenshot/bridge_1.jpeg" width="300"> <img src="https://raw.githubusercontent.com/adrien-parasote/ha-sci-fi/main/screenshot/hexa.jpeg" width="300">

---

## 🛠️ Installation

### With HACS (Recommended)

1. Install [HACS](https://hacs.xyz) if you don't have it already.
2. Open HACS in Home Assistant.
3. Click the 3-dot menu → **Custom repositories**.
4. Add `https://github.com/adrien-parasote/ha-sci-fi`, select the **Dashboard** (or Lovelace) category, and click **Add**.
5. Find `ha-sci-fi` in the available repositories and click **Download**.
6. Click **Reload** if Home Assistant prompts you to do so.

### Without HACS (Manual)

1. Download the latest compiled version: [dist/sci-fi.min.js](https://raw.githubusercontent.com/adrien-parasote/ha-sci-fi/refs/heads/main/dist/sci-fi.min.js)
2. Copy the file into your Home Assistant folder: `<config>/www/ha-sci-fi/`
3. In your HA dashboard: top right icon → **Edit dashboard** → **Manage resources**
4. **Add resource** → `/local/ha-sci-fi/sci-fi.min.js?v=1.0` → Type: **JavaScript Module**
5. Reload the webpage.
6. After any future update, remember to increment the `?v=` number to clear the browser cache.

---

## 📖 Using the cards

Check the right sidebar menu to see detailed documentation for each available card in the collection (Bridge, Weather, Lights, Plugs, etc.).