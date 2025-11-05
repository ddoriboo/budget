# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Naver Budget V2 (네이버 가계부 V2) is an LLM-based conversational expense tracking web service that transforms traditional expense recording into natural conversations. Built with React/TypeScript frontend, NestJS backend, and Python NLP service using OpenAI GPT-4o-mini.

## Essential Commands

### Development
```bash
# Start all services via Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f           # All services
docker-compose logs -f backend   # Specific service

# Stop all services
docker-compose down

# Restart services
docker-compose restart

# Frontend development (React + Vite)
cd frontend
npm install
npm run dev         # Starts Vite dev server on port 3000

# Backend development (NestJS)
cd backend
npm install
npm run start:dev   # Starts NestJS with watch mode on port 4000

# NLP service development (Python FastAPI)
cd nlp-service
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Service URLs (Docker Compose)
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:4000
- **NLP Service**: http://localhost:8000
- **PostgreSQL**: localhost:5432
- **Redis**: localhost:6379
- **MinIO API**: http://localhost:9000
- **MinIO Console**: http://localhost:9001

### Build & Testing
```bash
# Frontend
cd frontend
npm run build      # TypeScript check + Vite build
npm run lint       # ESLint check
npm test          # Run Vitest tests
npm run test:ui   # Run Vitest with UI
npm run preview   # Preview production build locally

# Backend
cd backend
npm run build     # NestJS build
npm run test:api  # Test API endpoints via scripts

# Full system
docker-compose build
```

### Production Deployment (Railway)
```bash
# Backend deployment via Railway
cd backend && npm run start:prod

