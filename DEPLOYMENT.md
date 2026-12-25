# Deployment checklist

Zyntra is a full-stack application. A static GitHub Pages deployment will not run its API server or database.

1. Deploy the frontend to a static/frontend host.
2. Deploy the Node.js API server to a Node-compatible host.
3. Provision PostgreSQL.
4. Set required environment variables in the host dashboard; do not commit secrets.
5. Configure the frontend API base URL to point to the deployed API.
6. Test search, AI/chat endpoints, database connectivity, and Appfinity navigation.
