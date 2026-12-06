# CineLog — watchlist API and code review

A focused backend feature and review-response exercise on CodePath's Flask/SQLAlchemy film-tracking starter. The actual implementation is on **[feature/watchlist](https://github.com/WestK25/ai201-project6-cinelog-starter/tree/feature/watchlist)**; this default branch preserves the baseline.

**[Feature branch](https://github.com/WestK25/ai201-project6-cinelog-starter/tree/feature/watchlist)** · [Pull request #1](https://github.com/WestK25/ai201-project6-cinelog-starter/pull/1) · [Review response and test evidence](https://github.com/WestK25/ai201-project6-cinelog-starter/blob/feature/watchlist/pr-response.md) · [Watchlist tests](https://github.com/WestK25/ai201-project6-cinelog-starter/blob/feature/watchlist/tests/test_watchlist.py)

| Review concern | Engineering response |
| --- | --- |
| Naming | Match existing service's verb-to-noun convention |
| Duplicate additions | Service check plus database uniqueness constraint; handle racing duplicates with HTTP 409 |
| Missing film | Test a well-formed nonexistent UUID and return HTTP 404 |
| Discovery and ordering | Public-by-default flag, public-filtered view and newest-first results |
| Regression coverage | Per-user deduplication, preservation of original entry on conflicts, validation and HTTP checks |

```mermaid
flowchart LR
    A[Watchlist HTTP request] --> B[Flask route]
    B --> C[Watchlist service]
    C --> D[Film and duplicate checks]
    D --> E[(SQLAlchemy / SQLite)]
    E --> F[Status and JSON response]
```

**Verification:** The feature branch records 29 passing tests, regression checks against the code before each fix, and a live HTTP walkthrough. See the review response for evidence. These are recorded results, not a fresh test run.

**Run the completed branch locally (macOS/Linux):**

```bash
git clone --branch feature/watchlist https://github.com/WestK25/ai201-project6-cinelog-starter.git
cd ai201-project6-cinelog-starter
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
python seed.py
python app.py
```

**Limitations:** The public filter is not an authorization boundary; the full watchlist endpoint is accessible without authentication. Existing databases require a migration or fresh disposable database to acquire the uniqueness constraint. Never seed a valuable production database.

**Stack:** Python · Flask · SQLAlchemy · SQLite · pytest · Git

**Development context:** AI-assisted review exercise. I decided the visibility default and ordering and set the engineering constraints. The review response credits the coding agents' implementation and validation. This is a focused contribution, not authorship of the starter app.

---

*The original baseline README follows. For the completed watchlist API, use the feature branch above.*

# CineLog

A community film tracking app. Users log films they've watched, rate them, and build collections.

This branch adds watchlists for films people plan to see. The [review response](pr-response.md) explains the visibility and ordering decisions and how each review comment was addressed.

---

## Setup

```bash
pip install -r requirements.txt
python seed.py
python app.py
```

The app starts on `http://localhost:5000` and stores its SQLite database at `instance/cinelog.db` by default. `seed.py` loads a demo user and a few films so the endpoints have data to return.

---

## Project Structure

```
ai201-project6-cinelog-starter/
├── app.py                     # Flask app factory
├── extensions.py              # Shared extension instances (db)
├── models.py                  # SQLAlchemy models
├── seed.py                    # Demo data loader
├── services/
│   ├── collection_service.py  # Business logic for collections
│   └── watchlist_service.py   # Business logic for watchlists
├── routes/
│   ├── films.py               # Film browsing endpoints
│   ├── collection.py          # Collection endpoints
│   └── watchlist/
│       └── watchlist.py       # Watchlist endpoints
├── tests/
│   ├── test_collection.py     # Tests for collection service
│   └── test_watchlist.py      # Tests for watchlist service and endpoints
├── CONTRIBUTING.md            # Commit conventions and PR guidelines
└── requirements.txt
```

---

## API Overview

### Films

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/films/` | List all films (supports `?genre=` and `?year=` filters) |
| GET | `/films/<film_id>` | Get a single film by UUID |

### Collection

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/collection/<user_id>` | Get a user's collection (newest first) |
| POST | `/collection/<user_id>/add` | Add a film to the collection |
| DELETE | `/collection/<user_id>/remove` | Remove a film from the collection |

### Watchlist

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/watchlist/<user_id>` | Get a user's full watchlist (newest first) |
| GET | `/watchlist/<user_id>/public` | Get only the entries marked public (newest first) |
| POST | `/watchlist/<user_id>/add` | Add a film. Body: `{"film_id": "<uuid>", "public": true}`; `public` is optional and defaults to `true`. Returns 404 for an unknown film and 409 if the film is already on the watchlist |
| DELETE | `/watchlist/<user_id>/remove` | Remove a film. Returns 404 if it is not on the watchlist |

CineLog has no authentication yet. The public view is the one to show other users; the full view is not access-controlled.

---

## Data Models

**Film** — A film in the catalog. IDs are UUIDs.

**User** — A registered user. IDs are UUIDs.

**CollectionEntry** — Links a user to a film they've watched. Stores rating and date added. A user can only have one entry per film.

**WatchlistEntry** — Links a user to a film they want to watch. Stores date added and a `public` flag (default `true`). A user can only have one entry per film.

For a database created before the unique constraint, use the fresh temporary database in the [manual walkthrough](pr-response.md#how-to-test-manually). Existing tables require a schema migration because `db.create_all()` only creates missing tables.

---

## Naming Conventions

Service functions follow a `verb_to_noun` pattern. See `CONTRIBUTING.md` for full details.

---

## Running Tests

```bash
pytest tests/
```
