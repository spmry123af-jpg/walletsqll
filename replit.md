# Wallet Management System

## Overview

A bilingual (Arabic/English) administrative dashboard for managing digital wallet information. The system provides role-based access control with two admin permission levels: full access (create, read, update, delete) and view-only access. Built as a modern single-page application with a RESTful API backend.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack:**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for lightweight client-side routing
- TanStack Query (React Query) for server state management and caching
- React Hook Form with Zod for form validation and type safety

**UI Framework:**
- shadcn/ui component library built on Radix UI primitives
- Tailwind CSS for utility-first styling with custom design system
- Material Design foundation with Linear-inspired refinement (per design_guidelines.md)
- Custom color system using CSS variables for theme flexibility
- RTL (Right-to-Left) support for Arabic language

**Design Principles:**
- Typography: Inter font family for UI, JetBrains Mono for numerical data
- Spacing: Tailwind scale-based system (8px base unit)
- Focus on data density and administrative efficiency
- Clear visual hierarchy for data-intensive tables and forms

**State Management:**
- Server state via TanStack Query with automatic cache invalidation
- Local state via React hooks and localStorage for authentication
- Form state managed by React Hook Form

**Routing Strategy:**
- Two main routes: `/` (login) and `/dashboard` (main application)
- Client-side authentication guard redirects unauthenticated users
- Simple localStorage-based session persistence

### Backend Architecture

**Server Framework:**
- Express.js with TypeScript for type safety
- ESM (ES Modules) throughout the codebase
- Custom Vite middleware integration for development HMR

**API Design:**
- RESTful endpoints under `/api` prefix
- JSON request/response format
- Standard HTTP methods (GET, POST, PUT, DELETE)
- Error responses with appropriate status codes

**Key Endpoints:**
- `GET /api/wallets` - Fetch all wallets
- `GET /api/wallets/:id` - Fetch single wallet
- `POST /api/wallets` - Create new wallet
- `PUT /api/wallets/:id` - Update wallet
- `DELETE /api/wallets/:id` - Delete wallet

**Request Validation:**
- Zod schemas shared between client and server via `shared/schema.ts`
- Runtime validation using drizzle-zod integration
- Type-safe error messages converted to user-friendly format

**Middleware Stack:**
- JSON body parsing with raw body preservation (for webhook potential)
- Request logging with timing and response capture
- CORS and security headers (implicit via Express defaults)

### Data Storage

**Database:**
- PostgreSQL via Neon serverless driver
- Connection pooling for efficient resource usage
- WebSocket support for serverless environments

**ORM Layer:**
- Drizzle ORM for type-safe database queries
- Schema-first approach with TypeScript inference
- Migration system via drizzle-kit

**Schema Design:**

**Admins Table:**
- `id` (UUID, primary key, auto-generated)
- `username` (text, unique, not null)
- `role` (text, not null) - values: 'full' or 'view'

**Wallets Table:**
- `id` (UUID, primary key, auto-generated)
- `owner_name` (text, not null)
- `wallet_number` (text, not null)
- `phone_number` (text, optional)
- `card_number` (text, optional)
- `created_at` (timestamp, auto-generated)

**Data Access Pattern:**
- Repository pattern via `DatabaseStorage` class in `server/storage.ts`
- Interface-based abstraction (`IStorage`) for potential future swapping
- All queries return typed entities matching schema definitions

### Authentication & Authorization

**Authentication Mechanism:**
- Simple username-based login (no passwords in current implementation)
- Two hardcoded admin accounts initialized on server startup:
  - `admin123mhmdalko` (full access)
  - `namemhafd` (view-only access)
- Session persistence via localStorage (client-side only)

**Authorization Strategy:**
- Role-based access control (RBAC) with two roles:
  - `full`: Complete CRUD operations
  - `view`: Read-only access to wallets
- Role enforcement at UI layer (button visibility, form access)
- Server-side validation not currently implemented (relies on client-side enforcement)

**Security Considerations:**
- No password hashing (intentional for this implementation)
- No server-side session management
- No CSRF protection
- Client-side role checking only

### External Dependencies

**Database Service:**
- Neon (serverless PostgreSQL)
- Required environment variable: `DATABASE_URL`
- Connection via `@neondatabase/serverless` package with WebSocket support

**Font Services:**
- Google Fonts for Inter and other display fonts
- Loaded via CDN in HTML head

**Development Tools:**
- Replit-specific plugins for development experience:
  - `@replit/vite-plugin-runtime-error-modal` - Error overlay
  - `@replit/vite-plugin-cartographer` - Code navigation
  - `@replit/vite-plugin-dev-banner` - Development indicator

**Build & Deployment:**
- Vite for frontend bundling
- esbuild for server bundling
- Production build outputs to `dist/` directory
- Server compiled as ESM module bundle

**No External APIs:**
- System is self-contained with no third-party API integrations
- All data operations against local PostgreSQL database
- No payment processors, SMS services, or external validation services