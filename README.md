# Bookstore Web Scraping & Data Preparation Project

## Overview
This project demonstrates an end-to-end web scraping workflow using Python.  
The goal was to extract structured data from a public bookstore website, enrich it with detail-page information, clean the data, and prepare it for analysis or downstream business use.

The project reflects real-world data challenges such as inconsistent HTML structures, missing values, and text normalization.

---

## Key Features
- Scraped listing-level data from multiple pages
- Visited individual item pages to enrich records with additional details
- Implemented error handling for failed requests and missing elements
- Cleaned and standardized text fields using Pandas
- Produced a clean, analysis-ready dataset

---

## Tools & Technologies
- Python
- Requests
- BeautifulSoup
- Pandas
- Jupyter Notebook
- Git & GitHub

---

## Workflow
1. Send HTTP requests to listing pages
2. Parse HTML content using BeautifulSoup
3. Extract core attributes (title, price, availability, rating)
4. Enrich each record by scraping its detail page
5. Clean and normalize text and categorical fields
6. Prepare the final dataset for analysis or export

---

## Project Structure
