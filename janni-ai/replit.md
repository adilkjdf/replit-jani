# Student AI Companion

## Overview
A full-stack web application built with React, Vite, and Express that serves as an AI-powered student companion. The application helps students manage tasks, courses, notes, calendars, and timetables with AI assistance.

## Project Architecture

### Frontend
- **Framework**: React 18.3 with TypeScript
- **Build Tool**: Vite 7.1.7
- **UI Library**: Radix UI components with Tailwind CSS
- **Routing**: React Router DOM
- **State Management**: React Context API with custom providers
- **Port**: 5000 (configured for Replit environment)
- **Host**: 0.0.0.0 with allowed hosts wildcard for proxy support

### Backend
- **Framework**: Express 5.1
- **Language**: TypeScript
- **Port**: 8787 (localhost only)
- **Database**: JSON file-based storage (backend/data/tasks.json)
- **API Routes**: Mounted at `/api`
- **Development Server**: ts-node-dev with hot reload

### Key Features
- Task management with filtering, sorting, and bulk operations
- Course management and tracking
- Notes creation and viewing
- Calendar and event management
- Timetable scheduling
- AI-powered task assistance and query parsing
- Active hours tracking and analytics

## Project Structure
```
/
├── frontend/               # Frontend React application
│   ├── src/               # React source code
│   │   ├── components/    # Reusable UI components
│   │   ├── contexts/      # React Context providers
│   │   ├── hooks/         # Custom React hooks
│   │   ├── lib/           # Utility libraries
│   │   ├── pages/         # Page components
│   │   ├── services/      # AI and API services
│   │   └── utils/         # Helper functions
│   ├── public/            # Static assets
│   ├── vite.config.ts     # Vite configuration
│   ├── tailwind.config.ts # Tailwind CSS config
│   ├── tsconfig.json      # TypeScript config
│   └── package.json       # Frontend dependencies
├── backend/               # Backend Express application
│   ├── src/
│   │   ├── index.ts       # Main server file
│   │   ├── store.ts       # File-based storage
│   │   └── types.ts       # TypeScript types
│   ├── data/              # JSON data storage
│   ├── tsconfig.json      # Backend TypeScript config
│   └── package.json       # Backend dependencies
└── package.json           # Root workspace orchestrator
```

## Development Setup

### Workspace Structure
The project uses npm workspaces to manage frontend and backend as separate packages. The root package.json orchestrates both applications.

### Running Locally
Install dependencies and run both frontend and backend:
```bash
npm install
npm run dev
```

This command starts:
- Frontend dev server on port 5000 (Vite)
- Backend API server on port 8787 (Express)

### Individual Commands
- `npm run dev` - Start both frontend and backend concurrently
- `npm -w frontend run dev` - Start only frontend
- `npm -w backend run dev` - Start only backend
- `npm run build` - Build frontend for production
- `npm run preview` - Preview frontend production build

## Deployment Configuration
- **Type**: Autoscale
- **Build**: `npm run build`
- **Run**: Starts backend and serves frontend preview on port 5000

## API Endpoints

### Task Management
- `GET /api/tasks` - List tasks with optional filters
- `POST /api/tasks` - Create new task
- `PATCH /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task
- `POST /api/tasks/bulk` - Bulk operations on tasks
- `GET /api/tasks/analytics` - Get task analytics

### Health Check
- `GET /api/health` - API health status
- `GET /api` - API root

### Admin
- `POST /api/admin/set-llm-key` - Set LLM API key (requires ADMIN_TOKEN)

## Environment Variables
- `PORT` - Backend server port (default: 8787)
- `ADMIN_TOKEN` - Admin authentication token for sensitive operations
- `LLM_API_KEY` - API key for AI features (stored in backend/.env)

## Dependencies

### Frontend (Main)
- React ecosystem (react, react-dom, react-router-dom)
- UI Components (Radix UI, Lucide React icons)
- Forms (react-hook-form, zod validation)
- Data visualization (recharts)
- PDF viewing (pdfjs-dist)
- Styling (Tailwind CSS with animations)
- State/Data (TanStack Query)

### Backend
- express - Web framework
- cors - CORS middleware
- zod - Schema validation
- ts-node-dev - TypeScript development
- morgan - HTTP logging
- dotenv - Environment variables

## Recent Changes
- 2025-10-01: Project reorganization into frontend/backend structure
  - Reorganized project into separate frontend/ and backend/ folders
  - Implemented npm workspaces for better package management
  - Updated all configuration files and build scripts
  - Maintained Vite configuration with port 5000 and allowedHosts: true
  - Updated deployment configuration for new structure
  
- 2025-10-01: Initial Replit environment setup
  - Configured Vite to use port 5000 with 0.0.0.0 host
  - Added allowedHosts for Replit proxy compatibility
  - Installed backend dependencies
  - Set up concurrent frontend/backend workflow
  - Configured deployment settings for autoscale

## Notes
- Frontend proxies `/api` requests to backend at `http://localhost:8787`
- Backend uses file-based JSON storage (no external database required)
- AI features require LLM_API_KEY to be configured via admin endpoint
- The application is fully configured for the Replit environment with proper host and port settings
