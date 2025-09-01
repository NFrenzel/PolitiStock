# Congressional Trade Scraper

A Python tool that collects and parses the latest **public stock trades filed by U.S. Members of Congress** under the STOCK Act.  
It downloads disclosure PDFs from the House Clerk’s website, extracts reported trades, and saves them into a structured CSV for analysis.  

**Note:** This project is currently unfinished. The basic functionality works (downloading, parsing, saving trades), but there are plans to add more features and refine the parsing logic when time allows.

---

## Features
- **Automatic Downloading** – Retrieves disclosure PDFs for targeted members of Congress.  
- **PDF Parsing** – Extracts transactions such as purchases, sales, and exchanges.  
- **Structured Output** – Saves parsed trades into `output/trades.csv` for easy analysis.  
- **Configurable Targets** – Update the `TARGETS` list in `main.py` to track different members.  

---

## Example Output
After running the scraper, your `output/trades.csv` may look like this:

```csv
file,text
Pelosi_Nancy_20026590.pdf,"SP Alphabet Inc. - Class A Common Stock (GOOGL) [OP] P 01/14/2025 $250,001 - $500,000"
Gottheimer_Josh_20026533.pdf,"JT Apple Inc. - Common Stock (AAPL) [ST] P 12/19/2024 $1,001 - $15,000"
