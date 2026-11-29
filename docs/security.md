# Security

This repository is public. Never commit:
- Notion integration tokens or database credentials
- FlowSavvy API keys
- Real `.env` files
- Personal task exports, task descriptions, or private screenshots
- LM Studio credentials

Use environment variables or a local untracked `.env`. Share only the necessary Notion database with the internal integration and grant the minimum permissions required.

Keep LM Studio bound to loopback. Do not configure router port forwarding or public tunnels to the local model server.

Use synthetic fixtures for tests and redact logs. Do not log task bodies, tokens, request headers, or other private data.

If a token is accidentally committed, revoke it immediately. Deleting the latest file is not sufficient because it may remain in Git history.
