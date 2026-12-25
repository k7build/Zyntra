# Zyntra

Zyntra is a full-stack search and discovery platform. Appfinity is included as the app-launcher experience within the Zyntra platform.

## Project source

The source archive used for this project is the Zyntra source backup. It contains a React/Vite frontend and a Node.js API server, with supporting workspace packages.

## Requirements

- Node.js (use the version specified by the project configuration)
- npm
- PostgreSQL
- Required API credentials configured as environment variables

## Local development

1. Download or clone this repository.
2. Install dependencies using the repository's package manager and lockfile.
3. Configure the environment variables required by the API server and database.
4. Start the workspace using the root scripts documented in the project package files.

## Environment and secrets

Never commit real API keys, database passwords, access tokens, or private environment files. Configure secrets in your deployment provider's environment-variable settings.

## Deployment note

This application is full-stack. GitHub stores the source code; GitHub Pages alone cannot run its Node.js API or PostgreSQL database. Deploy the frontend and API to a suitable hosting provider and connect a managed PostgreSQL database.

## Appfinity

Appfinity is the app-launcher component within Zyntra, not a separate main platform.
