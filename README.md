# Business Discovery

Local-business discovery tool: enter keywords and a US state, and it builds a deduplicated, validated list of matching businesses with a completeness score, a live progress view, and a CSV export. A FastAPI job runner queries the Google Places API across a grid of cities, and a React dashboard drives the search and previews results.

**Status:** reference implementation. The hosted version was retired in December 2026.

**Stack:** Python, FastAPI, Pydantic, Google Places API (Nearby Search and Place Details), React 18, TypeScript, Vite, Vercel.

## Architecture

```mermaid
flowchart LR
    ui[React dashboard] -->|POST /api/search| api[FastAPI]
    api -->|background task| eng[Discovery engine]
    eng -->|Nearby Search, paginated| places[Google Places API]
    eng -->|Place Details| places
    eng -->|contact page fetch| sites([Business websites])
    eng --> job[(In-memory job store)]
    ui -->|poll /api/results every 2 s| api
    api --> job
    ui -->|GET /api/results/id/csv| api
```

### Search strategy

A single Places Nearby Search returns at most 60 results, which is far short of a statewide list. The engine works around that by fanning out:

1. Each state maps to a list of city centroids (`STATE_CITIES`, 14 states with 2 to 10 cities each), with a fallback to one major metro for the rest.
2. For every keyword and every city, it runs a 40 km radius search and follows `next_page_token` until the pages run out, honoring the token's activation delay.
3. It stops as soon as the target count of valid businesses is reached, so small searches cost few API calls. Otherwise it runs until every city is exhausted and reports why it stopped.

### Data quality pipeline

Each place passes through the same gates before it counts as a result:

| Stage | Rule |
| --- | --- |
| Deduplication | Dropped if the Google place id or the website's root domain has been seen in this job. The domain check removes multi-location chains that share one site. |
| Phone screening | Numbers containing `555`, a single repeated digit, or known placeholder patterns are blanked. |
| Email enrichment | When a website exists, the home, `/contact`, and `/about` pages are fetched and the first plausible address is kept, tagged with its source. |
| Email screening | Placeholder domains (`example.com`, `test.com`) and prefixes (`test@`, `noreply@`) are removed. |
| Completeness | Score of 0 to 4 across phone, email, website, and address. Records scoring below 2 are rejected. |
| Ranking | Results sort by completeness, then name. |

Counters for every rejection reason are kept per job and returned with the results, so a low yield can be explained (duplicates versus failed validation versus an exhausted geography).

### Job model

`POST /api/search` returns a job id immediately and runs the search as a background task. The dashboard polls for status, progress percentage, the current keyword and city, live counters, and a ten-row preview. On a quota error the engine backs off for 60 seconds and abandons that location.

Every finished job carries a stop reason with a plain-language explanation, for example `Target reached` or `All locations exhausted`.

## API

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/health` | GET | Liveness and whether the API key is configured |
| `/api/states` | GET | Supported states |
| `/api/cities/{state}` | GET | City grid for a state |
| `/api/search` | POST | Start a job. Body: `keywords`, `state`, `geographyMode` (`state` or `city`), optional `cities`, `minResults` |
| `/api/results/{jobId}?preview=10` | GET | Status, progress, counters, preview rows, stop reason |
| `/api/results/{jobId}/csv` | GET | Full result set as a UTF-8 CSV with a descriptive filename |

CSV columns: Business Name, Phone Number, Email, Website, Address, City, State, Search Keyword, Google Place ID, Email Source, Data Completeness Score. The row count always equals `totalValid` from the results endpoint.

## Run locally

Backend:

```bash
cd backend
pip install -r requirements.txt
export GOOGLE_PLACES_API_KEY=your-key
python api_server.py            # http://localhost:8000, docs at /docs
```

Frontend:

```bash
npm install
cp .env.example .env.local      # VITE_API_BASE_URL=http://localhost:8000
npm run dev                     # http://localhost:5173
```

Deployment notes are in [VERCEL_SETUP.md](VERCEL_SETUP.md), operating notes in [backend/RUN_BOOK.md](backend/RUN_BOOK.md), and common failures in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Limitations

- Jobs live in process memory. A restart loses them and the service cannot scale past one worker without an external store such as Redis.
- Place Details is called once per candidate, which dominates API cost. A field mask limits each call to the four fields the tool uses.
- Website fetching is sequential with an eight second timeout per page, so jobs with many slow sites take minutes.
- City grids are hand-curated for 14 states. Others fall back to a single metro.

## Data handling

Results come from the Google Places API and from pages that businesses publish themselves. Places content is subject to the Google Maps Platform terms, including limits on storing and redistributing it, and any outreach built on the output has to follow CAN-SPAM and the equivalent rules in other jurisdictions. Review both before using this code against a production key.

## Author

Built by [Jonathan Guy](https://github.com/johnnyguy9), founder of [PointWake](https://pointwake.com).
