# CLAUDE.md - AI Assistant Context Guide

**Last Updated:** 2025-11-16
**Project:** Contact Monitoring Dashboard
**Version:** 1.0.0

---

## Project Overview

This is a **full-stack contact monitoring dashboard** that visualizes contact events between devices on interactive indoor venue maps. Part of a larger ecosystem alongside an Ingestion API and iOS SDK.

**Core Purpose:** Provide venue administrators with real-time visualization and analysis of device contact events, including duration, frequency, and location data on indoor maps.

---

## Repository Structure

```
contact-monitoring-dashboard/
├── client/                      # React frontend (Webpack + Ant Design)
│   ├── src/
│   │   ├── views/              # React components (RootView, ContactMap, ContactTable)
│   │   ├── http/               # ApiClient, AuthClient (Auth0 integration)
│   │   ├── static/             # Fonts, images, GeoJSON, Mapbox styles
│   │   └── config.js           # Client-side configuration
│   ├── package.json            # Frontend dependencies
│   └── webpack.config.js       # Build configuration
│
├── server/                      # Express backend (Node.js + MongoDB)
│   ├── src/
│   │   ├── models/             # MongoDB models (contact-event, device)
│   │   ├── protected-routes/   # JWT-authenticated API endpoints
│   │   ├── public-routes/      # Public routes (health, environment, static)
│   │   ├── middleware/         # Express middleware (error handling)
│   │   └── lib/                # Utilities (MongoDB connection)
│   └── package.json            # Backend dependencies
│
├── .github/workflows/           # CI/CD (GitHub Actions)
├── Dockerfile                   # Production container (multi-stage build)
├── dev.js                       # Development orchestration (concurrently)
└── package.json                 # Monorepo workspace manager
```

---

## Key Technologies

| Layer | Technologies |
|-------|-------------|
| **Frontend** | React 16.12, Ant Design 4.2, Mapbox GL 1.10, React Router 5 |
| **Backend** | Node.js 12.x, Express 4.17, MongoDB 3.5.6 |
| **Auth** | Auth0 (auth0-js 9.13.4), Passport.js, JWT |
| **Build** | Webpack 4, Babel, HappyPack, PostCSS |
| **Testing** | Jest 26.6.3 (client + server) |
| **DevOps** | Docker, GitHub Actions, Yarn workspaces |
| **Code Quality** | ESLint 7.5, Prettier 1.19, Stylelint, Husky |

---

## API Endpoints

### Protected Routes (JWT Required)

**Contact Events:** `/api/contact-events/device/:deviceId`
- `GET ?startDate=...&endDate=...&minDuration=...` - Fetch filtered contact events
- `GET /count?startDate=...&endDate=...` - Get event count for device

**Devices:** `/api/device/`
- `GET /search?venue=...&text=...` - Search devices by venue and text
- `GET /count?venue=...` - Get device count by venue
- `GET ?limit=...&offset=...&venue=...` - Paginated device list
- `GET /:deviceId` - Get device by ID
- `POST /` - ⚠️ **INCOMPLETE** (lines 123-140 in device.js)

**Map Data:** `/api/mvf-bundle/venue-slug/:venueSlug`
- `GET /` - Proxy MappedIn API for venue map bundles (Basic Auth)

### Public Routes

- `GET /api/health` - Health check
- `GET /api/environment` - Client configuration (Auth0, venues)
- Static file serving for built client assets

---

## Data Models

### Contact Event (MongoDB Collection)
```javascript
{
  deviceId: String,          // Device that detected the contact
  contactedDeviceId: String, // Device that was contacted
  timestamp: Date,           // When contact occurred
  duration: Number,          // Contact duration (seconds)
  venue: String,             // Venue slug
  location: {                // Optional location data
    latitude: Number,
    longitude: Number,
    floor: Number
  }
}
```

### Device (MongoDB Collection)
```javascript
{
  _id: ObjectId,
  deviceId: String,          // Unique device identifier
  venue: String,             // Associated venue slug
  metadata: Object           // Additional device information
}
```

---

## Environment Configuration

Required environment variables (see `.env.example`):

