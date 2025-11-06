---
authors:
  - tanay

date:
  created: 2025-01-31 
  updated: 2025-02-01
---





# Midnattsloppet 10K Analysis & Scraper

This repository combines a production-ready Midnattsloppet results scraper with a Streamlit dashboard that explores the 2025 Stockholm 10K field. Scrape the official race website into structured datasets, then launch the app to compare demographics, finish-time distributions, and individual performance against peers.

 [Link to the Streamlit APP](https://myrace-analysis.streamlit.app/)

---

## 🏁 What’s Inside

- **Interactive Streamlit app (`app.py`)**  
  Visualizes race metrics, age × gender pyramids, finish-time histograms, and per-runner comparisons—complete with cohort overlays and styled peer tables.

- **Reusable plotting and copy modules (`components.py`, `page_text.py`)**  
  Encapsulate plots, helper utilities, and long-form annotations so the app stays lean and readable.

- **Midnattsloppet scraper (`midnattsloppet_scraper.py`)**  
  Pulls paginated results directly from the official site with resilient waiting logic, checkpointing, and flexible output formats (Parquet, Feather, CSV).

- **Data snapshots (`data/`)**  
  Includes scraped race results (`results.parquet`) and Stockholm population aggregates from SCB for demographic comparisons.

---

## 🚀 Getting Started

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   # For Playwright scraping support
   playwright install
   ```

2. **(Optionally) Scrape fresh race data**
   ```bash
   python midnattsloppet_scraper.py \
       --start-page 1 --end-page 100 \
       --format parquet \
       --output data/results.parquet
   ```

3. **Run the Streamlit app**
   ```bash
   streamlit run app.py
   ```

   Use the sidebar to point to alternate race or SCB datasets if desired.

---

## 🧪 Scraper Highlights

The scraper supports two interchangeable backends:

1. **Playwright (default)** – optimized for JavaScript-heavy pages.  
2. **Selenium** – uses a single, reusable Firefox driver when Playwright is unavailable.

Key capabilities:

- Reuses one browser context/driver for the entire scrape (no per-page launches).
- Configurable waiting strategies with retries, exponential backoff, and optional polite random sleeps.
- Clean table parsing with BeautifulSoup, header inference, and locale-aware “Class/Klass” handling.
- Automatic checkpointing (interval-based) to resume long scrapes.
- Flexible outputs: Feather, Parquet, or CSV with graceful fallbacks.

### CLI Cheat Sheet

```bash
# Basic scrape with Playwright
python midnattsloppet_scraper.py \
    --start-page 1 --end-page 100 \
    --format parquet \
    --output results.parquet

# Switch to Selenium (requires geckodriver on PATH)
python midnattsloppet_scraper.py \
    --backend selenium \
    --start-page 1 --end-page 100 \
    --output results.parquet

# Override base URL and enable verbose logging
python midnattsloppet_scraper.py \
    --base-url "https://results.midnattsloppet.com/stockholm/results" \
    --verbose
```

**Notable flags**

- `--start-page / --end-page` – inclusive page range.  
- `--backend {playwright,selenium}` – pick the browser automation engine.  
- `--headless / --no-headless` – toggle browser UI.  
- `--timeout-sec`, `--retry-count`, `--backoff-base-sec` – control wait + retry strategy.  
- `--polite-sleep-min`, `--polite-sleep-max` – insert random delays between requests.  
- `--checkpoint-interval`, `--checkpoint-path` – persist progress during long runs.  
- `--geckodriver-path` – Selenium-only override for the driver location.

Dependencies:

- `beautifulsoup4`, `pandas`, `pyarrow`/`fastparquet` (for Parquet/Feather)  
- `playwright` + `playwright install`  
- `selenium` + `geckodriver` (if using the Selenium backend)

> The scraper assumes the current public layout of the results pages. If Midnattsloppet updates their markup, adjust the selectors in `parse_rows`.

---

## 📊 Streamlit App Features

- **Demographic deep-dive** – Compare race participation against SCB population data via age × gender pyramids and ratios.  
- **Finish-time analytics** – Plot normalized histograms by gender, inspect cohort averages, and compare distributions across classes.  
- **Runner spotlight** – Select a runner (by name or bib) to:
  - Overlay their finish time against the full field and class cohort.
  - See their rank within class via scatter plot with intuitive hover tooltips.
  - Review the 5 runners immediately ahead and behind, with styling that highlights the selected athlete.
- **Responsive layout** – Custom CSS and lightweight components keep the visuals tidy on desktop or tablet.

---

## 🤖 AI Disclosure

The original scraper logic was human-authored. Subsequent Playwright enhancements, refactoring, and Streamlit integration used ChatGPT assistance. Also, some parts of the code are re-factored using ChatGPT Codex, with initial code written by me.

