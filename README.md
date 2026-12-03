# startpost-agent

Hackathon project · React, TypeScript, FastAPI · 2025

An AI community manager for startups: it reads a company's website, works out its positioning, then plans and writes posts for X, LinkedIn and Facebook.

![StartPost Agent landing page](docs/landing.png)

## What it does

- Analyses a public website to extract the brand, its audience and its tone, through a guided setup.
- Runs several agents behind a FastAPI server: one builds the editorial strategy, one orchestrates, and one per network adapts each post to X, LinkedIn or Facebook.
- Shows the planned posts and an analytics dashboard in a React app, and can publish to X.

![Generated post](docs/post.png)

## Run it

Requires Docker and a BLACKBOX AI API key. Publishing to X, LinkedIn or Facebook also needs that platform's credentials; without them the app runs in demo mode with simulated accounts.

    cp .env.example .env
    ./start.sh

The app is then served at `http://localhost:3001` and the API at `http://localhost:8000`.

## Team

Built in a weekend by three people: me, Enzo Nollet and [R0-main](https://github.com/R0-main). I set up the front end (routing, layout, landing page and guided setup), the Docker Compose stack and the link between the web app and the API, and wired live posting to X.
