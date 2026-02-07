# Release Monitor

A tool that monitors release channels of different software for updates. Get notified when new versions are available across your favorite tools, libraries, and applications.

## Features

- **Multi-Platform Monitoring**: Track releases from GitHub, npm, PyPI, Docker Hub, and more
- **Custom Notifications**: Email, webhook, Slack, Discord alerts
- **Release Notes Parsing**: Automatically extract changelog highlights
- **Semantic Versioning Support**: Smart version comparison
- **Watch Lists**: Organize software by project/category
- **Self-Hosted**: Runs entirely on your infrastructure

## Supported Sources

- GitHub Releases
- npm Registry
- PyPI
- Docker Hub
- GitLab Releases
- Custom RSS feeds

## Tech Stack

- **Backend**: Node.js 20+, Express, TypeScript
- **Database**: PostgreSQL + Prisma
- **Frontend**: React 18, Vite 5
- **Queue**: Redis + BullMQ

## Quick Start

```bash
# Clone and setup
git clone https://github.com/yourusername/release-monitor.git
cd release-monitor

# Backend setup
cd backend
npm install
cp .env.example .env
npm run dev

# Frontend setup (new terminal)
cd ../frontend
npm install
npm run dev
```

## Configuration

See `.env.example` for configuration options.

## License

MIT
