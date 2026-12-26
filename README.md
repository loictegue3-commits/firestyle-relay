# FIRESTYLE RELAY

Minimal Node.js web service for deployment on Render.

## Deploy on Render

- Runtime: Node
- Build command: `npm install`
- Start command: `npm start`

The service listens on the port provided by Render and exposes `/` and `/health`.

This is a basic HTTPS web endpoint. A Render hostname and TLS certificate do not, by themselves, provide a VPN tunnel or guarantee compatibility as an SNI for any carrier or tunneling app.
