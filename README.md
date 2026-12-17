# Fare / Lab · Flight price analysis

[![Visit interactive website](https://img.shields.io/badge/Visit_interactive_website-165B95?style=for-the-badge&logo=githubpages&logoColor=white)](https://devs2611.github.io/Flight_Price_Data_Analysis_using_Python/)

Explore 10,682 historical flight records in the [fare explorer](https://devs2611.github.io/Flight_Price_Data_Analysis_using_Python/#explorer). Filter by route, airline, number of stops and month, then download a CSV summary of the selected groups. The [model comparison](https://devs2611.github.io/Flight_Price_Data_Analysis_using_Python/#models) shows how four regression models performed against a mean baseline.

The fares and model scores come from the original analysis. The site does not fetch live prices or run new predictions.

This `gh-pages` branch contains the website source and published assets. The [main branch](https://github.com/DeVs2611/Flight_Price_Data_Analysis_using_Python/tree/main) contains the original research materials.

## Website source

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Case study, navigation and interactive controls |
| [style.css](style.css) | Responsive layout, typography and animation styles |
| [app.js](app.js) | Data loading, interactive charts and expanded views |
| [motion.js](motion.js) | Scrolling, menus, disclosures and code tabs |
| [assets/flights.json](assets/flights.json) | Flight records, airline and route labels, model scores and summary statistics |
| [assets/](assets/) | Saved data and figures from the notebook |
| [scripts/export_site_data.py](scripts/export_site_data.py) | Regenerates website assets from the research files |
| [.nojekyll](.nojekyll) | Allows GitHub Pages to serve the static files directly |

## Preview locally

The website uses plain HTML, CSS and JavaScript. No build step, API keys or model training are required.

```bash
git clone --branch gh-pages --single-branch https://github.com/DeVs2611/Flight_Price_Data_Analysis_using_Python.git flight-site
cd flight-site
python3 -m http.server 4174 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:4174/). Press Ctrl+C to stop the server.

## Refresh the data and figures

This step is optional. The published assets are already in this branch. To regenerate them, run the following command from the website directory to place a copy of `main` alongside it. Skip this step if you already have a research checkout and pass its location to `--research`.

```bash
git clone --branch main --single-branch https://github.com/DeVs2611/Flight_Price_Data_Analysis_using_Python.git ../flight-research
```

Run the exporter with Python, pandas and openpyxl.

```bash
python3 -m pip install pandas openpyxl
python3 scripts/export_site_data.py --research ../flight-research
```

The script reads [flight_price.xlsx](https://github.com/DeVs2611/Flight_Price_Data_Analysis_using_Python/blob/main/flight_price.xlsx), excludes one row with missing route and stop information, and retains duplicate records to match the analysis. It extracts figures from [Flight_Price.ipynb](https://github.com/DeVs2611/Flight_Price_Data_Analysis_using_Python/blob/main/Flight_Price.ipynb). If you retrain the models, check the scores recorded in the script against the new outputs.

The [project report](https://github.com/DeVs2611/Flight_Price_Data_Analysis_using_Python/blob/main/Project_Report.pdf) stays on `main`.

The exporter uses notebook cell positions. If cells move, update the indices before regenerating the figures. Review changes in `assets/` before committing.

## Publish

GitHub Pages serves the root of `gh-pages`. Preview your edits, commit the intended files on this branch and run `git push origin gh-pages`. Changes to `main` alone do not republish the website.

Check the [deployment status](https://github.com/DeVs2611/Flight_Price_Data_Analysis_using_Python/actions) and verify the [live case study](https://devs2611.github.io/Flight_Price_Data_Analysis_using_Python/). The public URL is `https://devs2611.github.io/Flight_Price_Data_Analysis_using_Python/`.
