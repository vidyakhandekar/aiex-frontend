# Unknowns & Open Questions

During the analysis of the existing Next.js architecture, the following areas require clarification before proceeding with migration:

### 1. SEO Necessity vs. Application Reach
- Provide clarification on how crucial SEO actually is for the landing page (`/`). Right now, transitioning to a pure Vite Single Page Application (SPA) natively diminishes basic SEO crawlability. 
- *Question*: Do we need server-side rendering strictly for the landing page or are we confident placing the frontend fully behind a React SPA layer?

### 2. Next.js Edge Middlewares
- The current application relies on Next.js `middleware.ts` for route protection acting dynamically upon each request.
- *Question*: What is the preferred mechanism moving forward to replace edge-deployed middlewares? Do we want a custom unified Node Express middleware that strictly blocks unauthenticated requests, or hybrid handling via React Router `<ProtectedRoute>` elements backed by server checks?

### 3. File Uplink Strategy
- With the transition to an Express backend, file hosting handling (especially user submission images or media) is not immediately apparent in the base Next.js codebase.
- *Question*: Will file uploads route through the Express app as form-data, or upload directly (presigned URLs) from the React app directly to Supabase Storage?

### 4. Supabase Real-time and Syncing
- The `implementation-auth-db.md` specifies Postgres use case, but the extent to which real-time WebSocket subscriptions are leveraged isn't explicitly shown.
- *Question*: Are there any pages relying heavily on real-time subscriptions, and do they pose a secondary websocket hurdle across the separate Node.js architecture?

### 5. Frontend Host Configurations
- *Question*: Where is the React frontend expected to be hosted? If there are specific build environment restrictions (e.g., migrating off Vercel), this may adjust deployment Phase steps.

### 6. Existing Server Components Deep Links
- Often, Next.js server actions are tightly bound around server-only references or DB contexts mapped invisibly. 
- *Question*: Have all Next.js Server Actions been documented? Extracting them to generic REST APIs will likely balloon the number of endpoints created. 
