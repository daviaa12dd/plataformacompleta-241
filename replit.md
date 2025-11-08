# ExecutiveAI Pro - Business Management SaaS Platform

## Project Overview
Full-stack SaaS platform with AI integration, Executive Dashboard, WhatsApp Business API, Notion-style Workspace, and comprehensive business management tools.

**Status:** ✅ Running in Production Mode  
**Last Updated:** November 8, 2025  
**Platform:** Optimized for Replit

## Quick Start

### Login Credentials
- **Email:** daviemericko@gmail.com
- **Password:** 123456

### Commands
```bash
npm run dev              # Start development server (port 5000)
npm run build            # Build for production
npm start                # Start production server
npm run db:push          # Sync database schema
```

## Architecture

### Tech Stack
**Frontend:**
- React 18 + TypeScript + Vite
- Tailwind CSS + Radix UI + Shadcn/ui
- React Query (TanStack)
- Wouter (routing)

**Backend:**
- Express.js + TypeScript (integrated with Vite)
- PostgreSQL (Replit Database) + Drizzle ORM
- JWT + Sessions for authentication
- Multi-tenant support

**Integrations:**
- Supabase (12 tables auto-connected)
- Google Calendar
- WhatsApp Business (Evolution API)
- Pluggy Banking (200+ Brazilian banks)
- N8N (file processing with OCR)
- PWA capabilities

### Project Structure
```
├── src/                    # Frontend React app
│   ├── platforms/          # Desktop/Mobile platforms
│   ├── components/         # UI components
│   └── hooks/              # React Query hooks
├── server/                 # Backend Express API
│   ├── routes/             # API endpoints
│   ├── lib/                # Utilities
│   ├── formularios/        # Forms platform
│   └── index.ts            # Server entry point
├── shared/                 # Shared types
│   └── db-schema.ts        # Drizzle schema
└── public/                 # Static assets
```

## Replit Configuration

### Environment Setup
The project is configured to run seamlessly on Replit:

1. **Workflow:** "ExecutiveAI Pro"
   - Command: `npm run dev`
   - Port: 5000 (configured for webview)
   - Runs integrated Express + Vite server

2. **Required Secrets:**
   - ✅ `JWT_SECRET` - JWT authentication key
   - ✅ `REACT_APP_SUPABASE_URL` - Supabase project URL
   - ✅ `REACT_APP_SUPABASE_ANON_KEY` - Supabase public key
   - ✅ `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)

3. **Optional Secrets** (configure via UI at `/configuracoes`):
   - Google Calendar API
   - WhatsApp Evolution API
   - Pluggy Banking
   - Sentry, Resend, Redis

### Deployment Configuration
- **Type:** VM (persistent server)
- **Build:** `npm run build`
- **Run:** `npm start`
- **Port:** 5000

## Current State

### ✅ Successfully Configured
- All dependencies installed (883 packages)
- Database schema synchronized
- Supabase connected (12/12 tables verified)
- Vite development server running
- Express backend running on port 5000
- Background job queues initialized
- Default labels seeded in database
- PWA service worker registered
- Biometric authentication support enabled

### 🔌 Supabase Auto-Connection
The system automatically connects to all 12 Supabase tables:

**Workspace (3/3):**
- workspace_pages
- workspace_databases
- workspace_boards

**Forms (2/2):**
- forms
- form_submissions

**Product (5/5):**
- products
- suppliers
- resellers
- categories
- print_queue

**Billing (1/1):**
- files

**Dashboard (1/1):**
- dashboard_completo_v5_base

### 🎯 Available Features
1. **Dashboard Executivo** - Real-time metrics and analytics
2. **Google Calendar Integration** - Automatic sync
3. **Biometric Authentication** - Fingerprint/face login
4. **Workspace (Notion-style)** - Rich editor, databases, kanban boards
5. **Pluggy Banking** - Integration with 200+ Brazilian banks
6. **File Management** - Upload with OCR via N8N
7. **PWA** - Installable app with push notifications
8. **WhatsApp Business** - Messages via Evolution API
9. **Forms Platform** - Lead capture and qualification
10. **Multi-tenant** - Support for multiple organizations

## Important Notes

### Development
- Server automatically restarts on file changes
- Vite provides fast HMR (Hot Module Replacement)
- All API routes are prefixed with `/api/`
- Frontend proxies to backend via Vite middleware

### Security
⚠️ **Production Checklist:**
1. Change JWT_SECRET to a secure random value
2. Change default login credentials
3. Enable HTTPS
4. Configure CORS properly
5. Review and update SESSION_SECRET

### Background Jobs
The system runs 4 background job queues:
- `emails` - Email sending
- `analytics` - Event tracking
- `notifications` - Push notifications
- `data-processing` - File processing

### Monitoring
- Limit monitor checks Redis and Supabase bandwidth every 5 minutes
- Sentry integration available (configure in secrets)
- Logs available via workflow console

## Troubleshooting

### App not loading
```bash
npm run dev
# Check logs in Replit console
```

### Database errors
```bash
npm run db:push --force
```

### Port already in use
- Stop the workflow and restart it
- Check that no other process is using port 5000

### Supabase connection issues
- Verify secrets are correctly set
- Check Supabase dashboard for project status
- Review auto-connection logs on startup

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/biometric/register-start` - Register biometric
- `POST /api/biometric/verify` - Verify biometric

### Features
- `GET /api/dashboard/metrics` - Dashboard metrics
- `GET /api/clients` - Client management
- `GET /api/workspace/pages` - Workspace pages
- `GET /api/workspace/boards` - List all workspace boards
- `POST /api/workspace/boards/:boardId/import-page` - Import page to board as card
- `GET /api/pluggy/transactions` - Banking transactions
- `GET /api/evolution/qrcode` - WhatsApp QR code
- `GET /health` - Health check

## Recent Changes
- **2025-11-08 (Evening):** Workspace Export Enhancement
  - ✨ NEW: Export pages to boards directly from workspace
  - Created ExportOptionsDialog component with dual export options
  - Added API endpoints: GET /api/workspace/boards and POST import-page
  - Pages can now be downloaded as JSON OR moved to a board as a card
  - Automatic list creation ("Importados") if board is empty
  - Full integration with React Query for real-time board selection

- **2025-11-08:** Initial import and setup on Replit
  - Restored dependencies via `restaurar-apos-importar.sh`
  - Configured all required secrets
  - Verified Supabase connection (12/12 tables)
  - Set up workflow for development
  - Configured deployment for VM
  - Confirmed application running successfully

## User Preferences
- Platform: Replit
- Language: Portuguese (Brazilian)
- Authentication: Multi-tenant with biometric support
- Database: PostgreSQL (Replit) + Supabase sync
