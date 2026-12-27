# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A full-stack RSS reader with FastAPI backend and Next.js frontend, featuring Apple-inspired design, dark mode, immersive reading mode, and automatic RSS fetching.

## Development Commands

### Backend (FastAPI)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env  # Edit SECRET_KEY before running
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Create admin user:**
```bash
python create_admin.py  # Change the default password before use
```

**API Documentation:** http://localhost:8000/docs

### Frontend (Next.js 16)
```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev          # Development server
npm run build        # Production build
npm start            # Production server
```

**Frontend URL:** http://localhost:3000

## Architecture

### Backend Structure

**Layered Architecture:**
- `api/endpoints/` - REST API routes (auth, feeds, articles)
- `services/` - Business logic (RSS fetching)
- `models/` - SQLAlchemy ORM models
- `schemas/` - Pydantic validation schemas
- `core/` - Configuration, security, database, scheduler

**Key Patterns:**
- Dependency injection via FastAPI `Depends()`
- JWT authentication with `get_current_user()` dependency
- Background job scheduling with APScheduler (fetches RSS every 30 min)
- Async operations with `httpx` for HTTP requests

**Database Models:**
- `User` → `Feed` (one-to-many)
- `Feed` → `Article` (one-to-many)
- `User` ↔ `Article` (many-to-many via `UserArticle` junction table)
- Articles stored once per feed; `UserArticle` tracks per-user metadata (read/starred)

**Authentication:**
- Password hashing: SHA256 with random salt (format: "salt:hash")
- JWT tokens with HS256 algorithm
- Token stored in localStorage on frontend
- All protected endpoints use `get_current_user()` dependency

**RSS Fetching:**
- Automatic: APScheduler runs `fetch_all_feeds()` every 30 minutes
- Manual: `POST /api/feeds/{id}/refresh`
- Uses `feedparser` library to parse RSS/Atom feeds
- Duplicate detection via unique `article.link` constraint

### Frontend Structure

**Component Architecture:**
- Three-column layout: `FeedList` | `ArticleList` | `ArticleReader`
- Each component fetches its own data with SWR
- Immersive mode: Sidebars slide out on hover

**State Management:**
- **Zustand** (`lib/store.ts`): Global auth state (user, token)
- **SWR**: Server state caching with automatic revalidation
- **Local state**: UI state (selected feed/article, forms, modals)

**Theme System:**
- Three modes: light, dark, auto (follows system preference)
- Custom hook: `useTheme()` in `lib/useTheme.ts`
- CSS variables switch via `[data-theme="dark"]` attribute
- Persisted in localStorage

**API Client:**
- Centralized Axios instance in `lib/api.ts`
- Request interceptor adds JWT token automatically
- Organized by domain: `authApi`, `feedsApi`, `articlesApi`

**Hydration Safety:**
- Store uses `setHydrated()` to load localStorage only on client
- Pages check `mounted` state before accessing auth
- Prevents Next.js SSR hydration mismatches

## Design System

### Apple-Inspired Styling

**CSS Variables** (`app/globals.css`):
- All colors defined as CSS variables (e.g., `--apple-blue`, `--apple-text`)
- Light and dark mode variants
- Consistent spacing, shadows, and transitions

**Component Classes:**
- `.apple-button` - Primary action button (12px border-radius)
- `.apple-button-secondary` - Secondary button
- `.apple-input` - Text input with focus states
- `.apple-card` - Card container (12px border-radius, shadow)
- `.apple-list-item` - Interactive list item with hover

**Typography:**
- Font: `-apple-system, BlinkMacSystemFont, 'SF Pro Display'`
- Article content: 17px, line-height 1.7
- Antialiased rendering

**Icons:**
- Lucide React icon library
- Consistent sizing (14-24px)
- Color: `var(--apple-blue)` or contextual

### Article Content Rendering

**Custom Styles** (`.article-content` class):
- Comprehensive typography for HTML content
- Images: 12px border-radius, shadow, cursor pointer
- Code blocks: 12px border-radius, monospace font
- Tables: Rounded corners, striped rows
- Blockquotes: Left border, background color

**Callout Support:**
- Obsidian-style callouts: `[!note]`, `[!warning]`, `[!danger]`, etc.
- Parsed in `ArticleReader` component with regex
- Color-coded with Apple system colors
- 12px border-radius, left border accent

**Image Viewer:**
- Click any image to open full-screen viewer
- Keyboard navigation: ←/→ arrows, Esc to close
- Thumbnail strip for multi-image navigation
- Shows image captions from `<figcaption>` or `alt` text
- Download button included

### Immersive Mode

**Behavior:**
- Toggle with "Focus" button in header
- Sidebars slide to left edge (translateX(-100%))
- Floating buttons appear on left side
- Hover over buttons or edge to reveal sidebars
- Smooth 300ms transitions

## Important Implementation Details

### Backend

**Password Security:**
- Uses SHA256 with random salt (not bcrypt, despite being in requirements)
- Salt format: 16-byte hex string
- Storage format: "salt:hash"
- Located in `core/security.py`

