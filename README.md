# Spotify Clone

A React demo built to sign in with Spotify, search for tracks, play a selection, and look up lyrics. The Express server exposes endpoints for token exchange (`POST /login`), token refresh (`POST /refresh`), and lyrics lookup (`GET /lyrics`).

## Run the local processes

With Node.js and npm installed, start the frontend from the repository root:

```sh
npm install
npm start
```

From the repository root in a second terminal, start the server:

```sh
cd server
npm install
npm start
```

The frontend opens at [http://localhost:3000](http://localhost:3000) and calls the server at `http://localhost:3001`. The server reads `CLIENT_ID`, `CLIENT_SECRET`, and `REDIRECT_URI` from its environment; it loads `server/.env` when started from `server/`. Keep the client secret on the server and out of Git.

## Sign-in limitation

The frontend hard-codes a Spotify client ID in `src/Login.js` and `src/Dashbord.js` and a `http://localhost:3000` OAuth redirect in `src/Login.js`. [Spotify no longer accepts `localhost` redirect URIs](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri). Signing in with your own app requires updating the frontend client IDs and using a registered redirect URI that matches both the authorization request and the server configuration. Starting the two processes alone does not make sign-in or playback work.
