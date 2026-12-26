<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Silence icon"></p>

<div align="center">

# Silence

An article catalogue with search, filters and editing, built with Next.js, Prisma and PostgreSQL.

[What it does](#what-it-does) · [How it works](#how-it-works) · [Run it](#run-it)

</div>

## What it does

- Lists articles with a name, description, price and categories, 40 per page.
- Searches by name, filters by category and maximum price, and sorts by price.
- Adds new articles and edits existing ones.

## How it works

1. The home page reads the filters from the URL and queries the database on the server.
2. The add form sends `POST /api/articles`.
3. The edit page sends `PATCH /api/articles/:id`.

## Run it

Set `DATABASE_URL` to a PostgreSQL database in `.env`, then:

```bash
npm install
npx prisma migrate deploy
npm run dev
```

Open <http://localhost:3000>. [`scripts/seed.js`](scripts/seed.js) generates sample articles; it expects the categories to exist already.
