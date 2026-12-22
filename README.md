# Spotify Clone

A React demo built to sign in with Spotify, search for tracks, play a selection, and look up lyrics. The Express server exposes endpoints for token exchange (`POST /login`), token refresh (`POST /refresh`), and lyrics lookup (`GET /lyrics`).

## Run the local processes

With Node.js and npm installed, start the frontend from the repository root:

```sh
npm install
npm start
```

If the frontend's `npm start` fails with `ERR_OSSL_EVP_UNSUPPORTED` on Node.js with OpenSSL 3, the locked Webpack 4.44.2 needs the legacy provider. In a POSIX-compatible shell, retry from the repository root with this temporary workaround for the frontend command only:

```sh
NODE_OPTIONS=--openssl-legacy-provider npm start
```

In a second terminal, set `CLIENT_ID`, `CLIENT_SECRET`, and `REDIRECT_URI` in the server process environment. Keep `CLIENT_SECRET` out of frontend code and Git. From the repository root, start the server:

```sh
cd server
npm install
npm start
```

The frontend opens at [http://localhost:3000](http://localhost:3000) and calls the server at `http://localhost:3001`.

## Sign-in limitation

The frontend hard-codes a Spotify client ID in `src/Login.js` and `src/Dashbord.js` and a `http://localhost:3000` OAuth redirect in `src/Login.js`. [Spotify no longer accepts `localhost` redirect URIs](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri). Signing in with your own app requires updating the frontend client IDs and using a registered redirect URI that matches both the authorization request and the server configuration. Starting the two processes alone does not make sign-in or playback work.
