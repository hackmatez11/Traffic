# TrafficAir — Pollution Estimator & Eco-Route Optimizer

A real-time web app that visualizes traffic-based air pollution hotspots across New Delhi and suggests eco-friendly routes using the TomTom APIs.

## Features

- Live traffic data with pollution heatmap overlay
- CO₂, NOₓ, and PM2.5 emission estimates per city segment
- Eco-route optimizer comparing fastest vs. greenest route
- AQI index estimation based on congestion levels
- Dark-mode glassmorphism UI

## Prerequisites

- A modern browser (Chrome, Firefox, Edge)
- A TomTom API key — get one free at [developer.tomtom.com](https://developer.tomtom.com)
- A local HTTP server (the app uses ES modules and fetch, so it can't run from `file://`)

## Setup

1. Clone or download the project files.

2. Open `config.js` and replace the API key:
   ```js
   TOMTOM_API_KEY: "YOUR_API_KEY_HERE",
   ```

## Running the Project

You need a local HTTP server. Pick any of these options:

**Using Python (recommended — no install needed):**
```bash
python -m http.server 8080
```
Then open [http://localhost:8080](http://localhost:8080)

**Using Node.js (`npx`):**
```bash
npx serve .
```

**Using VS Code:**
Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension, then click "Go Live" in the status bar.

## Project Structure

```
├── index.html      # App shell and layout
├── style.css       # Dark-mode UI styles
├── config.js       # API key and app configuration
├── app.js          # Main orchestrator
├── heatmap.js      # Map init and pollution heatmap rendering
├── routing.js      # TomTom Routing API (normal + eco routes)
├── traffic.js      # TomTom Traffic Flow API fetching
├── emissions.js    # COPERT-based emission calculations
└── .env            # Environment variables (not used at runtime)
```

## Deployment Guide

This is a static site (HTML + CSS + JS only), so it can be deployed to any static hosting platform.

### Netlify (recommended)

1. Go to [netlify.com](https://netlify.com) and sign in.
2. Drag and drop the project folder onto the Netlify dashboard.
3. Your site is live instantly — no build step needed.

Or via Netlify CLI:
```bash
npm install -g netlify-cli
netlify deploy --dir . --prod
```

### Vercel

```bash
npm install -g vercel
vercel --prod
```

Vercel will detect it as a static site and deploy all files as-is.

### GitHub Pages

1. Push the project to a GitHub repository.
2. Go to Settings → Pages.
3. Set source to the `main` branch and `/ (root)` folder.
4. Your site will be live at `https://<username>.github.io/<repo-name>`.

### Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # set public directory to "." and single-page app to "No"
firebase deploy
```

### Important: API Key Security

The TomTom API key in `config.js` is exposed in the browser. Before deploying publicly:

- Restrict your API key to specific domains in the [TomTom Developer Portal](https://developer.tomtom.com) under API key settings.
- This prevents unauthorized usage of your key from other origins.

## Notes

- If no API key is provided, the app falls back to simulated traffic data for demo purposes.
- The default city is New Delhi. Change `DEFAULT_CENTER` in `config.js` to use another city.
