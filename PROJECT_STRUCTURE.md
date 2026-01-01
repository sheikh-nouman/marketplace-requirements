# Project Structure Guide

This document outlines the recommended project structure for both platforms.

---

## Recommended Structure

### Monorepo Approach (Recommended)

```
marketplace-platforms/
├── .github/
│   └── workflows/
│       ├── ci.yml              # CI/CD pipeline
│       └── deploy.yml          # Deployment workflows
│
├── apps/
│   ├── website1-b2b/          # B2B Platform (Next.js)
│   │   ├── app/               # Next.js App Router
│   │   │   ├── (auth)/
│   │   │   │   ├── login/
│   │   │   │   └── register/
│   │   │   ├── (dashboard)/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── products/
│   │   │   │   ├── inquiries/
│   │   │   │   └── company-profile/
│   │   │   ├── products/
│   │   │   │   ├── [id]/
│   │   │   │   └── page.tsx
│   │   │   ├── categories/
│   │   │   ├── api/           # Next.js API routes (if needed)
│   │   │   ├── layout.tsx
│   │   │   └── page.tsx
│   │   ├── components/
│   │   │   ├── common/        # Platform-specific common components
│   │   │   ├── layout/
│   │   │   ├── product/
│   │   │   └── inquiry/
│   │   ├── lib/
│   │   │   ├── api.ts         # API client
│   │   │   ├── auth.ts        # Auth utilities
│   │   │   └── utils.ts
│   │   ├── hooks/
│   │   ├── store/             # Zustand stores
│   │   ├── types/
│   │   ├── public/
│   │   ├── styles/
│   │   ├── .env.local
│   │   ├── next.config.js
│   │   ├── tailwind.config.js
│   │   └── package.json
│   │
│   ├── website2-b2c/          # B2C Platform (Next.js)
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   ├── (shop)/
│   │   │   │   ├── products/
│   │   │   │   ├── categories/
│   │   │   │   ├── search/
│   │   │   │   └── cart/
│   │   │   ├── wishlist/
│   │   │   └── ...
│   │   ├── components/
│   │   ├── lib/
│   │   ├── hooks/
│   │   ├── store/
│   │   └── ...
│   │
│   └── admin-panel/           # Admin Panel (Next.js or separate)
│       ├── app/
│       │   ├── (admin)/
│       │   │   ├── dashboard/
│       │   │   ├── products/
│       │   │   ├── users/
│       │   │   ├── orders/
│       │   │   ├── inquiries/
│       │   │   └── settings/
│       │   └── ...
│       └── ...
│
├── packages/
│   ├── shared/                # Shared code
│   │   ├── components/        # Shared React components
│   │   │   ├── ui/            # Base UI components (buttons, inputs)
│   │   │   ├── layout/
│   │   │   └── product/
│   │   ├── types/             # Shared TypeScript types
│   │   │   ├── product.ts
│   │   │   ├── user.ts
│   │   │   └── api.ts
│   │   ├── utils/             # Shared utilities
│   │   │   ├── format.ts
│   │   │   ├── validation.ts
│   │   │   └── constants.ts
│   │   ├── config/            # Shared configuration
│   │   └── package.json
│   │
│   └── api-client/            # Shared API client
│       ├── src/
│       │   ├── client.ts
│       │   ├── endpoints/
│       │   └── types.ts
│       └── package.json
│
├── services/
│   ├── api/                   # Backend API
│   │   ├── src/
│   │   │   ├── config/
│   │   │   │   ├── database.ts
│   │   │   │   ├── redis.ts
│   │   │   │   └── env.ts
│   │   │   ├── middleware/
│   │   │   │   ├── auth.ts
│   │   │   │   ├── error-handler.ts
│   │   │   │   ├── rate-limit.ts
│   │   │   │   └── validator.ts
│   │   │   ├── routes/
│   │   │   │   ├── auth/
│   │   │   │   │   ├── login.ts
│   │   │   │   │   ├── register.ts
│   │   │   │   │   └── refresh.ts
│   │   │   │   ├── products/
│   │   │   │   │   ├── index.ts
│   │   │   │   │   ├── [id].ts
│   │   │   │   │   └── search.ts
│   │   │   │   ├── inquiries/    # B2B only
│   │   │   │   ├── cart/         # B2C only
│   │   │   │   ├── wishlist/     # B2C only
│   │   │   │   ├── admin/
│   │   │   │   └── health.ts
│   │   │   ├── services/
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── product.service.ts
│   │   │   │   ├── user.service.ts
│   │   │   │   └── email.service.ts
│   │   │   ├── controllers/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── product.controller.ts
│   │   │   │   └── ...
│   │   │   ├── models/        # Prisma models (if needed)
│   │   │   ├── validators/
│   │   │   │   ├── auth.validator.ts
│   │   │   │   └── product.validator.ts
│   │   │   ├── utils/
│   │   │   │   ├── logger.ts
│   │   │   │   ├── errors.ts
│   │   │   │   └── helpers.ts
│   │   │   ├── jobs/          # Background jobs (BullMQ)
│   │   │   │   └── email.job.ts
│   │   │   ├── app.ts         # Express app setup
│   │   │   └── server.ts      # Server entry point
│   │   ├── prisma/
│   │   │   ├── schema.prisma
│   │   │   └── migrations/
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── integration/
│   │   │   └── e2e/
│   │   ├── .env
│   │   ├── .env.example
│   │   ├── tsconfig.json
│   │   └── package.json
│   │
│   └── worker/                # Background job worker (optional)
│       ├── src/
│       │   ├── jobs/
│       │   └── index.ts
│       └── package.json
│
├── infrastructure/
│   ├── docker/
│   │   ├── Dockerfile.api
│   │   ├── Dockerfile.frontend
│   │   └── docker-compose.yml
│   ├── terraform/             # Infrastructure as Code (optional)
│   │   └── ...
│   └── kubernetes/            # K8s configs (Phase 2)
│       └── ...
│
├── docs/
│   ├── api/                   # API documentation
│   │   └── openapi.yaml
│   ├── architecture/
│   └── guides/
│
├── scripts/
│   ├── setup.sh
│   ├── migrate.sh
│   └── deploy.sh
│
├── .gitignore
├── .eslintrc.js
├── .prettierrc
├── package.json               # Root package.json (workspace)
├── pnpm-workspace.yaml        # or npm/yarn workspace
├── tsconfig.json              # Root TypeScript config
└── README.md

```

