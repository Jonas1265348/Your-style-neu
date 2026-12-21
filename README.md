# your-style.de

Dateien: server.js, index.html, package.json (alle im obersten Ordner des Repositorys).
Render: Build `npm install`, Start `npm start`.

Umgebungsvariablen (bei Render unter Environment):
- GEMINI_API_KEY (Pflicht, Looks)
- BRIGHTDATA_API_KEY, optional BRIGHTDATA_ZONE (Standard serp_api1), SEARCH_LIMIT_PER_MONTH (Standard 4500)
- SERPAPI_KEY (Reserve, wenn Bright Data fehlt)
- AFFILIATE_RULES (optional, JSON: {"shopname":"https://partner.link/?u={url}"})
- TEXT_MODEL (optional, Standard gemini-flash-latest)

Gesundheitsprüfung: /health
