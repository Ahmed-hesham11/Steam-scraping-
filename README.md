# Steam Top 100 Sellers Scraper

A Scrapy spider that collects the top 100 best-selling games from the Steam store. For each game it extracts details such as the name, release date, price, platforms and rating.

**Stack:** Python 3.11, Scrapy 2.11

## Project structure

- stem/: the Scrapy project
  - stem/spiders/top_sellers.py: the top_sellers spider
  - items.py, pipelines.py, middlewares.py, settings.py: item definitions, post-processing, middleware and settings
  - Requirements/Requirements.txt: pinned dependencies
- scrapy.cfg: Scrapy project configuration
- logs/: logs from earlier runs
- brave_screenshot.png: screenshot of the scraped output

## How to run

From the repository root:

    pip install -r stem/Requirements/Requirements.txt
    scrapy crawl top_sellers

The requirements file also lists Flask and Werkzeug. The spider does not need them, and this repository contains only the scraper.

## Configuration

Settings such as download delay, HTTP caching and the number of items scraped are in stem/settings.py.

## Author

Ahmed Hesham · [GitHub](https://github.com/Ahmed-hesham11) · [LinkedIn](https://www.linkedin.com/in/ahmed-hesham-76a29a285/)
