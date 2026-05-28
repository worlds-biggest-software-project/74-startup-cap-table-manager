# Startup Cap Table Manager -- Phased Development Plan

> Project: Startup Cap Table Manager (Candidate #74)
> Created: 2026-05-25
> Based on: research.md, features.md, standards.md, README.md, data-model-suggestion-1..4.md

---

## Technology Decisions & Rationale

### Data Model: Hybrid Relational + JSONB (Data Model Suggestion 3, augmented with Event Sourcing audit trail from Suggestion 2)

**Decision:** Use Data Model Suggestion 3 (Hybrid Relational + JSONB) as the primary schema, supplemented by an append-only `equity_events` audit log from Suggestion 2.

**Rationale:**
- 13 core tables vs 25 in full normalization -- faster MVP, simpler onboarding for OSS contributors
- JSONB `terms` columns handle multi-jurisdiction variation (US ISO, UK EMI, French BSPCE) without DDL migrations
- Unified `securities` table with type discrimination avoids 6+ separate tables while keeping universal columns (company_id, stakeholder_id, quantity, status) relational and indexed
- The append-only `equity_events` table from Suggestion 2 provides the immutable audit trail required by IRS Section 409A and SEC Rule 701, without the full CQRS projection machinery in the MVP
- Graph layer (Suggestion 4) is deferred to Phase 9 -- valuable for beneficial ownership but overkill before Series A complexity arises
- OCF JSON payloads map almost 1:1 to JSONB column contents, enabling high-fidelity OCF import/export

### Backend: TypeScript + Node.js (Fastify)

**Rationale:**
- TypeScript provides type safety for financial calculations (critical for waterfall math and 409A FMV tracking)
- Fastify outperforms Express by 2-3x on JSON serialization benchmarks -- relevant for cap table API responses with large stakeholder lists
- Prisma ORM for relational columns + raw SQL for JSONB queries provides the right balance of safety and flexibility
- Same language as the frontend reduces context-switching for OSS contributors
- JSON Schema validation for JSONB `terms` columns runs natively in the TypeScript ecosystem (ajv)

### Frontend: Next.js 15 (App Router) + React 19

**Rationale:**
- Server Components reduce client bundle size for data-heavy cap table views
- App Router file-system routing maps cleanly to the portal structure (admin, investor, employee)
- React Server Actions simplify form handling for grant issuance, exercise workflows, and board approval flows
- shadcn/ui component library for consistent, accessible UI without vendor lock-in
- Recharts or D3 for waterfall charts and dilution visualizations

### Database: PostgreSQL 16+

**Rationale:**
- JSONB with GIN indexes is the enabler for the hybrid data model
- Row-Level Security (RLS) provides database-level multi-tenancy isolation
- Window functions power Rule 701 rolling 12-month calculations
- Generated columns compute derived values (shares_available, shares_outstanding)
- Partitioning on `equity_events` by year keeps audit log queries performant
- Widest hosting support: Supabase, Neon, RDS, self-hosted

### Authentication: NextAuth.js v5 + OAuth 2.0 / OIDC

**Rationale:**
- SSO requirement from launch (features.md MVP) satisfied by OIDC provider support (Google Workspace, Microsoft Entra ID, Okta)
- Magic link authentication for investor and employee portals (stakeholders who should not need passwords)
- API token authentication for partner integrations (HRIS, accounting, e-signature)
- Path to Financial-grade API (FAPI) security profile and DPoP (RFC 9449) for fund administrator integrations

### File Storage: S3-compatible object storage

**Rationale:**
- 409A valuation reports, grant agreements, board consents, and SAFE documents require durable, versioned storage
- S3 API is universally supported (AWS S3, MinIO for self-hosted, Cloudflare R2)
- Pre-signed URLs enable secure document access from investor/employee portals without proxying through the application

### AI Layer: Anthropic Claude API (via AI SDK)

**Rationale:**
- Natural-language scenario modeling ("what happens to my ownership if we raise $8M at $40M pre-money?") requires strong reasoning over financial structures
- 409A valuation assistance requires defensible methodology documentation generation
- Investor update drafting requires synthesis of cap table data with narrative
- Vercel AI SDK provides streaming, tool use, and structured output for the scenario modeling chat interface

### Deployment: Docker Compose (self-hosted) + Vercel (hosted SaaS tier)

**Rationale:**
- OSS positioning requires a self-hostable option -- Docker Compose is the simplest path
- Vercel deployment for hosted SaaS tier leverages Next.js optimization and serverless scaling
- Separation enables open-core model: core cap table is MIT-licensed OSS; AI-powered 409A and scenario modeling are premium SaaS features

### Testing: Vitest + Playwright + Testcontainers

**Rationale:**
- Vitest for unit/integration tests (financial calculations, waterfall math, vesting schedule computations)
- Playwright for E2E tests (grant issuance workflows, portal access, board approval flows)
- Testcontainers for database integration tests with real PostgreSQL (critical for JSONB query correctness, RLS policy verification)

---

## Project Structure

```
startup-cap-table-manager/
  apps/
    web/                          # Next.js 15 application
      src/
        app/
          (auth)/                 # Login, SSO, magic link
          (admin)/                # Company admin dashboard
            cap-table/            # Cap table views
            securities/           # Grant/issuance management
            stakeholders/         # Stakeholder management
            rounds/               # Fundraising round modeling
            valuations/           # 409A valuation management
            compliance/           # Compliance monitoring dashboard
            documents/            # Document management
            settings/             # Company settings, integrations
          (investor)/             # Investor portal
          (employee)/             # Employee equity portal
          api/                    # API routes
            v1/                   # Versioned REST API
              cap-table/
              securities/
              stakeholders/
              rounds/
              valuations/
              documents/
              ocf/                # OCF import/export endpoints
        components/
          ui/                     # shadcn/ui components
          cap-table/              # Cap table-specific components
          waterfall/              # Waterfall chart components
          scenario/               # Scenario modeling components
        lib/
          db/                     # Database client, queries, migrations
          auth/                   # Authentication helpers
          ocf/                    # OCF format conversion
          calculations/           # Financial calculation engines
            waterfall.ts
            vesting.ts
            dilution.ts
            asc718.ts
            rule701.ts
          ai/                     # AI integration layer
          integrations/           # Third-party integrations
            docusign/
            hris/
            accounting/
  packages/
    database/                     # Prisma schema, migrations, seed data
    types/                        # Shared TypeScript types
    calculations/                 # Financial calculation library (pure functions)
    ocf/                          # OCF format library
    eslint-config/                # Shared ESLint config
    tsconfig/                     # Shared TypeScript config
  docker/
    docker-compose.yml            # Self-hosted deployment
    Dockerfile
  docs/
    api/                          # OpenAPI 3.1 specification
    ocf/                          # OCF integration guide
  tests/
    e2e/                          # Playwright E2E tests
    integration/                  # Testcontainers database tests
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    |
    v
Phase 2: Securities & Grants -----> Phase 3: Vesting & Exercise
    |                                    |
    v                                    v
Phase 4: Fundraising & Modeling ---> Phase 5: Waterfall & Scenarios
    |                                    |
    v                                    v
Phase 6: Portals -----------------> Phase 7: Compliance & Reporting
    |                                    |
    v                                    v
Phase 8: AI Features                Phase 9: Integrations & Migration
    |                                    |
    v                                    v
Phase 10: 409A Engine               Phase 11: Multi-Jurisdiction
    |                                    |
    +----------+-------------------------+
               |
               v
          Phase 12: Production Hardening & Launch
```

**Critical path:** 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 12

**Parallelizable after Phase 6:** Phases 8, 9, 10, 11 can proceed concurrently once portals are functional.

---

## Phase 1: Foundation & Core Infrastructure

**Goal:** Working application shell with authentication, multi-tenant database, and basic company/stakeholder CRUD.

**Duration estimate:** 3-4 weeks

### Task 1.1: Project Scaffolding & Tooling

**What:** Initialize monorepo with Next.js 15, TypeScript, Prisma, and development tooling.

**Design:**
```bash
# Turborepo monorepo with pnpm workspaces
pnpm create turbo@latest startup-cap-table-manager
```

```json
// turbo.json
{
  "tasks": {
    "build": { "dependsOn": ["^build"] },
    "dev": { "persistent": true, "cache": false },
    "test": { "dependsOn": ["^build"] },
    "test:e2e": { "dependsOn": ["build"] },
    "lint": {},
    "db:migrate": { "cache": false },
    "db:seed": { "cache": false, "dependsOn": ["db:migrate"] }
  }
}
```

```typescript
// packages/tsconfig/base.json
{
  "compilerOptions": {
    "strict": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

**Testing:**
- `pnpm build` succeeds across all packages with zero errors
- `pnpm lint` passes with shared ESLint config enforcing TypeScript strict mode
- `pnpm dev` starts Next.js dev server on localhost:3000
- Docker Compose brings up PostgreSQL 16 on localhost:5432
- CI pipeline (GitHub Actions) runs build, lint, and test on PR creation

### Task 1.2: Database Schema -- Companies & Stakeholders

**What:** Implement the companies and stakeholders tables with JSONB `details` columns, multi-tenant RLS, and Prisma schema.

**Design:**
```sql
-- packages/database/prisma/migrations/001_foundation/migration.sql

CREATE EXTENSION IF NOT EXISTS "pgcrypto";

CREATE TABLE companies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    legal_name          TEXT NOT NULL,
    dba_name            TEXT,
    jurisdiction        VARCHAR(10) NOT NULL,
    entity_type         VARCHAR(50) NOT NULL,
    country             VARCHAR(2) NOT NULL DEFAULT 'US',
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    details             JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_companies_jurisdiction ON companies (jurisdiction);
CREATE INDEX idx_companies_status ON companies (status);
CREATE INDEX idx_companies_details ON companies USING GIN (details);

CREATE TABLE stakeholders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_type    VARCHAR(20) NOT NULL,
    display_name        TEXT NOT NULL,
    email               TEXT,
    relationship        VARCHAR(30) NOT NULL,
    country             VARCHAR(2) DEFAULT 'US',
    accredited_investor BOOLEAN DEFAULT FALSE,
    details             JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stakeholders_company ON stakeholders (company_id);
CREATE INDEX idx_stakeholders_email ON stakeholders (email);
CREATE INDEX idx_stakeholders_relationship ON stakeholders (company_id, relationship);
CREATE INDEX idx_stakeholders_details ON stakeholders USING GIN (details);

-- Row-Level Security
ALTER TABLE companies ENABLE ROW LEVEL SECURITY;
ALTER TABLE stakeholders ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_companies ON companies
    USING (id = current_setting('app.current_company_id', true)::UUID
           OR current_setting('app.current_company_id', true) IS NULL);

CREATE POLICY tenant_isolation_stakeholders ON stakeholders
    USING (company_id = current_setting('app.current_company_id', true)::UUID
           OR current_setting('app.current_company_id', true) IS NULL);
```

```typescript
// packages/database/src/client.ts
import { PrismaClient } from '@prisma/client';

export function createTenantClient(companyId: string) {
  const client = new PrismaClient();
  client.$executeRawUnsafe(
    `SET app.current_company_id = '${companyId}'`
  );
  return client;
}
```

**Testing:**
- **Unit test:** `createTenantClient` sets the correct RLS context variable
- **Integration test (Testcontainers):** Insert companies A and B; query with RLS context for A returns only A's data; query with B's context returns only B's data
- **Integration test:** Stakeholder with `stakeholder_type = 'individual'` requires `first_name` and `last_name` in JSONB details (application-layer validation)
- **Integration test:** Stakeholder with `stakeholder_type = 'entity'` requires `entity_name` in JSONB details
- **Integration test:** GIN index on `details` enables `@>` containment queries (e.g., find all stakeholders where `details @> '{"employment": {"status": "active"}}'`)
- **Seed test:** Seed script creates a sample company with 5 stakeholders (2 founders, 2 employees, 1 investor) and verifies all records round-trip through Prisma

### Task 1.3: Authentication & User Management

**What:** Implement NextAuth.js v5 with email/password, magic link, and Google/Microsoft OIDC SSO. Create the users and user_company_access tables.

**Design:**
```typescript
// apps/web/src/lib/auth/config.ts
import NextAuth from 'next-auth';
import Google from 'next-auth/providers/google';
import MicrosoftEntraId from 'next-auth/providers/microsoft-entra-id';
import Resend from 'next-auth/providers/resend';
import Credentials from 'next-auth/providers/credentials';
import { PrismaAdapter } from '@auth/prisma-adapter';
import { db } from '@/lib/db';

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(db),
  providers: [
    Google({ clientId: process.env.GOOGLE_ID, clientSecret: process.env.GOOGLE_SECRET }),
    MicrosoftEntraId({
      clientId: process.env.AZURE_AD_CLIENT_ID,
      clientSecret: process.env.AZURE_AD_CLIENT_SECRET,
      tenantId: process.env.AZURE_AD_TENANT_ID,
    }),
    Resend({ from: 'noreply@captable.app' }),  // Magic link
    Credentials({ /* email/password with bcrypt */ }),
  ],
  callbacks: {
    async session({ session, user }) {
      // Attach company access roles to session
      const access = await db.userCompanyAccess.findMany({
        where: { userId: user.id },
      });
      session.user.companies = access.map(a => ({
        companyId: a.companyId,
        role: a.role,
        stakeholderId: a.stakeholderId,
      }));
      return session;
    },
  },
});
```

```sql
-- User tables (from migration)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT,
    name            TEXT NOT NULL,
    mfa_enabled     BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_company_access (
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    company_id      UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    role            VARCHAR(30) NOT NULL,
    stakeholder_id  UUID REFERENCES stakeholders(id),
    permissions     JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, company_id)
);

