# SynCiné developer wiki

Welcome! This wiki is for developers who want to understand, run and improve SynCiné. SynCiné is a self-hosted PWA for film lovers: it brings together TMDB, Trakt, JustWatch, Plex, Letterboxd, Seerr and local cinema showtimes, keeps your watchlist in sync across services and suggests what to watch. It is a FastAPI + SQLite backend and a React 18 + Vite + Tailwind v4 frontend, shipped as a single Docker image.

For the product overview, installation and user settings, start with the main [README](https://github.com/GauffrePierre/syncine/blob/main/README.en.md). This wiki covers how the code works.

## Pages

| # | Page | What you will find |
|---|---|---|
| 1 | [Architecture](Dev-01-Architecture) | The big picture: one container, API + SPA, SQLite, scheduler, cache, PWA |
| 2 | [Development setup](Dev-02-Development-setup) | Running backend and frontend locally, environment variables, tests, Docker build |
| 3 | [Backend](Dev-03-Backend) | Layout of `backend/app`, request flow, error handling, adding an endpoint |
| 4 | [Frontend](Dev-04-Frontend) | Layout of `frontend/src`, TanStack Query, Zustand, auth gate, navigation, styling, adding a page |
| 5 | [Data model](Dev-05-Data-model) | SQLAlchemy models, automatic per-user scoping, lightweight migrations |
| 6 | [Accounts and security](Dev-06-Accounts-and-security) | Editions, sessions, passwords, rate limiting, Plex login, CSRF, CSP, SSRF |
| 7 | [Sync engine](Dev-07-Sync-engine) | How watchlists, watched titles and ratings are merged and synced both ways |
| 8 | [Integrations](Dev-08-Integrations) | Every external service client: purpose, auth, caching, official or not |
| 9 | [Internationalisation](Dev-09-Internationalisation) | French keys, English dictionaries, `useT()` / `t()`, adding a language |
| 10 | [Testing](Dev-10-Testing) | The pytest suite, fakes and fixtures, frontend checks, CI |
| 11 | [Release and deploy](Dev-11-Release-and-deploy) | Versioning, image publishing, Unraid template, reverse proxy, Dependabot |
| 12 | [Contributing](Dev-12-Contributing) | Issues, pull requests, code style, commit messages, security, license, credits |

## Quick orientation

```mermaid
flowchart LR
  A["frontend/src<br/>React SPA"] -->|"fetch /api/*"| B["backend/app<br/>FastAPI"]
  B --> C[("SQLite<br/>data/cinesync.db")]
  B --> D["External services<br/>TMDB, Trakt, Plex…"]
```

- New here? Read [Architecture](Dev-01-Architecture), then [Development setup](Dev-02-Development-setup).
- Fixing a sync bug? Go to [Sync engine](Dev-07-Sync-engine) and [Testing](Dev-10-Testing).
- Adding a feature end to end? [Backend](Dev-03-Backend) → [Frontend](Dev-04-Frontend) → [Internationalisation](Dev-09-Internationalisation).

## A note on language

The code comments and the server's user-facing messages are in **French**: that is the project's existing convention. The interface is translated to English on the client side (see [Internationalisation](Dev-09-Internationalisation)). This wiki is in English.

## See also

- [README (English)](https://github.com/GauffrePierre/syncine/blob/main/README.en.md) and [README (Français)](https://github.com/GauffrePierre/syncine/blob/main/README.md)
- [SECURITY.md](https://github.com/GauffrePierre/syncine/blob/main/SECURITY.md)
- [LICENSE](https://github.com/GauffrePierre/syncine/tree/main/LICENSE) (GNU AGPL-3.0)