---

## Alternative: Separate Repositories

If not using monorepo:

```
website1-b2b/
├── frontend/                  # Next.js app
└── backend/                   # API (if separate)

website2-b2c/
├── frontend/
└── backend/

api-service/                  # Shared API
admin-panel/
```

**Recommendation:** Use monorepo for Phase 1, split later if needed.

---

## Key File Explanations

### Frontend Structure

#### `app/` Directory (Next.js App Router)
- Routes are defined by folder structure
- `page.tsx` = route component
- `layout.tsx` = layout wrapper
- `(auth)` = route groups (not in URL)
- `api/` = API routes (if using Next.js API)

#### `components/`
- Reusable React components
- Platform-specific components here
- Shared components in `packages/shared/components/`

#### `lib/`
- Utility functions
- API client instances
- Configuration

#### `hooks/`
- Custom React hooks
- Reusable logic

#### `store/`
- Zustand stores
- Client-side state management

### Backend Structure

#### `routes/`
- Express route handlers
- Organized by feature/resource

#### `services/`
- Business logic
- Database interactions
- External API calls

#### `controllers/`
- Request/response handling
- Input validation coordination
- Service orchestration

#### `middleware/`
- Authentication
- Error handling
- Rate limiting
- Request validation

#### `validators/`
- Input validation schemas (Zod/Joi)
- Reusable validation logic

---

## Package Management

### Option 1: pnpm Workspaces (Recommended)
**Pros:**
- Fast installs
- Disk space efficient
- Strict dependency resolution

### Option 2: npm Workspaces
**Pros:**
- Built into npm
- No additional tool needed

### Option 3: Yarn Workspaces
**Pros:**
- Good performance
- Mature

**Recommendation:** **pnpm workspaces** for best performance.

---

## TypeScript Configuration

### Root `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "lib": ["ES2022", "DOM"],
    "jsx": "preserve",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "incremental": true,
    "baseUrl": ".",
    "paths": {
      "@shared/*": ["packages/shared/src/*"],
      "@api-client/*": ["packages/api-client/src/*"]
    }
  },
  "exclude": ["node_modules", "dist", "build"]
}
```

### App-specific `tsconfig.json`
Extends root config with app-specific paths.

---

## Environment Variables Structure

### Root `.env.example`
```env
# Shared
DATABASE_URL=postgresql://...
REDIS_URL=redis://...

# API
JWT_SECRET=...
API_PORT=3001

# Frontend (per app)
NEXT_PUBLIC_API_URL=http://localhost:3001
```

Each app/service has its own `.env` or `.env.local` for overrides.

---

## Testing Structure

```
tests/
├── unit/                     # Unit tests
│   ├── services/
│   ├── utils/
│   └── components/
├── integration/              # Integration tests
│   └── api/
└── e2e/                      # End-to-end tests
    └── flows/
```

---

## Naming Conventions

### Files & Folders
- **Components**: `PascalCase.tsx` (e.g., `ProductCard.tsx`)
- **Utilities**: `camelCase.ts` (e.g., `formatPrice.ts`)
- **Constants**: `UPPER_SNAKE_CASE.ts` (e.g., `API_CONSTANTS.ts`)
- **Hooks**: `useCamelCase.ts` (e.g., `useProduct.ts`)
- **Types/Interfaces**: `PascalCase.ts` (e.g., `Product.ts`)

### Code
- **Variables/Functions**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Classes**: `PascalCase`
- **Types/Interfaces**: `PascalCase`

---

## Import Organization

```typescript
// 1. External dependencies
import React from 'react';
import { NextRequest } from 'next/server';

// 2. Internal packages
import { ProductCard } from '@shared/components';
import { apiClient } from '@api-client';

// 3. Relative imports
import { formatPrice } from '../lib/utils';
import { Product } from '../types';
```

---

**Last Updated:** 2024  
**Review:** Update as project structure evolves