CREATE INDEX idx_user_access_company ON user_company_access (company_id);
```

**Testing:**
- **E2E (Playwright):** Sign up with email/password -> redirected to dashboard
- **E2E:** Sign in with Google OIDC -> session created with correct user email
- **E2E:** Magic link sent to investor email -> clicking link authenticates and shows investor portal
- **Integration:** User with `role = 'admin'` on company A can access company A settings; cannot access company B
- **Integration:** User with `role = 'viewer'` can read cap table but POST to `/api/v1/securities` returns 403
- **Unit:** Password hashing uses bcrypt with cost factor 12; verify correct hash comparison

### Task 1.4: Company & Stakeholder CRUD API

**What:** REST API endpoints for company and stakeholder management with JSON Schema validation on JSONB fields.

**Design:**
```typescript
// apps/web/src/app/api/v1/companies/route.ts
import { auth } from '@/lib/auth/config';
import { db } from '@/lib/db';
import { companySchema } from '@/lib/validation/company';
import { NextResponse } from 'next/server';

export async function GET(request: Request) {
  const session = await auth();
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

  const companies = await db.company.findMany({
    where: {
      id: { in: session.user.companies.map(c => c.companyId) },
    },
  });
  return NextResponse.json({ data: companies });
}

export async function POST(request: Request) {
  const session = await auth();
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

  const body = await request.json();
  const validated = companySchema.parse(body); // Zod validation including JSONB details

  const company = await db.$transaction(async (tx) => {
    const c = await tx.company.create({ data: validated });
    await tx.userCompanyAccess.create({
      data: { userId: session.user.id, companyId: c.id, role: 'admin' },
    });
    return c;
  });

  return NextResponse.json({ data: company }, { status: 201 });
}
```

```typescript
// apps/web/src/lib/validation/stakeholder.ts
import { z } from 'zod';

const individualDetailsSchema = z.object({
  first_name: z.string().min(1),
  last_name: z.string().min(1),
  tax_id: z.string().optional(),
  tax_id_type: z.enum(['ssn', 'ein', 'tin', 'national_id']).optional(),
  employment: z.object({
    status: z.enum(['active', 'terminated', 'resigned']),
    start_date: z.string().date(),
    title: z.string().optional(),
  }).optional(),
});

const entityDetailsSchema = z.object({
  entity_name: z.string().min(1),
  entity_type: z.string(),
  lei: z.string().length(20).optional(),
});

export const stakeholderSchema = z.discriminatedUnion('stakeholder_type', [
  z.object({
    stakeholder_type: z.literal('individual'),
    display_name: z.string(),
    email: z.string().email().optional(),
    relationship: z.enum(['founder', 'employee', 'investor', 'advisor', 'board_member']),
    country: z.string().length(2).default('US'),
    details: individualDetailsSchema,
  }),
  z.object({
    stakeholder_type: z.literal('entity'),
    display_name: z.string(),
    email: z.string().email().optional(),
    relationship: z.enum(['investor', 'advisor']),
    country: z.string().length(2).default('US'),
    details: entityDetailsSchema,
  }),
]);
```

**Testing:**
- **Integration:** POST `/api/v1/companies` with valid body -> 201, company created with correct JSONB details
- **Integration:** POST `/api/v1/companies` with missing `legal_name` -> 400 with Zod validation error
- **Integration:** POST `/api/v1/stakeholders` with `stakeholder_type = 'individual'` and missing `first_name` in details -> 400
- **Integration:** GET `/api/v1/stakeholders?relationship=employee` returns only employees
- **Integration:** GET `/api/v1/stakeholders?search=alice` performs case-insensitive search on display_name and email
- **E2E:** Admin user creates a company -> navigates to stakeholder page -> adds a founder stakeholder -> stakeholder appears in list

### Task 1.5: Audit Event Log

**What:** Implement the append-only `equity_events` table for immutable audit trail.

**Design:**
```sql
CREATE TABLE equity_events (
    event_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id),
    event_type          VARCHAR(80) NOT NULL,
    occurred_at         TIMESTAMPTZ NOT NULL,
    recorded_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    payload             JSONB NOT NULL,
    actor_user_id       UUID REFERENCES users(id),
    actor_ip            INET,
    correlation_id      UUID,
    schema_version      INTEGER NOT NULL DEFAULT 1
) PARTITION BY RANGE (recorded_at);

CREATE TABLE equity_events_2026 PARTITION OF equity_events
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

CREATE INDEX idx_events_company ON equity_events (company_id, occurred_at);
CREATE INDEX idx_events_type ON equity_events (company_id, event_type);

-- Immutability trigger
CREATE OR REPLACE FUNCTION prevent_event_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'equity_events is append-only';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER enforce_immutability
    BEFORE UPDATE OR DELETE ON equity_events
    FOR EACH ROW EXECUTE FUNCTION prevent_event_mutation();
```

```typescript
// packages/database/src/events.ts
export async function recordEvent(
  db: PrismaClient,
  params: {
    companyId: string;
    eventType: string;
    occurredAt: Date;
    payload: Record<string, unknown>;
    actorUserId?: string;
    correlationId?: string;
  }
) {
  return db.$executeRaw`
    INSERT INTO equity_events (company_id, event_type, occurred_at, payload, actor_user_id, correlation_id)
    VALUES (
      ${params.companyId}::UUID,
      ${params.eventType},
      ${params.occurredAt},
      ${JSON.stringify(params.payload)}::JSONB,
      ${params.actorUserId}::UUID,
      ${params.correlationId}::UUID
    )
  `;
}
```

**Testing:**
- **Integration:** `recordEvent` inserts event and returns successfully
- **Integration:** Attempting UPDATE on equity_events raises exception
- **Integration:** Attempting DELETE on equity_events raises exception
- **Integration:** Events partitioned by year -- inserting event with `recorded_at` in 2026 goes to `equity_events_2026`
- **Unit:** `recordEvent` serializes complex JSONB payloads (nested objects, arrays) correctly

### Definition of Done -- Phase 1
- [ ] Monorepo builds, lints, and tests pass in CI
- [ ] PostgreSQL schema migrated with companies, stakeholders, users, user_company_access, equity_events
- [ ] RLS policies enforce tenant isolation (verified by integration tests)
- [ ] Authentication works via email/password and at least one OIDC provider
- [ ] REST API for company and stakeholder CRUD returns correct responses
- [ ] Audit events are recorded on every create/update operation
- [ ] Docker Compose starts the full application stack locally
- [ ] API responses follow a consistent envelope format: `{ data, error, meta }`

---

## Phase 2: Securities Structure & Stock Issuance

**Goal:** Stock classes, stock plans, and share issuance (common and preferred stock). The cap table displays ownership.

**Duration estimate:** 3-4 weeks

### Task 2.1: Stock Classes & Stock Plans Tables

**What:** Implement stock_classes and stock_plans tables with preferred terms in JSONB.

**Design:**
```sql
CREATE TABLE stock_classes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                TEXT NOT NULL,
    class_type          VARCHAR(20) NOT NULL,
    authorized_shares   BIGINT NOT NULL,
    par_value           NUMERIC(10,6) DEFAULT 0.0001,
    price_per_share     NUMERIC(20,6),
    seniority           INTEGER NOT NULL DEFAULT 1,
    terms               JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stock_classes_company ON stock_classes (company_id);
CREATE INDEX idx_stock_classes_seniority ON stock_classes (company_id, seniority);

CREATE TABLE stock_plans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stock_class_id      UUID NOT NULL REFERENCES stock_classes(id),
    plan_name           TEXT NOT NULL,
    plan_type           VARCHAR(30) NOT NULL,
    board_approval_date DATE NOT NULL,
    total_shares_reserved BIGINT NOT NULL,
    shares_issued       BIGINT NOT NULL DEFAULT 0,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    terms               JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Testing:**
- **Integration:** Create Common stock class with 10,000,000 authorized shares -> verify stored correctly
- **Integration:** Create Series A Preferred with JSONB terms including `liquidation_preference_multiple: 1.0`, `is_participating: false` -> verify terms roundtrip
- **Integration:** Create stock plan referencing Common stock class -> verify foreign key integrity
- **Integration:** Attempt to create stock plan with shares_reserved exceeding parent class authorized_shares -> application-level validation rejects
- **Unit:** Zod schema for preferred stock terms validates all required fields (liquidation_preference_multiple, conversion_ratio, anti_dilution_type)

### Task 2.2: Securities Table (Unified)

**What:** Implement the unified securities table handling common stock, preferred stock, and basic share issuance.

**Design:**
```sql
CREATE TABLE securities (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id      UUID NOT NULL REFERENCES stakeholders(id),
    security_type       VARCHAR(30) NOT NULL,
    stock_class_id      UUID REFERENCES stock_classes(id),
    stock_plan_id       UUID REFERENCES stock_plans(id),
    quantity            BIGINT NOT NULL,
    issue_date          DATE NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    terms               JSONB NOT NULL DEFAULT '{}',
    reporting_data      JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_securities_company ON securities (company_id);
CREATE INDEX idx_securities_stakeholder ON securities (stakeholder_id);
CREATE INDEX idx_securities_type ON securities (company_id, security_type);
CREATE INDEX idx_securities_status ON securities (company_id, status);
CREATE INDEX idx_securities_terms ON securities USING GIN (terms);

-- Partial indexes for common queries
CREATE INDEX idx_securities_active_stock ON securities (company_id, stakeholder_id)
    WHERE security_type IN ('common_stock', 'preferred_stock') AND status = 'active';
```

