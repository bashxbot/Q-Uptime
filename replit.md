# Uptime Kuma

A self-hosted monitoring tool that helps you track the uptime of your websites, APIs, and services.

## Overview
- **Version**: 2.0.2
- **Stack**: Node.js backend with Vue.js frontend
- **Database**: SQLite (stored in `./data/`)
- **Port**: 5000

## Project Structure
- `server/` - Backend Node.js server
- `src/` - Frontend Vue.js source code
- `dist/` - Built frontend assets
- `data/` - Database and configuration (gitignored)
- `config/` - Configuration files including Vite config

## Running the Project
The application runs via the "Uptime Kuma" workflow which executes `npm run start`.

For development with hot-reload, you can run `npm run dev`, but this requires running both frontend (port 5000) and backend (port 3001) which may have proxy issues in cloud environments.

## Environment Variables
- `UPTIME_KUMA_PORT` - Server port (default: 5000)
- `UPTIME_KUMA_HOST` - Server host (default: 0.0.0.0)
- `UPTIME_KUMA_WS_ORIGIN_CHECK` - WebSocket origin check (set to "bypass" for cloud environments)
- `UPTIME_KUMA_DISABLE_FRAME_SAMEORIGIN` - Allows embedding in iframes

## Build Commands
- `npm run build` - Build frontend assets
- `npm run start` - Start production server
- `npm run dev` - Start development server with hot-reload

## Database
The application uses SQLite by default. The database file is stored at `./data/kuma.db` and the configuration is in `./data/db-config.json`.

## Deployment
Configured for VM deployment (always-on) which is required for:
- Continuous monitoring of services
- Maintaining persistent connections
- Background job scheduling

## First Setup
When first accessing the application, you'll be prompted to create an admin account.
