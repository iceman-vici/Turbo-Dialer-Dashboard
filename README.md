# Turbo Dialer Dashboard

Combined application featuring:
- **Landing Page (/)** - Autodialer interface for call center operations
- **Admin Dashboard (/app)** - Administrative dashboard for managing agents, calls, and analytics

## Project Structure

```
Turbo-Dialer-Dashboard/
├── autodialer/          # Landing page - Autodialer React app
│   ├── src/
│   ├── package.json
│   └── vite.config.js
├── admin-dashboard/     # Admin dashboard
│   ├── frontend/        # React frontend
│   └── backend/         # Node.js/Express backend
├── docker-compose.yml
└── README.md
```

## Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/iceman-vici/Turbo-Dialer-Dashboard.git
cd Turbo-Dialer-Dashboard
```

2. Install dependencies for all projects:
```bash
# Autodialer (Landing Page)
cd autodialer && npm install

# Admin Dashboard Frontend
cd ../admin-dashboard/frontend && npm install

# Admin Dashboard Backend
cd ../backend && npm install
```

3. Configure environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Start development servers:
```bash
# Terminal 1: Autodialer (Landing Page at http://localhost:5173)
cd autodialer && npm run dev

# Terminal 2: Admin Dashboard Frontend (http://localhost:5174)
cd admin-dashboard/frontend && npm run dev

# Terminal 3: Backend API (http://localhost:3000)
cd admin-dashboard/backend && npm run dev
```

## Deployment

### Using Docker
```bash
docker-compose up -d
```

### Manual Deployment

1. Build the Autodialer:
```bash
cd autodialer && npm run build
```

2. Build the Admin Dashboard:
```bash
cd admin-dashboard/frontend && npm run build
```

3. Deploy the backend:
```bash
cd admin-dashboard/backend && npm start
```

## Features

### Autodialer (Landing Page)
- Dialpad CTI integration
- Lead queue management
- Call disposition tracking
- Timezone restriction compliance
- Real-time WebSocket updates

### Admin Dashboard
- Agent management
- Call reports and analytics
- Lead management
- Airtable sync integration
- User authentication

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, Ant Design
- **Backend:** Node.js, Express, Sequelize
- **Database:** PostgreSQL
- **Integrations:** Dialpad API, Airtable API

## License

Private - All rights reserved