```typescript
// apps/web/src/lib/services/securities.ts
export async function issueShares(
  db: PrismaClient,
  params: {
    companyId: string;
    stakeholderId: string;
    stockClassId: string;
    shares: number;
    pricePerShare: number;
    acquisitionType: 'founding' | 'purchase' | 'exercise' | 'conversion';
    terms?: Record<string, unknown>;
    actorUserId: string;
  }
) {
  return db.$transaction(async (tx) => {
    const stockClass = await tx.stockClass.findUniqueOrThrow({
      where: { id: params.stockClassId },
    });

    // Validate authorized shares not exceeded
    const issuedShares = await tx.security.aggregate({
      where: {
        companyId: params.companyId,
        stockClassId: params.stockClassId,
        status: 'active',
        securityType: { in: ['common_stock', 'preferred_stock'] },
      },
      _sum: { quantity: true },
    });

    const totalAfter = (issuedShares._sum.quantity || 0) + params.shares;
    if (totalAfter > stockClass.authorizedShares) {
      throw new Error(`Issuance would exceed authorized shares (${stockClass.authorizedShares})`);
    }

    const security = await tx.security.create({
      data: {
        companyId: params.companyId,
        stakeholderId: params.stakeholderId,
        stockClassId: params.stockClassId,
        securityType: stockClass.classType === 'common' ? 'common_stock' : 'preferred_stock',
        quantity: params.shares,
        issueDate: new Date(),
        status: 'active',
        terms: {
          cost_basis_per_share: params.pricePerShare,
          acquisition_type: params.acquisitionType,
          certificate_number: await generateCertificateNumber(tx, params.companyId),
          ...params.terms,
        },
      },
    });

    await recordEvent(tx, {
      companyId: params.companyId,
      eventType: 'stock.issued',
      occurredAt: new Date(),
      payload: {
        security_id: security.id,
        stakeholder_id: params.stakeholderId,
        stock_class_id: params.stockClassId,
        shares: params.shares,
        price_per_share: params.pricePerShare,
        acquisition_type: params.acquisitionType,
      },
      actorUserId: params.actorUserId,
    });

    return security;
  });
}
```

**Testing:**
- **Integration:** Issue 5,000,000 common shares to founder -> security record created with correct type and terms
- **Integration:** Issue shares exceeding authorized limit -> transaction rolls back with error
- **Integration:** Issue preferred shares -> verify JSONB terms include all preferred-specific fields
- **Integration:** Audit event `stock.issued` recorded with correct payload after issuance
- **Integration:** Multiple issuances to same stakeholder/class create separate security records (not merged)
- **Unit:** Certificate number generation produces unique, sequential identifiers per company

### Task 2.3: Cap Table View

**What:** Build the cap table summary view showing ownership by stakeholder and stock class.

**Design:**
```typescript
// apps/web/src/lib/queries/cap-table.ts
export async function getCapTableSummary(companyId: string) {
  return db.$queryRaw<CapTableRow[]>`
    SELECT
      s.id AS stakeholder_id,
      s.display_name,
      s.relationship,
      sc.name AS stock_class,
      sc.class_type,
      SUM(sec.quantity) AS shares_held,
      SUM(sec.quantity) * 100.0 / NULLIF(
        SUM(SUM(sec.quantity)) OVER (), 0
      ) AS ownership_percentage,
      SUM(sec.quantity) * COALESCE(sc.price_per_share, sc.par_value) AS estimated_value
    FROM securities sec
    JOIN stakeholders s ON s.id = sec.stakeholder_id
    JOIN stock_classes sc ON sc.id = sec.stock_class_id
    WHERE sec.company_id = ${companyId}::UUID
      AND sec.security_type IN ('common_stock', 'preferred_stock')
      AND sec.status = 'active'
    GROUP BY s.id, s.display_name, s.relationship, sc.name, sc.class_type, sc.price_per_share, sc.par_value
    ORDER BY shares_held DESC
  `;
}
```

```tsx
// apps/web/src/app/(admin)/cap-table/page.tsx
export default async function CapTablePage() {
  const companyId = await getCurrentCompanyId();
  const capTable = await getCapTableSummary(companyId);
  const fullyDiluted = await getFullyDilutedCount(companyId);

  return (
    <div>
      <h1>Cap Table</h1>
      <CapTableSummaryCards
        totalShares={fullyDiluted.outstandingShares}
        fullyDiluted={fullyDiluted.fullyDilutedTotal}
        stakeholderCount={capTable.length}
      />
      <CapTableGrid data={capTable} />
    </div>
  );
}
```

**Testing:**
- **Integration:** Company with 2 founders holding 40%/40% common and 1 investor holding 20% preferred -> cap table shows correct ownership percentages summing to 100%
- **Integration:** Cancelled securities excluded from cap table calculation
- **E2E:** Admin navigates to cap table page -> sees summary cards (total shares, fully diluted, stakeholder count) and a data grid with all stakeholders
- **E2E:** Cap table grid is sortable by shares held, stakeholder name, and stock class
- **Unit:** Ownership percentage calculation handles edge case of zero total shares (new company before any issuance)

### Task 2.4: Share Transfer & Cancellation

**What:** Implement share transfer between stakeholders and share cancellation/repurchase.

**Design:**
```typescript
// apps/web/src/lib/services/transfers.ts
export async function transferShares(
  db: PrismaClient,
  params: {
    companyId: string;
    fromSecurityId: string;
    toStakeholderId: string;
    shares: number;
    pricePerShare?: number;
    actorUserId: string;
  }
) {
  return db.$transaction(async (tx) => {
    const fromSecurity = await tx.security.findUniqueOrThrow({
      where: { id: params.fromSecurityId },
    });

    if (fromSecurity.quantity < params.shares) {
      throw new Error('Insufficient shares for transfer');
    }

    // Reduce source security
    if (fromSecurity.quantity === params.shares) {
      await tx.security.update({
        where: { id: params.fromSecurityId },
        data: { status: 'transferred' },
      });
    } else {
      await tx.security.update({
        where: { id: params.fromSecurityId },
        data: { quantity: fromSecurity.quantity - params.shares },
      });
    }

    // Create new security for recipient
    const newSecurity = await tx.security.create({
      data: {
        companyId: params.companyId,
        stakeholderId: params.toStakeholderId,
        securityType: fromSecurity.securityType,
        stockClassId: fromSecurity.stockClassId,
        quantity: params.shares,
        issueDate: new Date(),
        status: 'active',
        terms: {
          acquisition_type: 'transfer',
          cost_basis_per_share: params.pricePerShare ?? fromSecurity.terms.cost_basis_per_share,
          transferred_from_security_id: params.fromSecurityId,
        },
      },
    });

    // Record events
    const correlationId = crypto.randomUUID();
    await recordEvent(tx, {
      companyId: params.companyId,
      eventType: 'stock.transferred',
      occurredAt: new Date(),
      payload: {
        from_security_id: params.fromSecurityId,
        to_security_id: newSecurity.id,
        from_stakeholder_id: fromSecurity.stakeholderId,
        to_stakeholder_id: params.toStakeholderId,
        shares: params.shares,
        price_per_share: params.pricePerShare,
      },
      actorUserId: params.actorUserId,
      correlationId,
    });

    return newSecurity;
  });
}
```

**Testing:**
- **Integration:** Transfer 100,000 shares from Founder A to Employee B -> source reduced by 100K, new security created for Employee B, cap table ownership percentages updated
- **Integration:** Transfer entire holding (all shares) -> source security status set to 'transferred'
- **Integration:** Attempt to transfer more shares than held -> transaction rolls back
- **Integration:** Cancellation sets security status to 'cancelled' and records `stock.cancelled` event
- **Integration:** Repurchase records price paid and records `stock.repurchased` event
- **E2E:** Admin selects a stakeholder -> clicks "Transfer Shares" -> fills in recipient and quantity -> transfer completed and cap table updates

### Definition of Done -- Phase 2
- [ ] Stock classes (common + preferred with JSONB terms) CRUD operational
- [ ] Stock plans CRUD with shares_reserved tracking
- [ ] Securities table supports common_stock and preferred_stock issuance
- [ ] Cap table view accurately shows ownership by stakeholder and class
- [ ] Share transfer and cancellation workflows functional
- [ ] All equity operations record audit events
- [ ] Authorized shares limit enforced on issuance

---

## Phase 3: Vesting Schedules & Option Grants

**Goal:** Vesting schedule management, stock option grants (ISO/NSO), and option exercise workflow.

**Duration estimate:** 3-4 weeks

### Task 3.1: Vesting Schedule Engine

**What:** Implement reusable vesting schedule templates and a calculation engine that computes vested shares for any point in time.

**Design:**
```typescript
// packages/calculations/src/vesting.ts
export interface VestingSchedule {
  startDate: Date;
  totalShares: number;
  totalMonths: number;
  cliffMonths: number;
  cliffPercentage: number;  // e.g., 0.25
  frequency: 'monthly' | 'quarterly' | 'annually';
  accelerationSingleTrigger: boolean;
  accelerationDoubleTrigger: boolean;
}

export interface VestingSnapshot {
  asOfDate: Date;
  totalShares: number;
  vestedShares: number;
  unvestedShares: number;
  vestingPercentage: number;
  nextVestDate: Date | null;
  nextVestShares: number;
  isFullyVested: boolean;
  cliffDate: Date;
  cliffReached: boolean;
}

export function calculateVesting(
  schedule: VestingSchedule,
  asOfDate: Date,
  terminationDate?: Date
): VestingSnapshot {
  const effectiveDate = terminationDate && terminationDate < asOfDate
    ? terminationDate
    : asOfDate;

  const cliffDate = addMonths(schedule.startDate, schedule.cliffMonths);

  // Before cliff: nothing vested
  if (effectiveDate < cliffDate) {
    return {
      asOfDate,
      totalShares: schedule.totalShares,
      vestedShares: 0,
      unvestedShares: schedule.totalShares,
      vestingPercentage: 0,
      nextVestDate: cliffDate,
      nextVestShares: Math.floor(schedule.totalShares * schedule.cliffPercentage),
      isFullyVested: false,
      cliffDate,
      cliffReached: false,
    };
  }

  const endDate = addMonths(schedule.startDate, schedule.totalMonths);

  // After full vesting period: fully vested
  if (effectiveDate >= endDate) {
    return {
      asOfDate,
      totalShares: schedule.totalShares,
      vestedShares: schedule.totalShares,
      unvestedShares: 0,
      vestingPercentage: 1.0,
      nextVestDate: null,
      nextVestShares: 0,
      isFullyVested: true,
      cliffDate,
      cliffReached: true,
    };
  }

  // During vesting: cliff shares + monthly/quarterly/annual increments
  const cliffShares = Math.floor(schedule.totalShares * schedule.cliffPercentage);
  const remainingShares = schedule.totalShares - cliffShares;
  const remainingMonths = schedule.totalMonths - schedule.cliffMonths;

  const frequencyMonths = schedule.frequency === 'monthly' ? 1
    : schedule.frequency === 'quarterly' ? 3 : 12;

  const monthsElapsed = monthsBetween(cliffDate, effectiveDate);
  const vestingPeriods = Math.floor(monthsElapsed / frequencyMonths);
  const totalPeriods = Math.ceil(remainingMonths / frequencyMonths);
  const sharesPerPeriod = Math.floor(remainingShares / totalPeriods);

  const postCliffVested = Math.min(vestingPeriods * sharesPerPeriod, remainingShares);
  const vestedShares = cliffShares + postCliffVested;

  // Calculate next vest
  const nextPeriod = vestingPeriods + 1;
  const nextVestDate = addMonths(cliffDate, nextPeriod * frequencyMonths);

  return {
    asOfDate,
    totalShares: schedule.totalShares,
    vestedShares,
    unvestedShares: schedule.totalShares - vestedShares,
    vestingPercentage: vestedShares / schedule.totalShares,
    nextVestDate: nextVestDate <= endDate ? nextVestDate : null,
    nextVestShares: Math.min(sharesPerPeriod, schedule.totalShares - vestedShares),
    isFullyVested: false,
    cliffDate,
    cliffReached: true,
  };
}
```

