
# FAIR Multi-Assessor

Code and data for our comparison of three FAIR assessment tools (F-UJI, FAIR-Checker and KGHeartBeat) on 2,515 Linked Open Data datasets from eleven sub-clouds. The repository also contains the web app we use to browse the results: https://anonymousrepo0806.github.io/FAIR-Multi-tool-assessment/

## Reproducing the results

You only need Python. The raw outputs of the three tools are in `backend/data/raw`, so nothing has to be assessed again.

    pip install numpy pandas scipy matplotlib
    python backend/data/graphs/main.py

This takes less than a minute. It merges the raw outputs into `backend/data/graphs/scores.csv`, then writes the tables to `results/` and the paper figures to `figures/` in the same folder. Existing files are overwritten.

To check that it worked, the composite Spearman correlations should be 0.645 (FAIR-Checker and F-UJI), 0.763 (FAIR-Checker and KGHeartBeat) and 0.301 (F-UJI and KGHeartBeat).

We only keep datasets for which all three tools returned a result. The script prints the ones it drops.

The mapping from each tool's metrics to the FAIR sub-principles is at the top of `backend/data/graphs/merge.py`. FAIR-Checker has no metric for F3.

## Running the web app

Backend:

    cd backend
    pip install -r requirements.txt
    cp .env.example .env
    uvicorn main:app --port 8000

Frontend (Node 20):

    cd frontend
    npm ci
    cp .env.example .env.local
    npm run dev

Browsing the existing results works without any other setup. To assess new datasets, FAIR-Checker is called through its public API, F-UJI needs its own server (set `FUJI_API_URL` in `backend/.env`), and KGHeartBeat needs a SPARQL endpoint or an RDF dump.

The app can also explain a result in plain language using Gemini, if you add a `GEMINI_API_KEY`. This is optional and was not used for anything in the paper.

There is also a `docker-compose.yml` that starts everything together, including F-UJI. Run `cp .env.example .env` and then `docker compose up --build` from the main folder, and open http://localhost.

## Notes

The tools were run in June 2026. Running them again may give different scores, since metadata and endpoints change.
