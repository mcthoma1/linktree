# Rails 8 Learning App

> **Status:** in progress • Built on **Ruby 3.3.5** and **Rails 8.0.x** (development on macOS)

---

## Why this repo exists

This repo shows pragmatic experience in:

- **Software development:** turning requirements into working features (CRUD, routes, controllers, views).
- **Relational databases:** using Active Record, migrations, and SQL via SQLite/PostgreSQL.
- **Web fundamentals:** HTML, CSS, and JavaScript in a Rails app (server-rendered UI; Hotwire via Turbo/Stimulus through import maps).
- **Ruby on Rails:** modern Rails 8 conventions and tooling.

I’m keeping the code and commit messages straightforward so reviewers can follow what I learned step by step.

---

## What this project includes

- Basic **MVC** structure with a couple of CRUD resources (generated via Rails scaffolds).
- **Migrations & schema** management; seed data for quick local setup.
- **Server-rendered views** (ERB), with Turbo/Stimulus available via import maps (no Node build step required).
- Simple validations, flash messages, and basic layouts/partials.

> This app is intentionally small; it’s a learning vehicle. See the roadmap for what I’ll add next.

---

## Tech stack

- **Ruby**: 3.3.5 (managed with asdf)
- **Rails**: 8.0.x (full-stack web framework)
- **Database**: SQLite for dev; optional PostgreSQL
- **JavaScript**: Import maps (Turbo + Stimulus available by default)
- **OS**:
