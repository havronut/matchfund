# MatchFund

Front end of MatchFund, built in 36 hours at START Hack 2024 for the SIX challenge: a SvelteKit app that
helps non-expert investors find ESG funds that match what they care about.

Live demo: https://havronut.github.io/matchfund/

The data pipeline (Python + OpenAI) is not part of this repository; the app ships the processed data as
`sveltekit/src/lib/collections.json`.

## Run locally

```sh
cd sveltekit
npm ci
npm run dev
```

Pushing to `main` builds and deploys to GitHub Pages (`.github/workflows/deploy.yml`).
