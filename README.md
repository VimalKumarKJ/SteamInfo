# SteamInfo

A small Express and EJS application that looks up Steam games by title and displays store information and recent news. It uses Axios for requests and renders results on the server.

## Run locally

```sh
npm install
npm start
```

Open `http://localhost:3000`. Search using an exact Steam title. Title matching is case-insensitive. The app needs outbound access to Steam’s app list, store details and news endpoints. It has no database. The repository does not track an npm lockfile.

## Request flow

- `GET /` renders the search page with data from the Steam app list.
- `POST /search` accepts a form field named `searchTerm`, resolves the app ID, fetches store details and up to six news items, and renders the result.

The prototype refetches the app list and currently uses HTTP URLs for its upstream calls. Its configured catalog endpoint returned HTTP 404 during the audit. It has no automated test suite. Validate the upstream integration and test the homepage, a title match and a missing title before sharing a demo.
