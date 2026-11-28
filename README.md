नीचे पूरा `README.md` कोड दिया गया है। इसे **Copy** करके अपने GitHub रिपॉजिटरी (`sachinranafiit-eng/indexpulse-ai`) में **Add file → Create new file** → नाम `README.md` लिखकर **Paste** करें और **Commit changes** दबा दें।

```markdown
# IndexPulse AI — All-in-One Indian & Global Index Intelligence Dashboard

An all-in-one, single-page market research and daily intelligence dashboard for Indian benchmark indices (**Sensex, Nifty 50, Bank Nifty, Nifty Midcap 100, Nifty Smallcap 100, India VIX**), sectoral indices, and global macro cues — powered by the **Google Gemini API** with a **Zero Static IP** architecture.

**Live Dashboard (GitHub Pages):** `https://sachinranafiit-eng.github.io/indexpulse-ai/`

## Features

- **Unified Single-Screen Dashboard:** View benchmark KPIs, interactive index charts, AI Analyst Bot, sectoral watchlist, global macro cues, daily briefings, and admin settings on one screen.
- **Interactive Charts & Custom Data Import:** Click any index card to inspect its trend, support/resistance zones, 3-point moving average overlay, or import custom OHLCV `.csv` / `.json` datasets.
- **Gemini AI Analyst Bot:** Ask questions in Hindi, Hinglish, or English about any Indian index, sector, or global macro event. Works out of the box with a built-in verified analytical engine, or connects live to `gemini-2.5-flash` / `gemini-2.5-pro` using your own Gemini API key.
- **Automated Daily Briefings & News Sentiment:** Filterable national and international news feed alongside Pre-Market, Mid-Day, and Post-Market IST summaries.
- **No-Code Admin Panel:** Add new sectoral indices/tickers, manage legal RSS news feeds, switch pluggable data adapters (`yfinance`, Angel One Historical API, TrueData, Twelve Data), toggle Private/Public mode, and approve weekly prompt-tuning suggestions without editing code.

## Zero Static IP & Security

- **No Broker Trading API Required:** Designed strictly for market research and analytics (no automated order placement), avoiding SEBI's Static IP requirement for retail API order execution.
- **Session-Only API Key:** Your `GEMINI_API_KEY` is never hardcoded in `index.html`. Enter it inside **Section 5 (No-Code Admin)** in the browser to enable live Gemini responses for your current session.
- Get a free API key from [Google AI Studio](https://aistudio.google.com/app/apikey).

## Quick Deployment on GitHub Pages

1. Keep `index.html` in the root of this repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Branch**, select `main` and `/ (root)`, then click **Save**.
4. Your site will be live within 1–2 minutes at `https://sachinranafiit-eng.github.io/indexpulse-ai/`.

## SEBI Compliance & Educational Disclaimer

IndexPulse AI is strictly an **educational and data research tool**. It is **not** a SEBI-registered Investment Adviser (IA) or Research Analyst (RA), does not execute trades, and never provides Buy/Sell/Hold calls or guaranteed return claims. Always consult a SEBI-registered financial advisor before making investment decisions.

```
