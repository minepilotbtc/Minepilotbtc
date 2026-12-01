MinePilot BTC - static website deployment package

The website entry file is index.html.
Upload this ZIP to a static hosting provider such as Netlify (manual deploy / drag-and-drop upload).

Notes:
- This is a browser-only monitoring MVP; no database, login, subscriptions, or payments are configured.
- Live requests are sent from the browser to SoloPool and mempool.space public APIs.
- Hosting on HTTPS avoids the local Android content:// / file:// opening problem, but API availability and browser CORS policies still apply.
- Individual miner lookup only works for addresses with activity on SoloPool BTC. Never enter a private key or seed phrase.