### Core
- `NODE_ENV` - Always "production" (even in dev mode)
- `PORT` - Server port (8080 default, incremented in dev mode)
- `APP_HOST` - Full URL for Auth0 callbacks (e.g., http://localhost:8080)
- `APP_NAME` - "Contact Monitoring Dashboard"

### Database
- `MONGO_CONNECTION_URL` - MongoDB connection string
  - ⚠️ **NOTE:** .env.example has incorrect `http://` protocol, should be `mongodb://`

### Auth0
- `AUTH0_CLIENT_ID` - From Auth0 dashboard
- `AUTH0_DOMAIN` - Your Auth0 domain
- `AUTH0_CLIENT_SECRET` - Client secret
- `AUTH0_AUDIENCE` - API identifier (e.g., "https://contact-monitoring.example.com")

### MappedIn API
- `MAPPEDIN_API_KEY` - MappedIn API credentials
- `MAPPEDIN_API_SECRET` - MappedIn API secret
- `MAPPEDIN_VENUE_SLUGS` - Comma-separated venue slugs (first is default)

---

## Development Workflow

### Initial Setup
```bash
# 1. Install dependencies
yarn

# 2. Configure environment
cp .env.example .env
# Edit .env with your credentials

# 3. Start development servers
yarn dev
# Frontend: http://localhost:8080 (webpack-dev-server + hot reload)
# Backend: http://localhost:8081 (nodemon + auto-restart)
```

### Testing
```bash
# Run all tests + linters (CI simulation)
yarn ci:test

# Individual test suites
yarn server test          # Backend tests
yarn client test          # Frontend tests

# Watch mode
yarn server test --watch
yarn client test --watch

# Linting
yarn server lint
yarn client lint
```

### Production Testing
```bash
# Build and run Docker container (recommended)
yarn docker               # Combines build + dev
yarn docker:build         # Build image only
yarn docker:dev           # Run built image

# Or manual production build
yarn client build
yarn start
```

---

## Known Issues & Technical Debt

### Critical
1. **Node 12.x EOL** - Upgrade to Node 18 LTS or 20 LTS urgently
2. **MongoDB Connection String** - .env.example uses `http://` instead of `mongodb://`
3. **Outdated Dependencies** - React 16 → 18, Webpack 4 → 5, Jest 26 → 29

### Incomplete Features
4. **Device POST Endpoint** - Partially implemented at `server/src/protected-routes/device.js:123-140`
5. **ContactTable Search** - UI exists but non-functional at `client/src/views/ContactTable/ContactTable.js`
6. **Pagination Commented Out** - In `server/src/protected-routes/contact-events.js:43-44, 104-105`
7. **User Profile Display** - TODO at `client/src/views/Topbar/TopbarUserMenu/TopbarUserMenu.js:9`

### Documentation Gaps
8. No API documentation (OpenAPI/Swagger)
9. No architecture diagrams
10. No data model schemas beyond code
11. Legacy START.md from template (should be removed)

---

## Architecture Patterns

### Frontend Architecture
- **Component Organization:** Feature-based (views/) vs utility-based (http/)
- **State Management:** React hooks (useState, useEffect) - no Redux
- **Routing:** React Router with venue slug parameter support
- **API Communication:** Centralized ApiClient with auth token injection
- **Authentication Flow:** Auth0 redirect → token storage → session management

### Backend Architecture
- **Route Organization:** Protected vs public routes separation
- **Data Access:** Direct MongoDB collection access via models
- **Middleware Stack:** Helmet → CORS → Body Parser → Passport → Routes → Error Handler
- **Error Handling:** Custom ClientError types with centralized error middleware
- **Logging:** Winston (file + console) + Morgan (HTTP requests)

### Authentication Flow
```
User → Auth0 Login → Redirect with Code →
Exchange for Tokens → Store in Session →
JWT in Authorization Header → Passport Validation →
Protected Route Access
```

---

## Testing Strategy

### Test Coverage
- **Server:** 7 test files (route tests, model tests)
- **Client:** Component and integration tests
- **CI Pipeline:** All tests + linting on every PR

### Test Patterns
```javascript
// Backend route testing
const request = require('supertest');
const app = require('../src/app');

// Frontend component testing
import { render, screen } from '@testing-library/react';
```

### Pre-commit Hooks
- Husky + lint-staged
- Auto-formats with Prettier
- Runs linters on changed files
- Prevents commits with linting errors

---

## Deployment

### Docker Production Build
```dockerfile
# Multi-stage build:
# Stage 1: Build client assets with Webpack
# Stage 2: Install production dependencies
# Stage 3: Serve static files + API with Express
```

### CI/CD Pipeline
`.github/workflows/ci.yml`:
- Triggers on PRs and master branch
- Runs on Node 12.x
- Executes `yarn ci:test` (all tests + linting)
- Build verification with `yarn client build`

### Production Considerations
- Requires reverse proxy (nginx) for SSL termination
- Node server should NOT be exposed directly to internet
- Environment variables must be injected at runtime
- MongoDB connection should use connection pooling
- Consider using PM2 or similar for process management

---

## Development Tips for AI Assistants

### When Making Changes

1. **Read First, Edit Second**
   - Always use Read tool before Edit/Write
   - Respect existing patterns and conventions
   - Maintain indentation (spaces vs tabs)

2. **Testing is Mandatory**
   - Run `yarn ci:test` before proposing changes
   - Add tests for new features
   - Update tests when modifying behavior

3. **Security Awareness**
   - Never commit Auth0 credentials or API keys
   - Validate all user inputs
   - Use parameterized queries (MongoDB injection prevention)
   - Check for OWASP Top 10 vulnerabilities

4. **Code Quality**
   - Follow ESLint/Prettier configurations
   - Write JSDoc comments for complex functions
   - Keep components focused (single responsibility)
   - Prefer small, testable functions

### Common Tasks

**Add New API Endpoint:**
1. Create route in `server/src/protected-routes/` or `server/src/public-routes/`
2. Use Celebrate for request validation
3. Access data via models in `server/src/models/`
4. Add error handling with ClientError
5. Write Jest tests
6. Update this documentation

**Add New React Component:**
1. Create in `client/src/views/[ComponentName]/`
2. Follow existing patterns (hooks, PropTypes)
3. Import from `antd` for UI elements
4. Use ApiClient for data fetching
5. Add to routing in `main.js` if needed
6. Write tests

**Database Queries:**
```javascript
// Good: Use models
const { getCollection } = require('./models/contact-event');
const events = await getCollection().find({ deviceId }).toArray();

// Bad: Direct MongoDB access outside models
```

**API Error Handling:**
```javascript
// Good: Use ClientError
const { ClientError } = require('../middleware/error-middleware');
throw new ClientError('Device not found', 404);

// Bad: Generic errors
throw new Error('Not found');
```

### File Locations Quick Reference

| Task | File Location |
|------|---------------|
| Add API route | `server/src/protected-routes/` or `server/src/public-routes/` |
| Modify data model | `server/src/models/` |
| Add React component | `client/src/views/[ComponentName]/` |
| Configure Auth0 | `client/src/http/AuthClient.js` + `.env` |
| Modify build process | `client/webpack.config.js` |
| Add dependency | `yarn client add` or `yarn server add` |
| Update environment | `.env` + `.env.example` |

---

## Recommended Next Steps

### Phase 1: Foundation (Critical)
1. Upgrade Node.js to 18.x LTS
2. Fix MongoDB connection string in .env.example
3. Update GitHub Actions to use Node 18
4. Upgrade React 16 → 18 (breaking changes likely)
5. Upgrade Webpack 4 → 5

### Phase 2: Features (High Priority)
6. Complete Device POST endpoint
7. Implement ContactTable search functionality
8. Re-enable and test pagination
9. Add user profile display from Auth0

### Phase 3: Documentation (Medium Priority)
10. Create OpenAPI/Swagger specification
11. Add architecture diagrams (Mermaid or draw.io)
12. Document MongoDB schemas
13. Remove legacy START.md file

### Phase 4: Enhancement (Nice to Have)
14. Implement E2E testing
15. Add bundle size analysis
16. Performance optimization (code splitting)
17. WCAG accessibility audit

---

## Troubleshooting

### Common Issues

**"Cannot connect to MongoDB"**
- Check `MONGO_CONNECTION_URL` uses `mongodb://` protocol (not `http://`)
- Verify MongoDB is running: `brew services start mongodb-community` (macOS)
- Check connection string format: `mongodb://localhost:27017/contact-monitoring`

**"Auth0 login redirect fails"**
- Verify "Allowed Callback URLs" includes exact URL (with/without trailing slash)
- Check `APP_HOST` matches your local URL
- Ensure only one database connection is enabled in Auth0

**"Map doesn't load"**
- Verify `MAPPEDIN_API_KEY` and `MAPPEDIN_API_SECRET` are correct
- Check venue slug exists in `MAPPEDIN_VENUE_SLUGS`
- Review network tab for 401/403 errors from MappedIn API

**"Tests fail with 'Cannot find module'"**
- Run `yarn` to ensure all dependencies are installed
- Check for mismatched Node versions (use Node 12.x)
- Clear Jest cache: `yarn server test --clearCache`

**"Docker build fails"**
- Ensure `.env` file exists (not just `.env.example`)
- Check Docker has sufficient memory allocated
- Verify no syntax errors in Dockerfile

---

## Contact & Resources

**Related Repositories:**
- [Ingestion API](https://github.com/MappedIn/contact-monitoring-ingest-api)
- [iOS SDK](https://github.com/MappedIn/contact-monitoring-ios-sdk)

**External Documentation:**
- [Auth0 Docs](https://auth0.com/docs)
- [MappedIn API Docs](https://www.mappedin.com/developers)
- [React Docs](https://react.dev)
- [Ant Design Components](https://ant.design/components/overview/)
- [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/)

**Project Maintenance:**
- Security updates: Automated via Dependabot
- Status: Maintenance mode (stable, production-ready)
- Primary focus: Security patches over new features

---

**End of CLAUDE.md** - This document should be updated whenever major architectural changes occur or new patterns are established.
