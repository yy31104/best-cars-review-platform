# Best Cars · Dealership reviews

Search 50 sample dealerships by name, city or state. Open a dealership to read customer reviews, then sign in to add a review of your own. The directory uses React and Django, with dealer and review data in MongoDB.

[Run locally](#local-setup) · [API](docs/api-reference.md) · [Architecture](#architecture) · [Deployment notes](docs/deployment.md)

![Dealership directory with the search field and state filter](docs/screenshots/dealers.png)

[Dealer reviews](docs/screenshots/dealer-detail.png) · [Review form](docs/screenshots/post-review.png) · [Sign in](docs/screenshots/login.png) · [Home](docs/screenshots/home.png) · [About](docs/screenshots/about.png)

## Follow a review from the browser to the database

1. The [directory](server/frontend/src/components/Dealers/Dealers.jsx) requests dealers by state. Typing in the search box filters the returned list in the browser.
2. [Django](server/djangoapp/views.py) checks the session before forwarding a new review to the [Express service](server/database/app.js), which stores it in MongoDB. User accounts and vehicle reference data live in SQLite.
3. When a reader opens a dealership, Django fetches its reviews and asks a [Flask service](server/djangoapp/microservices/app.py) to classify each one with VADER. If the service is unreachable or returns an unknown label, the [client](server/djangoapp/restapis.py) falls back to `neutral`. The review stays readable, but the label cannot distinguish an outage from genuinely neutral feedback.

## Local setup

Use Python 3.11, Node.js 20 and Docker Compose. The commands below start in the repository root. **Use a disposable database.** The Express service replaces both sample collections on startup, including reviews added in a previous session.

Build the interface, then start the dealer service and MongoDB.

```sh
npm ci --prefix server/frontend
npm run build --prefix server/frontend
docker build -t nodeapp ./server/database
docker compose -f server/database/docker-compose.yml up -d
```

Start Django in the same shell on macOS or Linux. For Windows, use the [PowerShell setup](docs/deployment.md#local-development).

```sh
cd server
python3.11 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open [the directory](http://127.0.0.1:8000/dealers). With the bundled [dealer data](server/database/data/dealerships.json), filtering for Texas should return eight dealerships. Clear the filter and try a city name. The sample also includes [50 reviews](server/database/data/reviews.json).

Django defaults to Express on port 3030 and the optional sentiment service on port 5050. To override either address, see [service configuration](docs/deployment.md#environment-variables). Stop Django with Ctrl+C, then stop the data services from the repository root.

```sh
docker compose -f server/database/docker-compose.yml down
```

## Architecture

![React, Django, Express, MongoDB and the sentiment service](docs/architecture.svg)

[Design decisions](docs/engineering-decisions.md) · [Docker and Kubernetes](docs/deployment.md) · [CI workflow](.github/workflows/main.yml)

GitHub Actions runs Django checks and migrations, builds the React bundle and builds the Django container. The [Kubernetes manifest](server/deployment.yaml) covers Django alone. The directory loads the matching dealers in one response, so browser filtering works best with small datasets.

This project builds on the IBM Full Stack Developer Capstone.