# Frontend is served as static files
cd frontend && npm run build && npm start
```

## Architecture & Key Components

### Frontend (React + TypeScript)
- **State Management**: Hybrid Zustand stores in `/frontend/src/store/` with API-first approach and localStorage fallback
- **API Integration**:
  - `/frontend/src/services/apiClient.ts` - Axios client with auth interceptors and fallback handling
  - `/frontend/src/services/openai.ts` - Direct OpenAI GPT-4o-mini integration for chat processing
  - `/frontend/src/services/chatApi.ts` - Chat-specific API calls with WebSocket support
  - `/frontend/src/services/chatOrchestrator.ts` - LLM intent-based routing system (see `LLM_ORCHESTRATION_DESIGN.md`)
  - `/frontend/src/services/intentAnalysis.ts` - Conversation intent detection
  - `/frontend/src/services/budgetService.ts` - Budget management API
  - `/frontend/src/services/chatSummaryService.ts` - Chat summary generation
  - `/frontend/src/services/authService.ts` - Authentication API calls
  - `/frontend/src/services/expenseApi.ts` - Expense CRUD operations
- **Key Pages**: Dashboard, Chat, Expenses, ExcelUpload, Reports, Settings, BudgetPlanning
- **Component Structure**: Layout components wrap pages with sidebar navigation
- **Utilities**: Helper functions in `/frontend/src/utils/`
- **Styling**: Tailwind CSS with custom Naver design system colors

### Backend (NestJS)
- **Module Architecture**: Each feature in `/backend/src/modules/`
  - auth: JWT authentication with Passport
  - chat: WebSocket + REST endpoints
  - expense: CRUD operations with confidence scoring
  - excel: File upload processing with MinIO
  - category: Hierarchical categories (parent-child)
  - user: User management and profile
  - health: Health check endpoint for Railway
- **Database**: PostgreSQL with TypeORM entities in `/backend/src/entities/`
- **DTOs**: Request/response validation in `/backend/src/dto/` with class-validator
- **Interceptors**: Located in `/backend/src/interceptors/` for error handling and logging
- **Configuration**: Environment-based config in `/backend/src/config/`
- **Scripts**: API testing scripts in `/backend/src/scripts/`
- **Seeds**: Database seeding utilities in `/backend/src/seeds/`

### NLP Service (Python FastAPI)
- **Main Entry**: `/nlp-service/main.py` (single-file application)
- **OpenAI Integration**: GPT-4o-mini for cost-efficient natural language processing
- **Redis Caching**: Results cached to optimize API calls
- **Excel Processing**: Automatic column mapping and data extraction
- **Dependencies**: Listed in `/nlp-service/requirements.txt`

### Database Schema
- **users**: User accounts with JWT auth (UUID primary keys)
- **expenses**: Income/expense records with categories and confidence scores
- **categories**: Hierarchical structure with parent-child relationships
- **chat_sessions**: Conversation history with message tracking
- **excel_uploads**: Upload tracking and processing status with JSONB metadata

## Critical Implementation Details

### OpenAI Integration
The frontend directly communicates with OpenAI API for chat processing (`/frontend/src/services/openai.ts`). Key features:
- Natural language to structured expense data conversion with GPT-4o-mini
- Date/time awareness with multiple format support and relative date parsing
- Transaction validation and confidence scoring (0-1 scale)
- Batch processing for multiple transactions in one message
- Intent analysis for routing to appropriate handlers (expense, budget, report)
- Comprehensive system prompts with Korean language support

**LLM Orchestration**: The system uses an intent-based routing architecture documented in `LLM_ORCHESTRATION_DESIGN.md`. The orchestrator analyzes user intent and routes to specialized handlers:
- Expense/Income recording
- Budget management
- Goal setting (planned)
- Analytics and insights (planned)

### Hybrid Storage Architecture
- **API-first approach**: Attempts server communication first
- **localStorage fallback**: Full functionality when offline or server unavailable
- **Seamless sync**: Automatic data reconciliation when connection restored
- **Store implementation**: See `/frontend/src/store/expenseStore.ts`

### Authentication Flow
- JWT tokens stored in localStorage (default 24h expiration, configurable via JWT_EXPIRES_IN)
- Auth interceptor in apiClient automatically attaches tokens
- Protected routes check auth state via `useAuth` hook
- Refresh mechanism for expired tokens

### Real-time Features
- Socket.io for chat interface with typing indicators
- WebSocket gateways in backend for real-time updates
- Connection management with automatic reconnection

### File Upload Processing
- Excel files uploaded to backend via multipart/form-data
- Stored in MinIO object storage
- Processed through NLP service for intelligent column mapping
- Interactive validation via chat interface with confidence scores

## Environment Variables Required

### Backend (.env)
- `OPENAI_API_KEY`: For GPT-4o-mini API access
- `DATABASE_URL`: PostgreSQL connection string
- `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`: Database credentials
- `JWT_SECRET`: Token signing secret
- `JWT_EXPIRES_IN`: Token expiration (default: 24h)
- `REDIS_URL`: Redis connection for caching
- `MINIO_ENDPOINT`, `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD`: File storage (MinIO)
- `NLP_SERVICE_URL`: URL to NLP service (default: http://localhost:8000)
- `FRONTEND_URL`: For CORS configuration
- `NODE_ENV`: development | production
- `PORT`: Backend port (default: 4000)

### Frontend (Vite)
- `VITE_OPENAI_API_KEY`: OpenAI API key for frontend direct integration
- `REACT_APP_API_URL`: Backend API URL (default: http://localhost:4000)
- `REACT_APP_WS_URL`: WebSocket URL (default: ws://localhost:4000)

See `.env.example` for complete configuration template.

## Common Development Tasks

### Adding New API Endpoints
1. Create DTO in `/backend/src/dto/` with class-validator decorators
2. Add controller method in appropriate module with decorators (@Get, @Post, etc.)
3. Implement service logic with TypeORM repository
4. Update frontend API service in `/frontend/src/services/`
5. Add utility functions or types in `/frontend/src/utils/` if needed

### Modifying Chat Processing
1. Update system prompt in `/frontend/src/services/openai.ts`
2. Adjust intent analysis in `/frontend/src/services/intentAnalysis.ts`
3. Update orchestrator routing in `/frontend/src/services/chatOrchestrator.ts`
4. Test with various Korean and English input formats
5. Verify confidence scoring accuracy

### Database Migrations
- Entities auto-sync in development mode (synchronize: true)
- For production: Generate migrations via TypeORM CLI
- Initial schema in `/database/init.sql`
- Seeding utilities available in `/backend/src/seeds/`

### Working with Hybrid Storage
1. Check `/frontend/src/store/expenseStore.ts` for implementation
2. API methods attempt server first, then fallback to localStorage
3. Data sync happens automatically on connection restore
4. Test offline mode by stopping backend service

## Railway Deployment Notes
- Backend runs on Railway with Nixpacks builder (see `nixpacks.toml`)
- Frontend built as static files and served using `serve` package
- Health check endpoint: `/api/health` (required for Railway)
- Auto-restart policy with 3 retries on failure (see `railway.json`)
- Connection pooling optimized for Railway limits (10 connections in production)
- Environment variables managed through Railway dashboard
- Frontend production port controlled by PORT env variable (default: 3000)

## Testing Strategy
- **API Testing**: Scripts in `/backend/src/scripts/test-*.ts`
- **Frontend Testing**: Vitest configuration (when implemented)
- **Manual Testing**: Use chat interface with various transaction formats
- **Load Testing**: Consider connection pooling limits on Railway