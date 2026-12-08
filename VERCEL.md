# Vercel deployment

This repository cannot be deployed on Vercel Hobby, or on Vercel at all, as the service it is today. This note is the outcome of checking the process against current Vercel Functions limits. No `vercel.json`, framework preset, or runtime adapter was added, because those files would not make the service work.

## How it runs today

`jsv2` is a single long-running Node.js process.

| Piece | What the repo actually does |
| --- | --- |
| Entrypoint | `app.js` (CommonJS). `package.json` `start` is `node app.js`. |
| Framework | None. Not Next.js, Express, Hono, or another preset Vercel auto-detects. |
| Build | No build script, bundler, or output directory. |
| Frontend | None. Nothing to statically export. |
| Listen | `http.createServer` plus a `ws` `WebSocket.Server` on that same server. `server.listen(process.env.PORT \|\| 11180)`. |
| HTTP | Every request returns plain text `Server is running`. That exists so Render can health-check the process. |
| WebSocket | The first binary message is checked against `process.env.UUID` (the file also contains a hardcoded fallback). The message carries a destination host and TCP port. The process opens that destination with `net.connect` and pipes bytes both ways until one side closes. |
| Filesystem | No reads or writes of application data. |
| Other env | Only `PORT` and `UUID`. No database, no secrets file beyond `.env` being gitignored. |

The `package.json` description calls this a Node.js WebSocket service for Render. Render fits it: one process stays up, binds the platform port, and holds the TCP pipe for as long as the client and the destination stay connected.

## Why Vercel does not fit

Vercel runs Node servers as [Functions on Fluid Compute](https://vercel.com/docs/functions), including programs wrapped in a `Dockerfile.vercel` container image. A container image here is still a Function. It scales to zero and uses the same duration limits. It is not a VM and it is not a Render-style always-on service.

Documented function lifetime ([max duration](https://vercel.com/docs/functions/configuring-functions/duration)):

| Plan | Default | Maximum |
| --- | --- | --- |
| Hobby | 300s | 300s. Cannot be raised. |
| Pro / Enterprise | 300s | 800s, or 1800s per function on the extended-duration beta |

[WebSockets](https://vercel.com/docs/functions/websockets) on Vercel are real: Fluid Compute can hold a `ws` connection, and the documented Node shape is `export default server` on an `http.Server` that your code does not listen on itself. The connection is still a Function invocation. Vercel closes it when the function reaches max duration. The client is expected to reconnect. A reconnect starts a new invocation. It does not keep the outbound TCP socket that `net.connect` already opened. The tunneled session ends at the cap (5 minutes on Hobby).

That is the product. The HTTP string is only a health check. Serving that string from a Function, or exporting this server so the upgrade succeeds, still drops every relayed connection at the plan maximum. Client changes would be required to re-open the destination TCP session after every cutoff. That is a different protocol than the one this process implements, and it is outside a config-only port.

Other mismatches, each smaller than the lifetime cap:

- **Entrypoint.** This file calls `server.listen` at load and exports nothing. Vercel’s Node and `ws` examples export the server and leave the listen socket to the platform. There is no framework preset to select in the import UI.
- **`PORT`.** Vercel assigns the port. Binding `11180` does not publish that port on the deployment URL.
- **Build settings.** Install can be `npm install`. There is no build command and no output directory. A static preset has nothing to publish.
- **Node.js.** New projects default to Node.js 24. Node.js 18 is unavailable, and Node.js 20 was deprecated on 2026-10-01. This code does not set `engines`. The syntax and `ws` run on current Node (checked locally with Node v22 and `ws` 8.23.1). The runtime version is not the blocker.
- **Filesystem, crons, edge.** Unused. Edge runtime would be a downgrade (no reason to set `runtime: "edge"`).
- **Body size.** Function HTTP bodies are capped at 4.5 MB. The relay is a WebSocket byte pipe rather than one HTTP body. The duration cap is what breaks sessions, including ones that stay under that size.
- **Idle scale-down.** Production container and function instances scale to zero after they are idle. A Render service stays listening between clients.

## What was changed in this branch

Documentation only. `app.js` and `package.json` are unchanged. There is no `vercel.json` and no `Dockerfile.vercel`.

A config file that only answered the health check would deploy a different, empty service. A rewrite that still called `net.connect` to a client-supplied host would keep the same Hobby cutoff.

## Environment variables

These are the variables the current process reads. They belong on the long-running host (Render today). This branch does not add a Vercel project, so there is nothing to enter in Vercel’s environment settings.

| Variable | Who sets it | Role |
| --- | --- | --- |
| `PORT` | The host (Render sets this). Local default in code is `11180`. | TCP port for `server.listen`. |
| `UUID` | You, in the host dashboard. | Compared to the id in the first WebSocket message. |

`app.js` falls back to an id baked into the source when `UUID` is unset. That value is in a public git history, so it is not a secret. Set `UUID` on the host and treat the fallback as public. Do not copy it into a Vercel project for this branch: no function here reads it.

No other env vars are referenced. No API keys, database URLs, or Vercel tokens are required to understand the gap.

## Dashboard steps that cannot be done in git

None of these make this service work on Vercel. They are listed so the import is not left half-configured by mistake.

- **Do not import this repo as a Vercel project expecting the relay to run.** Framework preset, build command, and output directory do not fix the function lifetime.
- **Custom domains** are attached in the Vercel project after a real deployment exists. There is no deployment to attach one to.
- **Secrets.** `UUID` stays on the host that actually runs `node app.js`. Putting it in Vercel does not create a listener.
- **Plan upgrades.** Pro’s 800s cap and the 1800s beta are still hard cutoffs. They are also paid features. Hobby cannot raise 300s. Neither plan is an always-on TCP service.
- **Fluid Compute, WebSocket beta/GA, and container images** are already the platform’s answer for sockets, and they still end at max duration.

## What a real port would take

The process would have to stop being a long-lived `listen` plus a raw TCP pipe, and clients would have to accept that every session is destroyed at the plan maximum and must be rebuilt from scratch. That is a product change, not a Vercel config change. This branch stops there.

Keep running `npm start` on a host that supervises a normal Node process and lets the socket live until the client or the destination closes it.

## Local checks

On this branch, with Node v22.23.5:

- `node --check app.js` — syntax ok
- `npm install` — installs `ws` (resolved 8.23.1 here)
- There is no `build` script, so `npm run build` does not apply
- `vercel build` was not run. There is no project config to build, and this environment was not logged into a Vercel account. A build would not produce a working relay.