**Testing:**
- **Unit:** Standard 4-year/1-year cliff: at month 0 -> 0 shares; at month 11 -> 0 shares; at month 12 -> 25% shares; at month 24 -> 50% shares; at month 48 -> 100% shares
- **Unit:** Quarterly vesting with 1-year cliff: at month 13 -> cliff shares only (next vest at month 15)
- **Unit:** Termination at month 18 -> vesting stops at month 18 regardless of asOfDate
- **Unit:** Edge case: 1-month cliff with monthly vesting (no cliff shares, immediate linear vesting)
- **Unit:** Edge case: totalShares not evenly divisible by vesting periods -> remainder allocated to final period
- **Unit:** Rounding: 100,003 shares over 48 months -> no shares lost to rounding

### Task 3.2: Stock Option Grant Issuance

**What:** Create option grants (ISO/NSO) linked to stock plans, valuations, and vesting schedules.

**Design:**
```typescript
// apps/web/src/lib/services/grants.ts
export async function createOptionGrant(
  db: PrismaClient,
  params: {
    companyId: string;
    stakeholderId: string;
    stockPlanId: string;
    grantType: 'iso' | 'nso';
    totalShares: number;
    exercisePrice: number;
    vestingSchedule: VestingSchedule;
    actorUserId: string;
  }
) {
  return db.$transaction(async (tx) => {
    // Validate 409A FMV compliance
    const activeValuation = await tx.valuation.findFirst({
      where: { companyId: params.companyId, status: 'active' },
    });
    if (activeValuation && params.exercisePrice < activeValuation.pricePerShare) {
      throw new Error(
        `Exercise price ($${params.exercisePrice}) must be >= 409A FMV ($${activeValuation.pricePerShare})`
      );
    }

    // Validate stock plan availability
    const plan = await tx.stockPlan.findUniqueOrThrow({ where: { id: params.stockPlanId } });
    if (plan.sharesIssued + params.totalShares > plan.totalSharesReserved) {
      throw new Error('Insufficient shares in stock plan');
    }

    // ISO $100K annual limit check
    if (params.grantType === 'iso') {
      const annualIsoFmv = await calculateAnnualIsoFmv(
        tx, params.companyId, params.stakeholderId, params.vestingSchedule
      );
      if (annualIsoFmv + (params.totalShares * params.exercisePrice) > 100_000) {
        throw new Error('ISO grant would exceed $100,000 annual FMV limit (IRC Section 422)');
      }
    }

    const security = await tx.security.create({
      data: {
        companyId: params.companyId,
        stakeholderId: params.stakeholderId,
        stockPlanId: params.stockPlanId,
        stockClassId: plan.stockClassId,
        securityType: 'stock_option',
        quantity: params.totalShares,
        issueDate: new Date(),
        status: 'active',
        terms: {
          grant_type: params.grantType,
          exercise_price: params.exercisePrice,
          fmv_at_grant: activeValuation?.pricePerShare ?? params.exercisePrice,
          valuation_id: activeValuation?.id,
          expiration_date: addYears(new Date(), 10).toISOString().split('T')[0],
          vesting: {
            start_date: params.vestingSchedule.startDate.toISOString().split('T')[0],
            total_months: params.vestingSchedule.totalMonths,
            cliff_months: params.vestingSchedule.cliffMonths,
            cliff_percentage: params.vestingSchedule.cliffPercentage,
            frequency: params.vestingSchedule.frequency,
          },
          shares_vested: 0,
          shares_exercised: 0,
          shares_cancelled: 0,
          early_exercise_allowed: false,
          post_termination_exercise_months: 3,
        },
      },
    });

    // Update stock plan issued count
    await tx.stockPlan.update({
      where: { id: params.stockPlanId },
      data: { sharesIssued: plan.sharesIssued + params.totalShares },
    });

    await recordEvent(tx, {
      companyId: params.companyId,
      eventType: 'option.granted',
      occurredAt: new Date(),
      payload: {
        security_id: security.id,
        stakeholder_id: params.stakeholderId,
        stock_plan_id: params.stockPlanId,
        grant_type: params.grantType,
        total_shares: params.totalShares,
        exercise_price: params.exercisePrice,
      },
      actorUserId: params.actorUserId,
    });

    return security;
  });
}
```

**Testing:**
- **Integration:** Grant 50,000 ISO options at $0.50 exercise price -> security created with correct JSONB terms, stock plan shares_issued incremented
- **Integration:** Grant with exercise price below active 409A FMV -> rejected with 409A compliance error
- **Integration:** Grant exceeding stock plan available shares -> rejected
- **Integration:** ISO grant that would exceed $100K annual FMV limit -> rejected with IRC 422 error
- **Integration:** NSO grant is not subject to $100K limit -> succeeds regardless of FMV total
- **Integration:** Audit event `option.granted` recorded with full grant details
- **E2E:** Admin navigates to Securities -> New Grant -> selects employee, plan, type (ISO), shares, exercise price -> grant created and appears in securities list

### Task 3.3: Option Exercise Workflow

**What:** Implement option exercise including vesting validation, share creation, and tax implications tracking.

**Design:**
```typescript
// apps/web/src/lib/services/exercise.ts
export async function exerciseOptions(
  db: PrismaClient,
  params: {
    companyId: string;
    grantSecurityId: string;
    sharesToExercise: number;
    exerciseType: 'cash' | 'cashless' | 'net_exercise';
    actorUserId: string;
  }
) {
  return db.$transaction(async (tx) => {
    const grant = await tx.security.findUniqueOrThrow({
      where: { id: params.grantSecurityId },
    });

    // Calculate current vesting
    const vestingSnapshot = calculateVesting(
      grant.terms.vesting as VestingSchedule,
      new Date()
    );

    const exercisableShares = vestingSnapshot.vestedShares
      - (grant.terms.shares_exercised || 0);

    if (params.sharesToExercise > exercisableShares) {
      throw new Error(
        `Only ${exercisableShares} shares are exercisable (${vestingSnapshot.vestedShares} vested, ${grant.terms.shares_exercised || 0} already exercised)`
      );
    }

    // Check expiration
    if (new Date(grant.terms.expiration_date) < new Date()) {
      throw new Error('Grant has expired');
    }

    const totalCost = params.sharesToExercise * grant.terms.exercise_price;

    // Create new stock holding from exercised options
    const stockHolding = await issueShares(tx, {
      companyId: params.companyId,
      stakeholderId: grant.stakeholderId,
      stockClassId: grant.stockClassId!,
      shares: params.sharesToExercise,
      pricePerShare: grant.terms.exercise_price,
      acquisitionType: 'exercise',
      terms: {
        exercised_from_grant_id: grant.id,
        exercise_type: params.exerciseType,
        total_exercise_cost: totalCost,
      },
      actorUserId: params.actorUserId,
    });

    // Update grant: increment shares_exercised
    const updatedTerms = {
      ...grant.terms,
      shares_exercised: (grant.terms.shares_exercised || 0) + params.sharesToExercise,
    };

    const sharesOutstanding = grant.quantity
      - updatedTerms.shares_exercised
      - (updatedTerms.shares_cancelled || 0);

    await tx.security.update({
      where: { id: grant.id },
      data: {
        terms: updatedTerms,
        status: sharesOutstanding <= 0 ? 'exercised' : 'active',
      },
    });

    const correlationId = crypto.randomUUID();
    await recordEvent(tx, {
      companyId: params.companyId,
      eventType: 'option.exercised',
      occurredAt: new Date(),
      payload: {
        grant_security_id: grant.id,
        shares_exercised: params.sharesToExercise,
        exercise_price: grant.terms.exercise_price,
        total_cost: totalCost,
        exercise_type: params.exerciseType,
        resulting_holding_id: stockHolding.id,
      },
      actorUserId: params.actorUserId,
      correlationId,
    });

    return { stockHolding, grantStatus: sharesOutstanding <= 0 ? 'exercised' : 'active' };
  });
}
```

**Testing:**
- **Integration:** Exercise 10,000 vested shares -> new stock holding created, grant shares_exercised updated, cap table reflects new shares
- **Integration:** Attempt to exercise more than vested shares -> rejected with "not exercisable" error
- **Integration:** Attempt to exercise expired grant -> rejected with "expired" error
- **Integration:** Exercise all remaining shares -> grant status changes to 'exercised'
- **Integration:** Partial exercise -> grant remains 'active' with updated shares_exercised
- **Integration:** Exercise creates correlated audit events (`option.exercised` + `stock.issued`)
- **E2E:** Employee views grant -> clicks "Exercise" -> enters number of shares -> confirms -> sees new stock holding on their dashboard

### Task 3.4: RSU Grant Support

**What:** Extend securities to support RSU grants with vesting and settlement.

**Design:**
```typescript
// RSU terms JSONB schema
const rsuTermsSchema = z.object({
  grant_date: z.string().date(),
  fmv_at_grant: z.number().positive(),
  settlement_type: z.enum(['shares', 'cash', 'net_settlement']),
  vesting: vestingSchema,
  units_vested: z.number().int().min(0).default(0),
  units_settled: z.number().int().min(0).default(0),
  units_cancelled: z.number().int().min(0).default(0),
  board_approval_date: z.string().date().optional(),
  document_id: z.string().uuid().optional(),
});
```

**Testing:**
- **Integration:** Create RSU grant for 25,000 units -> security created with `security_type = 'rsu'`
- **Integration:** RSU settlement creates stock holding (for shares settlement) or records cash payout
- **Integration:** RSU vesting and settlement tracked independently (units can vest without settling immediately)
- **Unit:** Net settlement calculation: 1,000 RSUs vesting at $10 FMV with 37% tax rate -> 630 shares delivered, 370 withheld

### Definition of Done -- Phase 3
- [ ] Vesting engine calculates correct vested shares for cliff, monthly, quarterly, and annual schedules
- [ ] Option grants enforce 409A FMV floor, stock plan availability, and ISO $100K limit
- [ ] Exercise workflow validates vesting, creates stock holdings, and updates grant status
- [ ] RSU grants support vesting and settlement (shares or cash)
- [ ] All grant operations produce audit events
- [ ] Cap table fully-diluted view includes unexercised options and unvested RSUs

---

## Phase 4: Convertible Instruments & Fundraising

**Goal:** SAFE and convertible note support, funding round modeling, and conversion mechanics.

**Duration estimate:** 3-4 weeks

### Task 4.1: SAFE Issuance & Management

**What:** Support pre-money and post-money SAFEs with valuation cap, discount, MFN, and pro-rata rights.

**Design:**
```typescript
// SAFE terms JSONB schema
const safeTermsSchema = z.object({
  safe_type: z.enum(['pre_money', 'post_money', 'mfn', 'uncapped']),
  investment_amount: z.number().positive(),
  valuation_cap: z.number().positive().optional(),
  discount_rate: z.number().min(0).max(1).optional(),
  has_pro_rata_rights: z.boolean().default(false),
  has_mfn_provision: z.boolean().default(false),
  side_letter_terms: z.record(z.unknown()).optional(),
  document_id: z.string().uuid().optional(),
});

// SAFE conversion calculation
export function calculateSafeConversion(
  safe: { investmentAmount: number; valuationCap?: number; discountRate?: number; safeType: string },
  roundPricePerShare: number,
  preMoneyValuation: number,
  postMoneyShareCount: number,
): { conversionPrice: number; sharesIssued: number } {
  let conversionPrice: number;

  if (safe.safeType === 'post_money') {
    // Post-money SAFE: shares = investment / (valuation_cap / post_money_shares)
    const capPrice = safe.valuationCap ? safe.valuationCap / postMoneyShareCount : Infinity;
    const discountPrice = safe.discountRate ? roundPricePerShare * (1 - safe.discountRate) : Infinity;
    conversionPrice = Math.min(capPrice, discountPrice, roundPricePerShare);
  } else {
    // Pre-money SAFE: shares = investment / min(cap_price, discount_price, round_price)
    const capPrice = safe.valuationCap
      ? safe.valuationCap / (postMoneyShareCount - Math.ceil(safe.investmentAmount / roundPricePerShare))
      : Infinity;
    const discountPrice = safe.discountRate ? roundPricePerShare * (1 - safe.discountRate) : Infinity;
    conversionPrice = Math.min(capPrice, discountPrice, roundPricePerShare);
  }

  const sharesIssued = Math.ceil(safe.investmentAmount / conversionPrice);
  return { conversionPrice, sharesIssued };
}
```

