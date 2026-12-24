# SongDrop Socket Server

Socket.IO relay for SongDrop's live screens. A browser sends an event and the server passes it on to every connected client, which keeps only the events for its own gig (`concert_id`) or user (`user_id`). WordPress pushes support replies and notifications through `POST /emit`.

## Run

```bash
npm install
npm run dev     # nodemon
npm start       # production
```

Needs Node 18 or newer (the server runs Node 20).

## Configuration (`.env`, not in git)

| Name | What it is |
|---|---|
| `HTTP_PORT` (or `PORT`) | Port to listen on. Default 3000. |
| `SOCKET_PATH` | Socket.IO path. Default `/sd-socket/`. LiteSpeed serves dotted paths such as `/socket.io/` as files, so the path has no dot. |
| `SOCKET_KEY` | Shared secret for `POST /emit`. When it is set, requests without a matching `x-socket-key` header get 401. WordPress sends the same value from `SD_SOCKET_KEY`, so set it on both sides together, WordPress first. |

Allowed browser origins are listed in `index.js` (`allowedOrigins`).

## Endpoints

- `GET /`: plain text check.
- `GET /health`: status, uptime, connection count, socket path.
- `POST /emit` `{ event, data }`: WordPress only. Allowed events are `support-update-res` and `notification-res`.

## Events relayed

| Client sends | Everyone receives |
|---|---|
| `guest-request` | `update-songs` |
| `refresh-songs` | `refresh-songs-req` |
| `sent-by-player-req` | `sent-by-player-res` |
| `play-song-req` | `play-song-res` |
| `refund-song-req` | `refund-song-res` |
| `substitute-song-req` | `substitute-song-res` |
| `end-concert-req` | `end-concert-res` |
| `concert-update` | `concert-update-res` |
| `credits-info-req` | `credits-info-res` |
| `test-req` | `test-res` |
| `send-admin-reg-req` | `send-admin-reg-res` |
| `phrase-req` | `phrase-res` |
| `stop-song-req` | `stop-song-res` |
| `option-update-req` | `option-update-res` |
| `event-type-update-req` | `event-type-update-res` |
| `community-update-req` | `community-update-res` |

The server sends `welcome` on connect.

## Deploy

```bash
npm run deploy
```

`deploy.sh` copies the code to `socket-server:/home/socket/live/songdrop-socket-server` (keeping the server's `.env`), runs `npm install --omit=dev`, and restarts it under PM2 as `index`. Then it checks `/`, `/health` and the socket handshake.

On that server the SSH login sees a different view of `/home/socket` from the PM2 daemon started in August 2025. That daemon runs the app as `songdrop-ws` from `/home/socket/songdrop-socket-server`, the same folder the SSH view calls `live/songdrop-socket-server`, and the SSH `pm2` command cannot reach it. When `deploy.sh` kills the old process, that daemon starts it again on the new code. The `index` entry the script starts under the SSH view's PM2 then finds port 3000 taken and shows "errored". That is expected while `songdrop-ws` is running. Check `/health` (uptime back near zero) to confirm a deploy.

The browser app connects by long-polling only (LiteSpeed does not pass WebSocket upgrades through), so test with `transports: ['polling']`.

- Production: https://socket.felixandfingers.com (`/health`)
- Staging: Render, `songdrop-socket-server-10tb.onrender.com`
