# Research: Artist Portfolio Web Application

**Created**: 2026-06-17  
**Plan Reference**: [plan.md](plan.md)  
**Status**: Complete

---

## Research Findings

### 1. Sanity CMS Schema Design for Artwork

**Decision**: Use Sanity v3 with TypeScript-first schema definitions for type safety and real-time updates.

**Rationale**: 
- Sanity provides excellent image asset management with built-in transformations
- Real-time preview and live editing aligned with artist's need for "minimal ongoing effort"
- Structured content model ensures consistency across artwork metadata
- TypeScript schema enables full IDE autocomplete and compile-time validation

**Alternatives Considered**:
- Headless CMS alternatives (Contentful, Strapi, Graphcms): Higher cost or complexity; Sanity offers better image handling
- Custom database (PostgreSQL): Would require manual image management, contradicts "easy to maintain" requirement

**Key Schema Decisions**:
- Artwork schema: `title`, `description`, `image` (asset reference), `category` (reference), `year`, `dimensions`, `medium`, `price` (optional)
- Category schema: `name`, `description`, `displayOrder`, `slug` (auto-generated)
- Artist schema: Single document pattern with `name`, `bio`, `profileImage`
- Validation: GROQ queries for data integrity, client-side validation in Sanity Studio

---

### 2. Cloudinary Image Optimization for Web

**Decision**: Use Cloudinary's URL-based transformation API with next-gen format delivery (WebP, AVIF) and responsive breakpoints.

**Rationale**:
- Cloudinary's auto-optimization delivers WebP/AVIF based on browser support without requiring middleware
- URL-based transformations enable dynamic sizing without pre-generating variants
- Automatic quality optimization balances visual fidelity with file size
- CDN ensures sub-200ms p95 latency globally
- Integrates seamlessly with Next.js Image component for best practices

**Alternatives Considered**:
- Manual image hosting: Requires pre-processing pipeline and maintenance; doesn't scale to 500+ artworks
- Vercel Blob Storage: Limited transformation capabilities; Cloudinary superior for high-quality artwork
- Sharp-based server processing: Performance bottleneck under load; CDN offloading preferred

**Implementation Strategy**:
- Store Cloudinary `public_id` in Sanity instead of full URLs
- Generate srcset URLs at build time for static pages
- Use Cloudinary's `auto_format` flag to deliver optimal format
- Quality setting: `q_auto` with `f_auto` for automatic format negotiation
- Cache headers: 31536000 (1 year) for versioned URLs to maximize browser cache hit rate

---

### 3. Next.js Performance Optimization

**Decision**: Use Incremental Static Regeneration (ISR) with Server Components for gallery pages, dynamic routes for individual artworks.

**Rationale**:
- ISR enables zero-downtime content updates: admin uploads → Sanity update → revalidate endpoint triggers rebuild
- Server Components reduce JavaScript bundle size (no hydration overhead for static content)
- Static generation ensures sub-1s response times from Vercel edge
- Dynamic routes support unlimited artworks without build-time explosion

**Alternatives Considered**:
- Full server-side rendering (SSR): Every request hits Sanity API; higher latency and cost
- Pure static (build-time generation): Can't handle dynamic content updates without redeploy
- Client-side rendering: Violates performance budget; requires JavaScript for initial render

**Implementation Strategy**:
- Gallery index (`/`): ISR with 3600s revalidation interval
- Category pages (`/[category]`): ISR with per-category revalidation
- Artwork detail (`/artwork/[id]`): On-demand ISR using `revalidatePath()`
- Admin uploads trigger `POST /api/revalidate` to bust relevant caches
- Client-side query for filtering (non-critical path) via React Query

---

### 4. Authentication for Next.js Admin

**Decision**: Use NextAuth.js with credentials provider and bcrypt password hashing for simplicity and security.

**Rationale**:
- NextAuth.js handles cookie-based sessions securely; no manual JWT implementation required
- Single-artist use case doesn't require complex RBAC; role can be implicit
- Bcrypt provides industry-standard password hashing with automatic salt management
- Integrates with Next.js middleware for protecting `/admin` routes

**Alternatives Considered**:
- JWT tokens: Requires refresh logic; NextAuth.js session approach simpler for single user
- OAuth providers (Google, GitHub): Adds external dependency; credentials simpler for dedicated artist account
- Custom session management: Introduces security risks; NextAuth.js tested and maintained