**Testing:**
- **Unit:** Post-money SAFE: $500K at $10M cap, round at $2.00/share with 5M post-money shares -> cap price = $2.00, shares = 250,000
- **Unit:** Post-money SAFE: $500K at $5M cap, round at $2.00/share -> cap price = $1.00, shares = 500,000
- **Unit:** Discount-only SAFE: $200K with 20% discount, round at $2.00 -> conversion price = $1.60, shares = 125,000
- **Unit:** Cap + discount SAFE: $500K at $10M cap, 20% discount, round at $2.00 -> uses lower of cap price vs discount price
- **Unit:** Uncapped SAFE: converts at round price regardless
- **Integration:** SAFE issuance creates security with `security_type = 'safe'` and status = 'outstanding'
- **Integration:** SAFE conversion changes status to 'converted' and creates new preferred stock holding

### Task 4.2: Convertible Note Support

**What:** Convertible notes with interest accrual, maturity tracking, and conversion mechanics.

**Design:**
```typescript
// Convertible note interest accrual
export function calculateAccruedInterest(
  principal: number,
  annualRate: number,
  issueDate: Date,
  asOfDate: Date,
  method: 'simple' | 'compound' = 'simple'
): number {
  const years = daysBetween(issueDate, asOfDate) / 365.0;
  if (method === 'simple') {
    return principal * annualRate * years;
  } else {
    return principal * (Math.pow(1 + annualRate, years) - 1);
  }
}

// Note conversion: principal + accrued interest converts
export function calculateNoteConversion(
  note: { principal: number; accruedInterest: number; valuationCap?: number; discountRate?: number },
  roundPricePerShare: number,
  preMoneyShareCount: number,
): { conversionPrice: number; sharesIssued: number } {
  const totalConverting = note.principal + note.accruedInterest;
  const capPrice = note.valuationCap ? note.valuationCap / preMoneyShareCount : Infinity;
  const discountPrice = note.discountRate ? roundPricePerShare * (1 - note.discountRate) : Infinity;
  const conversionPrice = Math.min(capPrice, discountPrice, roundPricePerShare);
  const sharesIssued = Math.ceil(totalConverting / conversionPrice);
  return { conversionPrice, sharesIssued };
}
```

**Testing:**
- **Unit:** Simple interest: $250K at 6% for 18 months -> $22,500 accrued
- **Unit:** Compound interest: $250K at 6% for 18 months -> $23,086.97 accrued
- **Unit:** Note conversion: $250K principal + $22,500 interest, $8M cap, 4M pre-money shares -> cap price = $2.00, shares = 136,250
- **Integration:** Note approaching maturity generates compliance alert
- **Integration:** Note conversion creates preferred stock holding for principal + interest total

### Task 4.3: Funding Round Modeling & Execution

**What:** Model a priced funding round with pro-forma cap table, then execute the round converting SAFEs/notes and issuing new shares.

**Design:**
```typescript
// apps/web/src/lib/services/rounds.ts
export async function modelFundingRound(
  db: PrismaClient,
  params: {
    companyId: string;
    roundName: string;
    preMoneyValuation: number;
    newMoneyRaised: number;
    optionPoolIncrease?: number;
    stockClassName: string;
  }
): Promise<ProFormaCapTable> {
  // 1. Get current cap table
  const currentCapTable = await getCapTableSummary(params.companyId);
  const outstandingShares = currentCapTable.reduce((sum, r) => sum + r.shares_held, 0);

  // 2. Get outstanding SAFEs and convertible notes
  const outstandingSafes = await getOutstandingConvertibles(db, params.companyId, 'safe');
  const outstandingNotes = await getOutstandingConvertibles(db, params.companyId, 'convertible_note');

  // 3. Calculate post-money valuation and price per share
  const postMoneyValuation = params.preMoneyValuation + params.newMoneyRaised;
  const pricePerShare = params.preMoneyValuation / outstandingShares;

  // 4. Calculate SAFE/note conversions
  const safeConversions = outstandingSafes.map(safe =>
    calculateSafeConversion(safe, pricePerShare, params.preMoneyValuation, /* ... */)
  );
  const noteConversions = outstandingNotes.map(note =>
    calculateNoteConversion(note, pricePerShare, outstandingShares)
  );

  // 5. Calculate new investor shares
  const newInvestorShares = Math.ceil(params.newMoneyRaised / pricePerShare);

  // 6. Calculate option pool increase
  const poolShares = params.optionPoolIncrease
    ? Math.ceil((outstandingShares + newInvestorShares) * params.optionPoolIncrease)
    : 0;

  // 7. Build pro-forma cap table
  return buildProForma(currentCapTable, safeConversions, noteConversions, newInvestorShares, poolShares);
}
```

**Testing:**
- **Unit:** Pre-money $20M, raising $5M on 10M shares -> PPS = $2.00, new shares = 2.5M, post-money = $25M
- **Unit:** Round with 10% option pool increase -> pool computed on post-money fully-diluted base
- **Unit:** Round with 2 SAFEs and 1 note converting -> all conversions computed, shares allocated, dilution calculated for each existing stakeholder
- **Integration:** Model round -> review pro-forma -> execute round -> SAFEs/notes status changed to 'converted', new stock class created, preferred shares issued to investors
- **E2E:** Admin opens Fundraising -> New Round -> enters pre-money and investment amounts -> sees pro-forma cap table with dilution impact -> clicks "Close Round" -> cap table updated

### Task 4.4: Warrant Support

**What:** Issue warrants, track exercise, and handle expiration.

**Testing:**
- **Integration:** Issue 100,000 warrants at $1.00 exercise price with 5-year expiration -> security created
- **Integration:** Exercise 50,000 warrants -> shares created, warrant quantity reduced
- **Integration:** Expired warrants detected and status updated via scheduled job

### Definition of Done -- Phase 4
- [ ] SAFEs (pre-money, post-money, MFN, uncapped) can be issued and converted
- [ ] Convertible notes with interest accrual can be issued and converted
- [ ] Funding round modeling produces accurate pro-forma cap table with SAFE/note conversions
- [ ] Round execution atomically converts SAFEs/notes, creates new stock class, issues shares
- [ ] Warrants can be issued and exercised
- [ ] Fully diluted cap table includes outstanding SAFEs, notes, and warrants (estimated conversion)

---

## Phase 5: Waterfall Analysis & Scenario Modeling

**Goal:** Exit waterfall calculations and interactive dilution/scenario modeling tools.

**Duration estimate:** 2-3 weeks

### Task 5.1: Waterfall Calculation Engine

**What:** Compute exit proceeds distribution by stock class across configurable exit valuations, respecting liquidation preferences, participation rights, and conversion.

**Design:**
```typescript
// packages/calculations/src/waterfall.ts
export interface WaterfallInput {
  exitValuation: number;
  stockClasses: Array<{
    id: string;
    name: string;
    classType: 'common' | 'preferred';
    totalShares: number;
    pricePerShare: number;
    seniority: number;
    liquidationPreferenceMultiple: number;
    isParticipating: boolean;
    participationCapMultiple?: number;
    conversionRatio: number;
  }>;
}

export interface WaterfallOutput {
  exitValuation: number;
  totalProceeds: number;
  distribution: Array<{
    classId: string;
    className: string;
    preferenceAmount: number;
    participationAmount: number;
    conversionValue: number;
    totalProceeds: number;
    proceedsPerShare: number;
    optimalChoice: 'preference' | 'conversion';
  }>;
}

export function calculateWaterfall(input: WaterfallInput): WaterfallOutput {
  let remainingProceeds = input.exitValuation;
  const sorted = [...input.stockClasses].sort((a, b) => b.seniority - a.seniority);
  const distribution: WaterfallOutput['distribution'] = [];

  // Phase 1: Liquidation preferences (most senior first)
  for (const cls of sorted.filter(c => c.classType === 'preferred')) {
    const prefAmount = cls.totalShares * cls.pricePerShare * cls.liquidationPreferenceMultiple;
    const allocated = Math.min(prefAmount, remainingProceeds);
    remainingProceeds -= allocated;
    distribution.push({
      classId: cls.id,
      className: cls.name,
      preferenceAmount: allocated,
      participationAmount: 0,
      conversionValue: 0,
      totalProceeds: allocated,
      proceedsPerShare: allocated / cls.totalShares,
      optimalChoice: 'preference',
    });
  }

  // Phase 2: Participation (for participating preferred)
  const totalSharesForParticipation = sorted
    .filter(c => c.classType === 'common' || (c.classType === 'preferred' && c.isParticipating))
    .reduce((sum, c) => sum + c.totalShares * c.conversionRatio, 0);

  for (const cls of sorted) {
    if (cls.classType === 'preferred' && cls.isParticipating) {
      const asConverted = cls.totalShares * cls.conversionRatio;
      const proRata = (asConverted / totalSharesForParticipation) * remainingProceeds;
      const entry = distribution.find(d => d.classId === cls.id)!;

      // Apply participation cap
      if (cls.participationCapMultiple) {
        const capTotal = cls.totalShares * cls.pricePerShare * cls.participationCapMultiple;
        entry.participationAmount = Math.min(proRata, capTotal - entry.preferenceAmount);
      } else {
        entry.participationAmount = proRata;
      }
    }
  }

  // Phase 3: Common shares get remainder
  const commonClass = sorted.find(c => c.classType === 'common');
  if (commonClass) {
    const commonProRata = (commonClass.totalShares / totalSharesForParticipation) * remainingProceeds;
    distribution.push({
      classId: commonClass.id,
      className: commonClass.name,
      preferenceAmount: 0,
      participationAmount: 0,
      conversionValue: commonProRata,
      totalProceeds: commonProRata,
      proceedsPerShare: commonProRata / commonClass.totalShares,
      optimalChoice: 'conversion',
    });
  }

  // Phase 4: Check conversion option for non-participating preferred
  for (const cls of sorted.filter(c => c.classType === 'preferred' && !c.isParticipating)) {
    const entry = distribution.find(d => d.classId === cls.id)!;
    const asConvertedShares = cls.totalShares * cls.conversionRatio;
    const asConvertedValue = (asConvertedShares / totalSharesForParticipation) * input.exitValuation;

    if (asConvertedValue > entry.totalProceeds) {
      entry.conversionValue = asConvertedValue;
      entry.totalProceeds = asConvertedValue;
      entry.proceedsPerShare = asConvertedValue / cls.totalShares;
      entry.optimalChoice = 'conversion';
    }
  }

  // Recalculate totals
  distribution.forEach(d => { d.totalProceeds = d.preferenceAmount + d.participationAmount + d.conversionValue; });

  return { exitValuation: input.exitValuation, totalProceeds: input.exitValuation, distribution };
}
```

**Testing:**
- **Unit:** Simple 1x non-participating preferred + common: at $5M exit with $3M invested -> preferred gets $3M, common gets $2M
- **Unit:** Same at $20M exit -> preferred converts (receives more as common than $3M preference)
- **Unit:** 1x participating preferred: at $10M exit -> preferred gets $3M preference + pro-rata of remaining $7M
- **Unit:** Participating with 3x cap: total to preferred capped at $9M (3x $3M invested)
- **Unit:** Multi-class waterfall: Series B senior to Series A, both senior to common -> correct priority allocation
- **Unit:** Pari passu: Series A and Series B at same seniority -> split preference pro-rata by invested amount
- **Unit:** Edge case: exit valuation below total preferences -> senior class gets all, junior gets nothing
- **Unit:** Edge case: exit valuation of $0 -> all classes get $0

### Task 5.2: Scenario Modeling UI

