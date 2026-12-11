# polymirror-results

A static page that shows the results of the polymirror study: a 48-hour live experiment that
paper-copied the top-10 Polymarket profit-leaderboard wallets, marked each position hourly, and
compared it with always buying the favorite. A historical test of 151 wallets (none beat luck) is
summarised at the bottom.

Live: https://builderjeff.github.io/polymirror-results/

Analysis code and the paper are in [BuilderJeff/polymirror](https://github.com/BuilderJeff/polymirror).

## Files

```
index.html     page structure and text
css/style.css  styles
js/app.js      charts (Plotly, loaded from a CDN) and tables, all driven by data.json
data.json      precomputed aggregates, exported by build_data.py
build_data.py  reference copy of the exporter (needs the polymirror repo to run)
fonts/         Libre Franklin, self-hosted
```

## Run locally

`data.json` is loaded with `fetch()`, so open the folder through a local server:

```
python -m http.server
```

then visit http://localhost:8000.

## License

MIT, see [LICENSE](LICENSE). Libre Franklin is licensed under the SIL Open Font License.