**CORS Configuration:**
- Allows: `http://localhost:3000`, `http://127.0.0.1:3000`
- Credentials enabled
- All methods and headers allowed

**Scheduler Lifecycle:**
- Started in FastAPI lifespan context manager
- Runs `fetch_all_feeds()` on interval
- Stopped gracefully on app shutdown

### Frontend

**SSR Hydration:**
- Auth store must call `setHydrated()` before checking auth
- Pages must check `mounted` state before rendering auth-dependent content
- Never access localStorage during initial render

**SWR Cache Keys:**
- Feeds: `'feeds'`
- Articles: `['articles', feedId]`
- Call `mutate()` after mutations to refresh cache

**Theme Switching:**
- Cycles: light → dark → auto → light
- Auto mode uses `window.matchMedia('(prefers-color-scheme: dark)')`
- Applies `data-theme="dark"` to `<html>` element

**Image Click Handling:**
- `ArticleReader` uses `useRef` to access rendered content
- Queries all `<img>` elements after render
- Attaches click handlers dynamically
- Extracts captions from `<figcaption>` elements

## API Endpoints Reference

### Authentication
- `POST /api/auth/register` - Register (username, email, password)
- `POST /api/auth/login` - Login (OAuth2 FormData) → JWT token

### Feeds
- `GET /api/feeds/` - List user's feeds
- `POST /api/feeds/` - Create feed (auto-fetches articles)
- `GET /api/feeds/{id}` - Get single feed
- `PUT /api/feeds/{id}` - Update feed
- `DELETE /api/feeds/{id}` - Delete feed (cascades to articles)
- `POST /api/feeds/{id}/refresh` - Manual refresh

### Articles
- `GET /api/articles/` - List articles (query params: feed_id, is_read, is_starred, search, skip, limit)
- `GET /api/articles/{id}` - Get single article
- `POST /api/articles/{id}/read` - Mark read/unread
- `POST /api/articles/{id}/star` - Star/unstar

## Configuration

### Backend (.env)
- `DATABASE_URL` - SQLite by default, PostgreSQL supported
- `SECRET_KEY` - **Must change in production**
- `ACCESS_TOKEN_EXPIRE_MINUTES` - Default: 30
- `RSS_FETCH_INTERVAL_MINUTES` - Default: 30

### Frontend (.env.local)
- `NEXT_PUBLIC_API_URL` - Backend URL (default: http://localhost:8000)

## Common Workflows

### Adding a New API Endpoint

1. Create endpoint in `backend/app/api/endpoints/{domain}.py`
2. Add Pydantic schemas in `backend/app/schemas/{domain}.py`
3. Use `get_current_user()` dependency for protected routes
4. Include router in `backend/app/main.py`
5. Add corresponding method to `frontend/src/lib/api.ts`
6. Update TypeScript types in `frontend/src/types/index.ts`

### Adding a New Component

1. Create component in `frontend/src/components/{Name}.tsx`
2. Import Lucide icons (not emoji)
3. Use CSS variables for colors (e.g., `var(--apple-blue)`)
4. Use `.apple-*` utility classes for consistency
5. Ensure dark mode compatibility (test with theme toggle)

### Modifying Database Schema

1. Update model in `backend/app/models/{model}.py`
2. Update Pydantic schema in `backend/app/schemas/{model}.py`
3. Consider adding Alembic migration (not currently implemented)
4. Restart backend to recreate tables (SQLite only)
5. Update frontend TypeScript types

## Troubleshooting

### Backend Issues

**CORS errors:**
- Check `allow_origins` in `backend/app/main.py`
- Ensure frontend URL matches exactly

**Scheduler not running:**
- Check logs for "Scheduler started" message
- Verify `RSS_FETCH_INTERVAL_MINUTES` in .env

**Authentication failures:**
- Verify `SECRET_KEY` is set in .env
- Check token expiration time
- Ensure password hashing works (SHA256, not bcrypt)

### Frontend Issues

**Hydration errors:**
- Ensure `setHydrated()` called before auth checks
- Check `mounted` state before rendering
- Never access localStorage during initial render

**SWR not updating:**
- Call `mutate()` after mutations
- Check cache key matches between reads and writes
- Verify API response format matches TypeScript types

**Theme not applying:**
- Check `data-theme` attribute on `<html>`
- Verify CSS variables defined for both light and dark
- Ensure `useTheme()` hook called in component

**Images not clickable:**
- Verify `contentRef` attached to content div
- Check `useEffect` runs after content renders
- Ensure images have valid `src` attributes

## Notes

- Database is SQLite by default (file: `rss_reader.db` in backend directory)
- Articles are shared across users; only read/starred status is per-user
- RSS fetching is async and non-blocking
- Frontend uses client-side rendering (all pages are 'use client')
- No server-side rendering for dynamic content
- Image viewer supports keyboard navigation (←/→/Esc)
- Immersive mode uses absolute positioning with z-index layering