**What:** Interactive tool for modeling "what-if" scenarios: new rounds, option pool changes, secondary sales, exits.

**Design:**
```tsx
// apps/web/src/components/scenario/ScenarioModeler.tsx
'use client';

export function ScenarioModeler({ companyId }: { companyId: string }) {
  const [exitValuation, setExitValuation] = useState(50_000_000);
  const [scenarios, setScenarios] = useState<Scenario[]>([]);

  // Slider for exit valuation from $0 to $1B
  // Waterfall chart updates in real-time as slider moves
  // Table showing proceeds per stakeholder at selected exit value

  return (
    <div>
      <ExitValuationSlider value={exitValuation} onChange={setExitValuation} />
      <WaterfallChart exitValuation={exitValuation} companyId={companyId} />
      <ProceedsTable exitValuation={exitValuation} companyId={companyId} />
      <ScenarioComparison scenarios={scenarios} />
    </div>
  );
}
```

**Testing:**
- **E2E:** Admin opens Scenario Modeling -> adjusts exit valuation slider -> waterfall chart and proceeds table update in real time
- **E2E:** Admin saves two scenarios (e.g., "$50M exit" and "$100M exit") -> comparison view shows side-by-side proceeds
- **Unit:** Waterfall chart data transforms correctly for Recharts bar chart format

### Definition of Done -- Phase 5
- [ ] Waterfall engine produces correct exit proceeds for non-participating, participating, and capped-participating preferred stock
- [ ] Multi-class waterfalls with varying seniority levels work correctly
- [ ] Interactive scenario modeler with exit valuation slider and real-time chart updates
- [ ] Scenario comparison view for side-by-side analysis
- [ ] Dilution modeling for hypothetical new rounds

---

## Phase 6: Investor & Employee Portals

**Goal:** Stakeholder-facing portals with appropriate access tiers for investors and employees.

**Duration estimate:** 2-3 weeks

### Task 6.1: Investor Portal

**What:** Limited-access portal where investors see their holdings, ownership percentage, documents, and vesting status.

**Design:**
```tsx
// apps/web/src/app/(investor)/dashboard/page.tsx
export default async function InvestorDashboard() {
  const session = await auth();
  const stakeholderId = session.user.companies[0].stakeholderId;

  const holdings = await getStakeholderHoldings(stakeholderId);
  const documents = await getStakeholderDocuments(stakeholderId);
  const capTablePosition = await getStakeholderCapTablePosition(stakeholderId);

  return (
    <div>
      <OwnershipSummaryCard
        totalShares={capTablePosition.totalShares}
        ownershipPercentage={capTablePosition.ownershipPercentage}
        estimatedValue={capTablePosition.estimatedValue}
      />
      <HoldingsTable holdings={holdings} />
      <DocumentsList documents={documents} />
    </div>
  );
}
```

**Testing:**
- **E2E:** Investor logs in via magic link -> sees only their holdings, not the full cap table
- **E2E:** Investor cannot access admin routes (securities management, company settings)
- **Integration:** Investor API returns only securities where `stakeholder_id` matches the authenticated user's linked stakeholder
- **Integration:** Investor can download documents associated with their securities
- **Security:** Investor A cannot see Investor B's holdings even with direct API calls (RLS + application auth)

### Task 6.2: Employee Equity Portal

**What:** Employee-facing portal showing grants, vesting progress, exercise estimator, and tax planning information.

**Design:**
```tsx
// apps/web/src/app/(employee)/equity/page.tsx
export default async function EmployeeEquityPage() {
  const session = await auth();
  const stakeholderId = session.user.companies[0].stakeholderId;

  const grants = await getStakeholderGrants(stakeholderId);
  const vestingSnapshots = grants.map(grant => ({
    grant,
    vesting: calculateVesting(grant.terms.vesting, new Date()),
  }));

  return (
    <div>
      <EquitySummaryCards
        totalGranted={vestingSnapshots.reduce((s, v) => s + v.grant.quantity, 0)}
        totalVested={vestingSnapshots.reduce((s, v) => s + v.vesting.vestedShares, 0)}
        totalExercised={grants.reduce((s, g) => s + (g.terms.shares_exercised || 0), 0)}
      />
      {vestingSnapshots.map(({ grant, vesting }) => (
        <GrantCard key={grant.id} grant={grant} vesting={vesting} />
      ))}
      <ExerciseEstimator grants={grants} />
    </div>
  );
}
```

**Testing:**
- **E2E:** Employee logs in -> sees grant summary cards (total granted, vested, exercised)
- **E2E:** Each grant shows vesting progress bar, next vest date, and exercisable shares
- **E2E:** Exercise estimator shows potential tax implications at different exercise amounts
- **Integration:** Employee can initiate exercise request through the portal
- **Security:** Employee cannot see other employees' grants

### Task 6.3: Document Management & E-Signature

**What:** Upload, store, and manage equity-related documents. Integrate DocuSign for grant agreement signing.

**Design:**
```typescript
// apps/web/src/lib/integrations/docusign/client.ts
export async function createEnvelope(params: {
  documentBase64: string;
  signers: Array<{ name: string; email: string; role: string }>;
  subject: string;
}): Promise<{ envelopeId: string }> {
  const apiClient = new docusign.ApiClient();
  apiClient.setBasePath(process.env.DOCUSIGN_BASE_PATH);
  apiClient.addDefaultHeader('Authorization', `Bearer ${await getAccessToken()}`);

  const envelopesApi = new docusign.EnvelopesApi(apiClient);
  const result = await envelopesApi.createEnvelope(process.env.DOCUSIGN_ACCOUNT_ID, {
    envelopeDefinition: {
      emailSubject: params.subject,
      documents: [{
        documentBase64: params.documentBase64,
        name: 'Grant Agreement',
        fileExtension: 'pdf',
        documentId: '1',
      }],
      recipients: {
        signers: params.signers.map((s, i) => ({
          email: s.email,
          name: s.name,
          recipientId: String(i + 1),
          routingOrder: String(i + 1),
        })),
      },
      status: 'sent',
    },
  });

  return { envelopeId: result.envelopeId };
}
```

**Testing:**
- **Integration:** Document upload to S3-compatible storage -> document record created with file_path
- **Integration:** DocuSign envelope created for grant agreement with grantee and company officer as signers
- **Integration:** DocuSign webhook callback updates document status (sent -> signed -> completed)
- **E2E:** Admin sends grant agreement for signature -> employee receives email -> signs -> document status updates in portal

### Definition of Done -- Phase 6
- [ ] Investor portal shows holdings, ownership percentage, and documents
- [ ] Employee portal shows grants with vesting progress and exercise estimator
- [ ] Portal access is scoped to authenticated stakeholder's own data
- [ ] Document upload, storage, and retrieval working
- [ ] DocuSign e-signature integration functional for grant agreements
- [ ] Magic link authentication works for portal access

---

## Phase 7: Compliance Monitoring & Financial Reporting

**Goal:** Proactive compliance alerts (Rule 701, Rule 12g, ISO limits, option expiration) and ASC 718 reporting.

**Duration estimate:** 3-4 weeks

### Task 7.1: Rule 701 Monitoring

**What:** Track rolling 12-month compensatory equity issuance and alert when approaching $10M disclosure threshold.

**Design:**
```typescript
// packages/calculations/src/rule701.ts
export async function calculateRule701Status(
  db: PrismaClient,
  companyId: string,
  asOfDate: Date = new Date()
): Promise<{
  rolling12MonthIssuance: number;
  percentageOfThreshold: number;
  thresholdExceeded: boolean;
  disclosureRequired: boolean;
}> {
  const windowStart = addMonths(asOfDate, -12);

  const result = await db.$queryRaw<[{ total: number }]>`
    SELECT COALESCE(SUM(
      CASE
        WHEN security_type = 'stock_option' THEN quantity * (terms->>'fmv_at_grant')::NUMERIC
        WHEN security_type = 'rsu' THEN quantity * (terms->>'fmv_at_grant')::NUMERIC
        ELSE quantity * COALESCE((terms->>'cost_basis_per_share')::NUMERIC, 0)
      END
    ), 0) AS total
    FROM securities
    WHERE company_id = ${companyId}::UUID
      AND security_type IN ('stock_option', 'rsu')
      AND issue_date BETWEEN ${windowStart}::DATE AND ${asOfDate}::DATE
      AND status != 'cancelled'
  `;

  const total = Number(result[0].total);
  return {
    rolling12MonthIssuance: total,
    percentageOfThreshold: total / 10_000_000,
    thresholdExceeded: total > 10_000_000,
    disclosureRequired: total > 10_000_000,
  };
}
```

**Testing:**
- **Unit:** $8M in rolling 12-month issuances -> percentageOfThreshold = 0.8, thresholdExceeded = false
- **Unit:** $12M in rolling 12-month issuances -> thresholdExceeded = true, disclosureRequired = true
- **Integration:** System generates compliance alert when threshold reaches 80%, 90%, and 100%
- **Integration:** Cancelled grants excluded from Rule 701 calculation
- **Integration:** Only compensatory issuances counted (not investor share purchases)

### Task 7.2: Option Expiration & ISO Limit Monitoring

**What:** Track approaching option expirations and ISO $100K annual limit per employee.

**Design:**
```typescript
// packages/calculations/src/compliance.ts
export async function checkOptionExpirations(
  db: PrismaClient,
  companyId: string,
  warningDaysOut: number = 90
): Promise<ExpirationAlert[]> {
  const warningDate = addDays(new Date(), warningDaysOut);

  return db.$queryRaw<ExpirationAlert[]>`
    SELECT
      s.id AS security_id,
      st.display_name AS stakeholder_name,
      st.email,
      s.quantity AS total_shares,
      (s.terms->>'shares_vested')::INTEGER - (s.terms->>'shares_exercised')::INTEGER AS exercisable_shares,
      (s.terms->>'expiration_date')::DATE AS expiration_date,
      (s.terms->>'expiration_date')::DATE - CURRENT_DATE AS days_until_expiration
    FROM securities s
    JOIN stakeholders st ON st.id = s.stakeholder_id
    WHERE s.company_id = ${companyId}::UUID
      AND s.security_type = 'stock_option'
      AND s.status = 'active'
      AND (s.terms->>'expiration_date')::DATE <= ${warningDate}::DATE
    ORDER BY (s.terms->>'expiration_date')::DATE ASC
  `;
}

export async function checkIso100KLimit(
  db: PrismaClient,
  companyId: string,
  stakeholderId: string,
  calendarYear: number
): Promise<{ totalIsoFmv: number; remainingCapacity: number; limitExceeded: boolean }> {
  // Calculate total FMV of ISO shares first exercisable in the calendar year
  const result = await db.$queryRaw<[{ total_fmv: number }]>`
    SELECT COALESCE(SUM(
      s.quantity * (s.terms->>'fmv_at_grant')::NUMERIC
    ), 0) AS total_fmv
    FROM securities s
    WHERE s.company_id = ${companyId}::UUID
      AND s.stakeholder_id = ${stakeholderId}::UUID
      AND s.security_type = 'stock_option'
      AND s.terms->>'grant_type' = 'iso'
      AND s.status = 'active'
      AND EXTRACT(YEAR FROM (s.terms->'vesting'->>'start_date')::DATE) <= ${calendarYear}
  `;

  const totalFmv = Number(result[0].total_fmv);
  return {
    totalIsoFmv: totalFmv,
    remainingCapacity: Math.max(0, 100_000 - totalFmv),
    limitExceeded: totalFmv > 100_000,
  };
}
```

**Testing:**
- **Integration:** Options expiring in 60 days -> alert generated with stakeholder name and exercisable shares
- **Integration:** ISO grants totaling $95K FMV in a calendar year -> remaining capacity = $5K, limitExceeded = false
- **Integration:** ISO grants totaling $120K -> limitExceeded = true (excess automatically treated as NSO per IRC 422)
- **Integration:** Post-termination exercise window tracking: employee terminated -> alert if exercise window closing in < 30 days