**Implementation Strategy**:
- Store artist credentials in Sanity document with bcrypt hash
- NextAuth.js CredentialsProvider validates against hashed password
- Session cookie httpOnly and secure in production
- `middleware.ts` redirects `/admin/*` to login if not authenticated
- Session expiry: 7 days (optional remember-me for longer sessions)

---

### 5. Accessibility (WCAG 2.1 AA) in Next.js + TailwindCSS

**Decision**: Semantic HTML-first approach with TailwindCSS accessibility utilities and automated testing via axe-core.

**Rationale**:
- Next.js Link and Image components handle accessibility-critical patterns (focus, alt text)
- TailwindCSS includes utilities for focus rings (`focus:ring`), high contrast modes (`dark:`)
- Automated testing catches regressions; manual testing covers keyboard and screen reader flows
- Progressive enhancement ensures gallery works without JavaScript

**Alternatives Considered**:
- UI framework (Chakra UI): Adds dependency; Tailwind + semantic HTML sufficient
- Accessibility sprints after launch: Constitutional requirement demands AA compliance from v1

**Implementation Strategy**:
- Use `<Image>` component with mandatory `alt` prop; build-time error if missing
- Gallery grid: `<ul>` for list semantics, keyboard Tab to navigate, arrow keys to select
- Color contrast: Minimum 4.5:1 for text via Tailwind contrast utilities
- Loading states: aria-busy, aria-label for screen readers
- Focus indicators: TailwindCSS focus-visible for keyboard navigation
- Form labels: Explicit `<label>` elements with `htmlFor` binding
- Testing: Cypress accessibility tests for keyboard nav, axe-core for automated checks

---

### 6. Performance Monitoring & CI/CD Gates

**Decision**: Use web-vitals library for client-side metrics, Vercel Analytics for dashboard, and GitHub Actions for CI/CD gates.

**Rationale**:
- web-vitals captures Core Web Vitals (LCP, FID, CLS) directly from real users
- Vercel Analytics provides built-in dashboards with zero additional setup
- GitHub Actions CI runs Lighthouse on every PR; fails if performance budget exceeded
- Aligns with project constitution's performance requirements

**Alternatives Considered**:
- New Relic, DataDog: Overkill for single-artist portfolio; added cost and complexity
- Manual testing: Lighthouse scores vary; automated gates enforce consistency

**Implementation Strategy**:
- CI/CD gates in GitHub Actions:
  - Bundle size check: Must stay <500KB gzipped (via `webpack-bundle-analyzer`)
  - Lighthouse score: Must pass performance audit (LCP <3s, CLS <0.1)
  - Accessibility: Must score 90+ (enforces WCAG compliance)
- Production monitoring:
  - web-vitals events sent to Vercel Analytics
  - Monthly reports on Core Web Vitals, bounce rate, conversion
  - Alerts if LCP degrades above 4s threshold
- Development:
  - Local `next/dev` includes built-in performance warnings
  - Visual regression testing via Percy or Chromatic (optional future)

---

## Architecture Decisions Summary

| Decision | Chosen | Why |
|----------|--------|-----|
| Content storage | Sanity CMS | Real-time updates, image management, TypeScript schema |
| Image optimization | Cloudinary URL-based transforms | Auto-format, CDN, <200ms latency, no pre-generation |
| Static generation | ISR (Incremental Static Regeneration) | Zero-downtime updates, fast response times |
| Authentication | NextAuth.js + Credentials | Simple, secure, no external dependencies |
| Accessibility approach | Semantic HTML + Tailwind utilities | Constitutional requirement, automated testing |
| Performance gates | GitHub Actions + Vercel Analytics | Enforce budget, real user monitoring |

---

## Dependencies Summary

**Frontend & Full-Stack**:
- Next.js 14+ (App Router, Server Components)
- React 18.2+
- TypeScript 5.x
- TailwindCSS 3.x (utility CSS)
- React Query (data fetching)
- Zod (schema validation)

**Backend & Services**:
- NextAuth.js (authentication)
- Sanity client (CMS integration)
- Cloudinary SDK (image uploads)
- bcryptjs (password hashing)

**Testing**:
- Vitest (unit tests)
- React Testing Library (component tests)
- Cypress (E2E tests)
- axe-core (accessibility testing)

**Build & DevOps**:
- Vercel (hosting, ISR support)
- GitHub Actions (CI/CD)
- ESLint + Prettier (code quality)
- webpack-bundle-analyzer (bundle size tracking)

---

## Open Questions Resolved

✅ All NEEDS CLARIFICATION markers from plan.md have been researched and resolved.

**Technical decisions are locked and ready for Phase 1 design artifacts.**