### Task 7.3: ASC 718 Stock Compensation Expense

**What:** Calculate stock-based compensation expense using Black-Scholes model for options and fair value for RSUs.

**Design:**
```typescript
// packages/calculations/src/asc718.ts

// Black-Scholes for option fair value
export function blackScholes(params: {
  stockPrice: number;       // S: current FMV per share
  strikePrice: number;      // K: exercise price
  timeToExpiry: number;     // T: years until expiration
  riskFreeRate: number;     // r: annual risk-free rate
  volatility: number;       // sigma: expected volatility
  dividendYield: number;    // q: expected dividend yield
}): number {
  const { stockPrice, strikePrice, timeToExpiry, riskFreeRate, volatility, dividendYield } = params;
  const d1 = (Math.log(stockPrice / strikePrice) +
    (riskFreeRate - dividendYield + 0.5 * volatility ** 2) * timeToExpiry) /
    (volatility * Math.sqrt(timeToExpiry));
  const d2 = d1 - volatility * Math.sqrt(timeToExpiry);
  return stockPrice * Math.exp(-dividendYield * timeToExpiry) * normalCDF(d1)
    - strikePrice * Math.exp(-riskFreeRate * timeToExpiry) * normalCDF(d2);
}

// Generate ASC 718 expense schedule for a grant
export function calculateAsc718ExpenseSchedule(
  grantFairValue: number,  // per-unit fair value from Black-Scholes or grant-date FMV (RSUs)
  totalUnits: number,
  vestingSchedule: VestingSchedule,
  grantDate: Date,
): Asc718Period[] {
  const totalExpense = grantFairValue * totalUnits;
  const periods: Asc718Period[] = [];
  const totalMonths = vestingSchedule.totalMonths;

  // Straight-line recognition over vesting period
  for (let month = 0; month < totalMonths; month++) {
    const periodStart = addMonths(grantDate, month);
    const periodEnd = addMonths(grantDate, month + 1);
    const periodExpense = totalExpense / totalMonths;
    const cumulative = periodExpense * (month + 1);

    periods.push({
      periodStart,
      periodEnd,
      expense: Math.round(periodExpense * 100) / 100,
      cumulativeExpense: Math.round(cumulative * 100) / 100,
    });
  }

  return periods;
}
```

**Testing:**
- **Unit:** Black-Scholes: S=$1.00, K=$1.00, T=6.25yr, r=4.2%, vol=65%, div=0% -> fair value approximately $0.68
- **Unit:** ASC 718 schedule: $0.68 fair value x 50,000 shares = $34,000 total expense over 48 months = $708.33/month
- **Unit:** Forfeiture handling: when grant is cancelled, remaining unrecognized expense is reversed
- **Integration:** ASC 718 report generates quarterly expense summary across all active grants
- **Integration:** Report exportable as CSV for accounting system import

### Task 7.4: Compliance Dashboard

**What:** Unified dashboard showing all compliance alerts, thresholds, and action items.

**Testing:**
- **E2E:** Dashboard shows Rule 701 progress bar (80% of $10M threshold), pending option expirations, ISO limit warnings
- **E2E:** Clicking an alert navigates to the relevant security or stakeholder
- **Integration:** Compliance check runs on every equity transaction and on a daily scheduled basis

### Definition of Done -- Phase 7
- [ ] Rule 701 rolling 12-month issuance tracked with alerts at 80%, 90%, 100% of $10M threshold
- [ ] Option expiration alerts surface 90, 60, and 30 days before expiry
- [ ] ISO $100K annual limit enforced on new grants and monitored for existing grants
- [ ] ASC 718 Black-Scholes calculation produces correct option fair values
- [ ] ASC 718 expense schedules generated for all active grants
- [ ] Compliance dashboard aggregates all alerts in a single view
- [ ] Rule 12g shareholder count monitoring implemented

---

## Phase 8: AI-Powered Features

**Goal:** Natural-language scenario modeling, AI-drafted investor updates, and intelligent compliance alerts.

**Duration estimate:** 3-4 weeks

### Task 8.1: Conversational Scenario Modeling

**What:** AI chat interface that answers questions like "what happens to my ownership if we raise $8M at $40M pre-money with a 10% option pool top-up?"

**Design:**
```typescript
// apps/web/src/lib/ai/scenario-agent.ts
import { anthropic } from '@ai-sdk/anthropic';
import { generateText, tool } from 'ai';
import { z } from 'zod';

const scenarioTools = {
  model_round: tool({
    description: 'Model a new funding round and return the pro-forma cap table',
    parameters: z.object({
      preMoneyValuation: z.number(),
      newMoneyRaised: z.number(),
      optionPoolIncrease: z.number().optional(),
    }),
    execute: async (params) => {
      return modelFundingRound(db, { companyId, ...params });
    },
  }),
  calculate_waterfall: tool({
    description: 'Calculate exit proceeds distribution at a given exit valuation',
    parameters: z.object({ exitValuation: z.number() }),
    execute: async (params) => {
      return calculateWaterfall({ exitValuation: params.exitValuation, stockClasses });
    },
  }),
  get_ownership: tool({
    description: 'Get current ownership for a specific stakeholder',
    parameters: z.object({ stakeholderName: z.string() }),
    execute: async (params) => {
      return getStakeholderOwnership(db, companyId, params.stakeholderName);
    },
  }),
  get_cap_table: tool({
    description: 'Get the current cap table summary',
    parameters: z.object({}),
    execute: async () => {
      return getCapTableSummary(companyId);
    },
  }),
};

export async function handleScenarioQuery(companyId: string, userMessage: string) {
  const result = await generateText({
    model: anthropic('claude-sonnet-4-20250514'),
    system: `You are a cap table analyst. Use the provided tools to answer questions about
      equity ownership, dilution, funding rounds, and exit scenarios. Always show specific
      numbers and percentages. When modeling rounds, show before and after ownership.`,
    messages: [{ role: 'user', content: userMessage }],
    tools: scenarioTools,
    maxSteps: 5,
  });

  return result.text;
}
```

**Testing:**
- **Integration:** Query "what is my current ownership?" -> tool call to `get_cap_table` -> returns formatted ownership table
- **Integration:** Query "model a $5M Series A at $20M pre-money" -> tool call to `model_round` -> returns pro-forma with dilution impact
- **Integration:** Query "what do I get if we exit at $100M?" -> tool call to `calculate_waterfall` -> returns proceeds by stakeholder
- **Integration:** Multi-step query "raise $8M at $40M pre-money with 10% pool, then what do founders get at $200M exit?" -> chains model_round + calculate_waterfall
- **E2E:** User types question in chat -> streaming response with formatted tables and numbers

### Task 8.2: AI-Drafted Investor Updates

**What:** AI generates investor update drafts from cap table data, financial metrics, and milestone inputs.

**Testing:**
- **Integration:** AI drafts update including: current round status, ownership changes since last update, key metrics, milestones
- **E2E:** Admin clicks "Draft Investor Update" -> AI generates draft -> admin reviews and edits -> sends to investors via portal

### Task 8.3: Intelligent Compliance Monitoring

**What:** AI layer that analyzes cap table state against regulatory thresholds and generates contextual, actionable alerts.

**Testing:**
- **Integration:** AI explains Rule 701 implications in plain language when threshold approaches
- **Integration:** AI identifies options approaching expiration and drafts notification emails to holders
- **Integration:** AI flags potential 83(b) election windows for early-exercisable grants

### Definition of Done -- Phase 8
- [ ] Natural-language scenario modeling answers dilution, round, and exit questions correctly
- [ ] AI uses tools to query real cap table data (not hallucinated numbers)
- [ ] Investor update drafts include accurate cap table data
- [ ] AI compliance monitoring generates actionable, contextualized alerts
- [ ] Streaming responses display in the chat interface

---

## Phase 9: Integrations & Migration

**Goal:** HRIS, accounting, e-signature integrations, OCF import/export, and Carta migration.

**Duration estimate:** 3-4 weeks

### Task 9.1: OCF Import/Export

**What:** Import and export cap tables in Open Cap Format (OCF) JSON for interoperability with the law firm and equity platform ecosystem.

**Design:**
```typescript
// packages/ocf/src/export.ts
import { OcfManifest, OcfIssuer, OcfStakeholder, OcfStockClass } from './types';

export async function exportToOcf(db: PrismaClient, companyId: string): Promise<OcfManifest> {
  const company = await db.company.findUniqueOrThrow({ where: { id: companyId } });
  const stakeholders = await db.stakeholder.findMany({ where: { companyId } });
  const stockClasses = await db.stockClass.findMany({ where: { companyId } });
  const securities = await db.security.findMany({ where: { companyId } });
  const valuations = await db.valuation.findMany({ where: { companyId } });

  return {
    file_type: 'OCF_MANIFEST_FILE',
    ocf_version: '1.1.0',
    issuer: mapCompanyToOcfIssuer(company),
    as_of: new Date().toISOString().split('T')[0],
    generated_at: new Date().toISOString(),
    items: [
      ...stakeholders.map(mapStakeholderToOcf),
      ...stockClasses.map(mapStockClassToOcf),
      ...securities.map(mapSecurityToOcfTransaction),
      ...valuations.map(mapValuationToOcf),
    ],
  };
}
```

**Testing:**
- **Integration:** Export company cap table -> valid OCF JSON that passes OCF-Tools xState validation
- **Integration:** Import OCF file -> creates company, stakeholders, stock classes, and securities with correct relationships
- **Integration:** Round-trip: export -> import into fresh database -> export again -> both exports are identical
- **Unit:** Each OCF object type mapper produces valid JSON matching the OCF schema

### Task 9.2: Carta Migration Importer

**What:** Import cap table data from Carta CSV/Excel exports and reconstruct the cap table with high fidelity.

**Testing:**
- **Integration:** Import Carta CSV export -> stakeholders, stock classes, grants, and holdings recreated
- **Integration:** Handle Carta-specific field naming conventions and map to internal schema
- **E2E:** Admin clicks "Import from Carta" -> uploads CSV -> preview shows parsed data -> confirms -> cap table populated

### Task 9.3: HRIS Integration (Merge API)

**What:** Integrate Merge Unified HRIS API for employee record sync (Gusto, Rippling, BambooHR, Personio, etc.)

**Testing:**
- **Integration:** New hire in HRIS -> stakeholder record created in cap table
- **Integration:** Employee termination in HRIS -> stakeholder employment_status updated, vesting stops, post-termination exercise window starts
- **Integration:** HRIS sync handles 200+ platforms through single Merge integration

### Task 9.4: Accounting Integration (QuickBooks/Xero)

**What:** Export ASC 718 journal entries to QuickBooks and Xero.

**Testing:**
- **Integration:** ASC 718 quarterly expense -> journal entry created in QuickBooks with correct accounts and amounts
- **Integration:** QuickBooks OAuth 2.0 flow -> token stored -> periodic sync

### Task 9.5: REST API & OpenAPI Specification

**What:** Publish a versioned REST API with OpenAPI 3.1 documentation for partner integrations.

**Testing:**
- **Integration:** All API endpoints respond with correct status codes and envelope format
- **Integration:** OpenAPI spec validates against OAS 3.1 schema
- **E2E:** API key authentication works for partner access
- **E2E:** Rate limiting enforced on API endpoints

### Definition of Done -- Phase 9
- [ ] OCF import and export produce valid, schema-compliant JSON
- [ ] Carta CSV import reconstructs cap table with >95% fidelity
- [ ] HRIS integration syncs employee records from at least Gusto and Rippling
- [ ] QuickBooks integration exports ASC 718 journal entries
- [ ] REST API documented with OpenAPI 3.1 specification
- [ ] API key and OAuth 2.0 authentication for partner access

---

## Phase 10: AI-Powered 409A Valuation Engine

**Goal:** Built-in 409A valuation capability using AI for comparable company selection, DCF modeling, and defensible report generation.

**Duration estimate:** 4-5 weeks

### Task 10.1: Comparable Company Selection

**What:** AI-powered selection of comparable public companies from SEC EDGAR data for market approach valuation.

**Design:**
```typescript
// apps/web/src/lib/ai/valuation/comparables.ts
export async function selectComparableCompanies(params: {
  industry: string;
  revenueRange: [number, number];
  stage: string;
  geography: string;
}): Promise<ComparableCompany[]> {
  // 1. Query SEC EDGAR for companies in similar SIC codes
  const edgarResults = await queryEdgarByIndustry(params.industry);

  // 2. AI selects most relevant comparables based on business model similarity
  const aiSelected = await generateObject({
    model: anthropic('claude-sonnet-4-20250514'),
    schema: comparableSelectionSchema,
    prompt: `Select 5-8 comparable public companies for a ${params.industry} company
      at ${params.stage} stage with revenue in the range $${params.revenueRange[0]}-$${params.revenueRange[1]}.
      Available companies: ${JSON.stringify(edgarResults)}`,
  });

  // 3. Pull financial metrics (revenue multiples, EBITDA multiples) from EDGAR XBRL data
  return enrichWithFinancials(aiSelected.companies);
}
```

**Testing:**
- **Integration:** SaaS company at seed stage -> AI selects SaaS-focused public comparables, not hardware companies
- **Integration:** Selected comparables include revenue multiples and enterprise value data
- **Unit:** EDGAR API rate limiting respected (10 req/sec)

### Task 10.2: DCF Model & Valuation Report

**What:** Generate a 409A-compliant valuation using DCF methodology with AI-assisted parameter selection and defensible report generation.

**Testing:**
- **Integration:** DCF model produces FMV per share with documented assumptions
- **Integration:** Valuation report includes: methodology selection rationale, comparable company analysis, DCF inputs, discount for lack of marketability (DLOM), discount for lack of control (DLOC)
- **Integration:** Generated report is PDF-exportable for board and auditor review
- **Unit:** DLOM calculation uses put option model (Chaffe) or restricted stock study approach

### Task 10.3: Valuation Lifecycle Management

**What:** Manage 409A valuation lifecycle (draft -> active -> superseded) with automatic grant FMV linkage.

**Testing:**
- **Integration:** New valuation completed -> previous valuation status set to 'superseded'
- **Integration:** New option grants automatically link to the active 409A valuation
- **Integration:** Alert generated when valuation is older than 12 months or a material event has occurred

### Definition of Done -- Phase 10
- [ ] AI selects comparable companies from SEC EDGAR data
- [ ] DCF valuation model produces defensible FMV per share
- [ ] 409A report generated with full methodology documentation
- [ ] Valuation lifecycle (draft -> active -> superseded) managed automatically
- [ ] New grants link to active valuation; exercise prices validated against FMV

---

## Phase 11: Multi-Jurisdiction Support

**Goal:** UK EMI, French BSPCE, and EU equity instrument support.

**Duration estimate:** 3-4 weeks

### Task 11.1: UK EMI Options

**What:** Support Enterprise Management Incentives grant workflow including HMRC notification tracking and valuation linkage.

**Design:**
```typescript
// EMI-specific terms (stored in securities.terms JSONB -- no DDL migration needed)
const emiTermsSchema = z.object({
  grant_type: z.literal('emi'),
  exercise_price: z.number().positive(),
  hmrc_valuation_ref: z.string().optional(),
  hmrc_notification_date: z.string().date().optional(),
  hmrc_notification_deadline: z.string().date(),  // grant_date + 92 days
  emi_qualifying_conditions: z.object({
    working_time_commitment: z.number().min(25),  // minimum 25 hours/week
    not_connected_person: z.boolean(),
    within_individual_limit: z.boolean(),
    individual_limit_value: z.number().max(250_000),
  }),
  // ... standard vesting fields
});
```

**Testing:**
- **Integration:** EMI grant created with HMRC notification deadline = grant_date + 92 days
- **Integration:** Alert generated if HMRC notification deadline is approaching without notification_date being set
- **Integration:** EMI individual limit ($250K) enforced per employee
- **Integration:** EMI grant appears correctly in cap table with UK-specific fields

### Task 11.2: French BSPCE & German ESOP

**What:** Support BSPCE warrants for French companies and German virtual stock option plans.

**Testing:**
- **Integration:** BSPCE grant with French tax regime fields stored in JSONB terms
- **Integration:** BSPCE eligibility criteria (company age, shareholder structure) validated at grant time
- **Integration:** German ESOP virtual shares tracked separately from real equity

### Task 11.3: IFRS 2 Reporting

**What:** Stock-based compensation expense calculation under IFRS 2 for companies reporting under international standards.

**Testing:**
- **Unit:** IFRS 2 fair value calculation (same Black-Scholes model, different disclosure requirements)
- **Integration:** IFRS 2 report format differs from ASC 718 (different disclosure granularity)

### Definition of Done -- Phase 11
- [ ] UK EMI grants supported with HMRC notification tracking
- [ ] French BSPCE grants supported with eligibility validation
- [ ] IFRS 2 reporting alternative to ASC 718
- [ ] Multi-jurisdiction stakeholders with country-specific tax identifiers
- [ ] No DDL migrations required for jurisdiction additions (JSONB terms + app-layer validation)

---

## Phase 12: Production Hardening & Launch

**Goal:** Security audit, performance optimization, deployment pipeline, and documentation for production readiness.

**Duration estimate:** 3-4 weeks

### Task 12.1: Security Hardening

**What:** Comprehensive security review covering PII encryption, API security, and penetration testing.

**Design:**
- Encrypt all tax_id fields at rest using application-level encryption (AES-256-GCM) with key management via AWS KMS or Hashicorp Vault
- Implement rate limiting on all API endpoints (100 req/min for authenticated, 10 req/min for unauthenticated)
- Add Content Security Policy headers, CORS restrictions, and CSRF protection
- Implement DPoP (RFC 9449) for API token binding
- Audit logging for all authentication events and administrative actions

**Testing:**
- **Security:** SQL injection test suite against all raw SQL queries (especially JSONB operations)
- **Security:** XSS test suite against all user-input rendering paths
- **Security:** IDOR test: User A attempts to access User B's resources via direct API calls -> 403 for all endpoints
- **Security:** RLS bypass attempt: application connects without setting `app.current_company_id` -> no data returned
- **Security:** Rate limiting: 101st request in 60 seconds -> 429 Too Many Requests
- **Security:** Encrypted PII fields: direct database query shows ciphertext, not plaintext SSN/EIN

### Task 12.2: Performance Optimization

**What:** Database query optimization, caching, and load testing.

**Testing:**
- **Performance:** Cap table query for company with 500 stakeholders and 2,000 securities completes in < 200ms
- **Performance:** Waterfall calculation for 10 stock classes at 100 exit valuations completes in < 500ms
- **Performance:** Rule 701 rolling 12-month calculation with 10,000 historical grants completes in < 1s
- **Performance:** Concurrent API load: 100 simultaneous users performing cap table reads -> p99 latency < 500ms
- **Performance:** JSONB GIN index queries (containment searches) perform at < 50ms for tables with 100K rows

### Task 12.3: Self-Hosted Deployment (Docker Compose)

**What:** Production-ready Docker Compose configuration with PostgreSQL, the application, and all dependencies.

**Design:**
```yaml
# docker/docker-compose.yml
version: '3.8'
services:
  app:
    build:
      context: ..
      dockerfile: docker/Dockerfile
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://captable:${DB_PASSWORD}@db:5432/captable
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      NEXTAUTH_URL: ${NEXTAUTH_URL}
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: captable
      POSTGRES_USER: captable
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U captable"]
      interval: 5s
      timeout: 5s
      retries: 5

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    volumes:
      - minio_data:/data
    ports:
      - "9000:9000"
      - "9001:9001"

volumes:
  pgdata:
  minio_data:
```

**Testing:**
- **E2E:** `docker compose up` -> application accessible at localhost:3000 with functional database
- **E2E:** Complete workflow: create company -> add stakeholders -> issue shares -> view cap table -> all working in Docker
- **Integration:** Database migrations run automatically on first startup
- **Integration:** MinIO (S3-compatible) stores documents successfully

### Task 12.4: CI/CD Pipeline & Automated Testing

**What:** GitHub Actions pipeline with build, test, security scan, and deployment stages.

**Testing:**
- **CI:** PR triggers: lint, type-check, unit tests, integration tests (Testcontainers), E2E tests (Playwright)
- **CI:** Main branch merge triggers: build Docker image, push to registry, deploy to staging
- **CI:** Dependency vulnerability scan (npm audit, Snyk) on every PR
- **CI:** Database migration dry-run on every PR

### Task 12.5: Documentation & API Reference

**What:** User documentation, API reference, self-hosting guide, and contributor guide.

**Testing:**
- **Manual:** Self-hosting guide: fresh Ubuntu 24.04 server -> follow guide -> application running in < 30 minutes
- **Manual:** API reference: all endpoints documented with request/response examples
- **Manual:** Contributor guide: new developer can set up development environment and run tests in < 15 minutes

### Definition of Done -- Phase 12
- [ ] All PII encrypted at rest; encryption key management operational
- [ ] Rate limiting, CORS, CSP, and CSRF protections active
- [ ] Security penetration test completed with no critical findings
- [ ] Performance benchmarks met for all key queries (see Task 12.2)
- [ ] Docker Compose self-hosted deployment working end-to-end
- [ ] CI/CD pipeline: PR checks + staging deployment + production deployment
- [ ] OpenAPI 3.1 specification published and accessible
- [ ] Self-hosting documentation complete
- [ ] OSS licence finalized (MIT or Apache 2.0)
- [ ] CHANGELOG and release process established

---

## Summary

| Phase | Name | Duration | Dependencies | Key Deliverable |
|-------|------|----------|-------------|-----------------|
| 1 | Foundation & Core Infrastructure | 3-4 weeks | None | Auth, multi-tenant DB, company/stakeholder CRUD |
| 2 | Securities Structure & Stock Issuance | 3-4 weeks | Phase 1 | Cap table with share issuance and transfers |
| 3 | Vesting Schedules & Option Grants | 3-4 weeks | Phase 2 | Option grants (ISO/NSO), vesting engine, exercise workflow |
| 4 | Convertible Instruments & Fundraising | 3-4 weeks | Phase 2 | SAFEs, notes, funding round modeling and execution |
| 5 | Waterfall Analysis & Scenario Modeling | 2-3 weeks | Phases 3, 4 | Exit waterfall engine, interactive scenario tool |
| 6 | Investor & Employee Portals | 2-3 weeks | Phase 5 | Stakeholder-facing portals with doc management |
| 7 | Compliance Monitoring & Reporting | 3-4 weeks | Phase 6 | Rule 701, ISO limits, ASC 718, compliance dashboard |
| 8 | AI-Powered Features | 3-4 weeks | Phase 6 | Conversational scenarios, investor update drafting |
| 9 | Integrations & Migration | 3-4 weeks | Phase 6 | OCF, Carta import, HRIS, accounting, REST API |
| 10 | AI-Powered 409A Engine | 4-5 weeks | Phases 7, 8 | Comparable selection, DCF model, valuation reports |
| 11 | Multi-Jurisdiction Support | 3-4 weeks | Phase 7 | UK EMI, French BSPCE, IFRS 2 |
| 12 | Production Hardening & Launch | 3-4 weeks | All prior phases | Security, performance, deployment, documentation |

**Total estimated duration:** 36-48 weeks (9-12 months) with a single team of 2-3 engineers.

**MVP (Phases 1-6):** 16-21 weeks (4-5 months) delivers a functional cap table with grants, fundraising, waterfalls, and stakeholder portals.
