# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Startup Cap Table Manager · Created: 2026-05-12

## Philosophy

This model uses a conventional relational backbone for core entities (companies, stakeholders, stock classes, grants) but stores jurisdiction-specific fields, instrument-specific terms, vesting variations, and extensible metadata in PostgreSQL JSONB columns. The result is a schema with fewer tables than a fully normalised model, faster time-to-MVP, and the ability to support new jurisdictions (UK EMI, French BSPCE, German ESOPs) and instrument types without DDL migrations.

The core principle is **structured core, flexible edges**: the fields that are universal across every cap table (company name, stakeholder identity, share count, exercise price, grant date) are relational columns with type constraints and indexes. The fields that vary by jurisdiction, instrument type, or customer configuration (EMI notification dates, BSPCE eligibility criteria, custom vesting triggers, side letter terms) are stored in well-documented JSONB columns with JSON Schema validation at the application layer.

This pattern is widely used in modern SaaS applications — Stripe stores payment method details in JSONB, Shopify uses JSONB for product metafields, and most multi-tenant B2B platforms use JSONB for customer-configurable fields. For a cap table platform that must support US ISOs, UK EMI options, French BSPCEs, and future jurisdictions without a schema migration per country, JSONB provides the extensibility needed while keeping core data relational.

**Best for:** Teams building a multi-jurisdiction platform that needs rapid iteration, fast MVP delivery, and the ability to add new equity instrument types and jurisdictions without schema migrations.

**Trade-offs:**
- Pro: Fewer tables (~15) mean faster development, simpler migrations, and easier onboarding for new developers
- Pro: New jurisdictions and instrument types require no DDL changes — just new JSONB field documentation
- Pro: JSONB columns can be indexed with GIN indexes for fast containment queries
- Pro: PostgreSQL JSONB operators (`->`, `->>`, `@>`, `?`) enable rich querying without full decomposition
- Pro: Natural fit for OCF import/export — OCF's JSON payloads map directly to JSONB columns
- Con: No database-level type constraints on JSONB fields — validation must be enforced at the application layer
- Con: JSONB columns can become "schema-less dumping grounds" without disciplined documentation
- Con: Complex queries across JSONB fields (e.g., "all grants with EMI notification date > X") require GIN indexes and are slower than indexed relational columns
- Con: JSONB payloads are harder to introspect in ad-hoc SQL queries — developers must know the JSON structure
- Con: Reporting tools and BI connectors may struggle with JSONB columns without ETL flattening

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Open Cap Format (OCF) | OCF JSON objects map naturally to JSONB `terms` and `details` columns; round-trip fidelity is high |
| IRS Section 409A | Valuations table stores FMV; `terms` JSONB on grants stores 409A-specific methodology links |
| IRC §422 (ISO) | `terms.grant_type` in securities JSONB distinguishes ISO vs NSO; $100K limit computed from `terms.fmv_at_grant` |
| SEC Rule 701 | Computed from `securities` table with JSONB `terms.total_value` aggregated over rolling 12-month window |
| FASB ASC 718 | `reporting_data` JSONB on grants stores Black-Scholes inputs and per-period expense pre-computation |
| UK EMI (ITEPA 2003) | `terms.emi_notification_date`, `terms.hmrc_valuation_ref` stored in grant JSONB — no separate table needed |
| French BSPCE | `terms.bspce_eligibility`, `terms.french_tax_regime` stored in grant JSONB |
| ISO 3166-1 | `jurisdiction` relational column on companies; `terms.tax_jurisdiction` in stakeholder JSONB |
| GDPR / CCPA | PII in relational columns for indexing; extended PII in `details` JSONB for portability/erasure |
| JSON Schema | Application-layer validation of JSONB columns against versioned JSON Schemas |

---

## Core Tables

### Companies

```sql
CREATE TABLE companies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    legal_name          TEXT NOT NULL,
    dba_name            TEXT,
    jurisdiction        VARCHAR(10) NOT NULL,    -- ISO 3166-1 (e.g., 'US-DE')
    entity_type         VARCHAR(50) NOT NULL,
    country             VARCHAR(2) NOT NULL DEFAULT 'US',
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    -- Jurisdiction-specific and extensible fields
    details             JSONB NOT NULL DEFAULT '{}',
    /*  details example:
    {
        "ein": "12-3456789",
        "incorporation_date": "2024-01-15",
        "address": {
            "line_1": "123 Startup Ave",
            "city": "San Francisco",
            "state": "CA",
            "postal_code": "94105",
            "country": "US"
        },
        "fiscal_year_end": "12-31",
        "uk_company_number": "12345678",        -- UK-specific
        "french_siren": "123456789",            -- France-specific
        "german_hrb": "HRB 12345"              -- Germany-specific
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_companies_jurisdiction ON companies (jurisdiction);
CREATE INDEX idx_companies_status ON companies (status);
CREATE INDEX idx_companies_details ON companies USING GIN (details);
```

### Stakeholders

```sql
CREATE TABLE stakeholders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_type    VARCHAR(20) NOT NULL,     -- 'individual', 'entity'
    display_name        TEXT NOT NULL,             -- computed: "First Last" or entity name
    email               TEXT,
    relationship        VARCHAR(30) NOT NULL,      -- 'founder', 'employee', 'investor', 'advisor'
    country             VARCHAR(2) DEFAULT 'US',
    accredited_investor BOOLEAN DEFAULT FALSE,
    -- All other details in JSONB
    details             JSONB NOT NULL DEFAULT '{}',
    /*  details example (individual):
    {
        "first_name": "Alice",
        "last_name": "Chen",
        "tax_id": "encrypted:xxx-xx-xxxx",
        "tax_id_type": "ssn",
        "employment": {
            "status": "active",
            "start_date": "2024-03-01",
            "title": "CTO",
            "department": "Engineering"
        },
        "address": {
            "line_1": "456 Engineer St",
            "city": "San Francisco",
            "state": "CA",
            "postal_code": "94102",
            "country": "US"
        },
        "roles": ["shareholder", "option_holder", "board_member", "officer"],
        "gdpr_consent": {
            "granted_at": "2024-03-01T10:00:00Z",
            "legal_basis": "contract_performance"
        },
        "uk_ni_number": "AB123456C",             -- UK-specific
        "french_insee": "1234567890123"           -- France-specific
    }
    */
    /*  details example (entity):
    {
        "entity_name": "Sequoia Capital Fund XV",
        "entity_type": "limited_partnership",
        "tax_id": "encrypted:12-3456789",
        "tax_id_type": "ein",
        "registered_address": { ... },
        "contact_person": {
            "name": "John Smith",
            "email": "john@sequoia.com"
        },
        "lei": "5493001KJTIIGC8Y1R12"           -- Legal Entity Identifier (ISO 17442)
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stakeholders_company ON stakeholders (company_id);
CREATE INDEX idx_stakeholders_email ON stakeholders (email);
CREATE INDEX idx_stakeholders_relationship ON stakeholders (company_id, relationship);
CREATE INDEX idx_stakeholders_details ON stakeholders USING GIN (details);
```

### Stock Classes

```sql
CREATE TABLE stock_classes (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                TEXT NOT NULL,
    class_type          VARCHAR(20) NOT NULL,     -- 'common', 'preferred'
    authorized_shares   BIGINT NOT NULL,
    par_value           NUMERIC(10,6) DEFAULT 0.0001,
    price_per_share     NUMERIC(20,6),
    seniority           INTEGER NOT NULL DEFAULT 1,
    -- Preferred terms in JSONB (only populated for preferred stock)
    terms               JSONB NOT NULL DEFAULT '{}',
    /*  terms example (Series A Preferred):
    {
        "liquidation_preference_multiple": 1.0,
        "is_participating": true,
        "participation_cap_multiple": 3.0,
        "conversion_ratio": 1.0,
        "anti_dilution_type": "broad_weighted_average",
        "votes_per_share": 1.0,
        "cumulative_dividends": false,
        "dividend_rate": null,
        "board_seats": 1,
        "auto_convert_on_ipo": true,
        "auto_convert_threshold": 100000000,
        "protective_provisions": [
            "new_equity_issuance",
            "debt_above_threshold",
            "change_of_control",
            "amendment_to_charter"
        ],
        "pro_rata_rights": true,
        "information_rights": true,
        "registration_rights": "S-3"
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stock_classes_company ON stock_classes (company_id);
CREATE INDEX idx_stock_classes_seniority ON stock_classes (company_id, seniority);
```

### Stock Plans

```sql
CREATE TABLE stock_plans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stock_class_id      UUID NOT NULL REFERENCES stock_classes(id),
    plan_name           TEXT NOT NULL,
    plan_type           VARCHAR(30) NOT NULL,     -- 'iso', 'nso', 'rsu', 'mixed', 'emi', 'bspce'
    board_approval_date DATE NOT NULL,
    total_shares_reserved BIGINT NOT NULL,
    shares_issued       BIGINT NOT NULL DEFAULT 0,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    -- Jurisdiction-specific plan details
    terms               JSONB NOT NULL DEFAULT '{}',
    /*  terms example (US equity plan):
    {
        "shareholder_approval_date": "2024-06-15",
        "expiration_date": "2034-06-15",
        "evergreen_provision": false,
        "plan_document_id": "uuid-of-document"
    }
    */
    /*  terms example (UK EMI plan):
    {
        "hmrc_reference": "EMI/2024/001",
        "hmrc_notification_deadline": "2024-09-13",
        "qualifying_trade": true,
        "gross_assets_under_30m": true,
        "employees_under_250": true
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stock_plans_company ON stock_plans (company_id);
```

### Securities (Unified Table)

```sql
-- Single table for all security types with type-specific terms in JSONB
CREATE TABLE securities (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id      UUID NOT NULL REFERENCES stakeholders(id),
    security_type       VARCHAR(30) NOT NULL,
    -- Types: 'common_stock', 'preferred_stock', 'stock_option', 'rsu',
    --        'safe', 'convertible_note', 'warrant'
    stock_class_id      UUID REFERENCES stock_classes(id),
    stock_plan_id       UUID REFERENCES stock_plans(id),
    -- Universal fields present on every security
    quantity            BIGINT NOT NULL,           -- shares, units, or notional amount
    issue_date          DATE NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    -- Status: 'active', 'exercised', 'converted', 'cancelled', 'expired',
    --         'transferred', 'repurchased', 'outstanding'

    -- Type-specific terms (the flexible part)
    terms               JSONB NOT NULL DEFAULT '{}',

    /*  terms example: stock_option (US ISO)
    {
        "grant_type": "iso",
        "grant_number": "ISO-2024-001",
        "exercise_price": 0.50,
        "fmv_at_grant": 0.50,
        "valuation_id": "uuid-of-409a",
        "expiration_date": "2034-03-15",
        "vesting": {
            "start_date": "2024-03-15",
            "total_months": 48,
            "cliff_months": 12,
            "cliff_percentage": 0.25,
            "frequency": "monthly",
            "acceleration_single_trigger": false,
            "acceleration_double_trigger": true
        },
        "shares_vested": 12500,
        "shares_exercised": 0,
        "shares_cancelled": 0,
        "early_exercise_allowed": false,
        "post_termination_exercise_months": 3,
        "board_approval_date": "2024-03-10",
        "document_id": "uuid-of-grant-agreement"
    }
    */

    /*  terms example: stock_option (UK EMI)
    {
        "grant_type": "emi",
        "exercise_price": 0.30,
        "fmv_at_grant": 0.30,
        "hmrc_valuation_ref": "SAV/2024/12345",
        "hmrc_notification_date": "2024-06-10",
        "hmrc_notification_deadline": "2024-09-08",
        "emi_qualifying_conditions": {
            "working_time_commitment": 25,
            "not_connected_person": true,
            "within_individual_limit": true,
            "individual_limit_value": 120000
        },
        "expiration_date": "2034-03-15",
        "vesting": {
            "start_date": "2024-03-15",
            "total_months": 48,
            "cliff_months": 12,
            "cliff_percentage": 0.25,
            "frequency": "monthly"
        },
        "shares_vested": 12500,
        "shares_exercised": 0
    }
    */

    /*  terms example: safe (YC post-money)
    {
        "safe_type": "post_money",
        "investment_amount": 500000.00,
        "valuation_cap": 10000000.00,
        "discount_rate": null,
        "has_pro_rata_rights": true,
        "has_mfn_provision": false,
        "side_letter_terms": {
            "information_rights": true,
            "board_observer": false
        },
        "document_id": "uuid-of-safe-agreement"
    }
    */

    /*  terms example: convertible_note
    {
        "principal_amount": 250000.00,
        "interest_rate": 0.06,
        "interest_accrual_method": "simple",
        "valuation_cap": 8000000.00,
        "discount_rate": 0.20,
        "maturity_date": "2026-01-15",
        "qualified_financing_threshold": 1000000.00,
        "accrued_interest": 7500.00,
        "document_id": "uuid-of-note"
    }
    */

    /*  terms example: common_stock
    {
        "certificate_number": "CS-001",
        "cost_basis_per_share": 0.0001,
        "acquisition_type": "founding",
        "is_restricted": true,
        "restriction_end_date": "2028-03-15",
        "section_83b_filed": true,
        "section_83b_filing_date": "2024-04-10"
    }
    */

    -- Reporting / analytics pre-computation
    reporting_data      JSONB DEFAULT '{}',
    /*  reporting_data example (for ASC 718):
    {
        "asc_718": {
            "pricing_model": "black_scholes",
            "expected_volatility": 0.65,
            "risk_free_rate": 0.042,
            "expected_term_years": 6.25,
            "expected_dividend_yield": 0.0,
            "fair_value_per_unit": 0.28,
            "total_expense": 14000.00,
            "expense_schedule": [
                {"period": "2024-Q1", "amount": 875.00, "cumulative": 875.00},
                {"period": "2024-Q2", "amount": 875.00, "cumulative": 1750.00}
            ]
        }
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_securities_company ON securities (company_id);
CREATE INDEX idx_securities_stakeholder ON securities (stakeholder_id);
CREATE INDEX idx_securities_type ON securities (company_id, security_type);
CREATE INDEX idx_securities_status ON securities (company_id, status);
CREATE INDEX idx_securities_class ON securities (stock_class_id);
CREATE INDEX idx_securities_plan ON securities (stock_plan_id);
CREATE INDEX idx_securities_terms ON securities USING GIN (terms);

-- Partial indexes for active securities by type
CREATE INDEX idx_securities_active_options ON securities (company_id, stakeholder_id)
    WHERE security_type = 'stock_option' AND status = 'active';
CREATE INDEX idx_securities_outstanding_safes ON securities (company_id)
    WHERE security_type = 'safe' AND status = 'outstanding';
```

### Valuations

```sql
CREATE TABLE valuations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    valuation_type      VARCHAR(30) NOT NULL,     -- '409a', 'hmrc_emi', 'board_determined'
    valuation_date      DATE NOT NULL,
    price_per_share     NUMERIC(20,6) NOT NULL,
    effective_start_date DATE NOT NULL,
    effective_end_date  DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    -- Methodology and provider details in JSONB
    details             JSONB NOT NULL DEFAULT '{}',
    /*  details example:
    {
        "enterprise_value": 5000000.00,
        "methodology": "hybrid",
        "fair_value_level": 3,
        "provider_name": "AI Valuation Engine",
        "provider_type": "ai_assisted",
        "report_date": "2024-03-05",
        "report_document_id": "uuid-of-report",
        "inputs": {
            "revenue_multiple": 8.5,
            "comparable_companies": ["company-a", "company-b"],
            "dcf_discount_rate": 0.30,
            "dlom_discount": 0.25,
            "dloc_discount": 0.10
        }
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_valuations_company ON valuations (company_id);
CREATE INDEX idx_valuations_effective ON valuations (company_id, effective_start_date DESC);
CREATE UNIQUE INDEX idx_valuations_active ON valuations (company_id) WHERE status = 'active';
```

### Funding Rounds

```sql
CREATE TABLE funding_rounds (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    round_name          TEXT NOT NULL,
    round_type          VARCHAR(30) NOT NULL,
    stock_class_id      UUID REFERENCES stock_classes(id),
    pre_money_valuation NUMERIC(20,2),
    post_money_valuation NUMERIC(20,2),
    total_raised        NUMERIC(20,2),
    price_per_share     NUMERIC(20,6),
    status              VARCHAR(20) NOT NULL DEFAULT 'open',
    -- Round-specific details
    details             JSONB NOT NULL DEFAULT '{}',
    /*  details example:
    {
        "lead_investor_id": "uuid-of-investor",
        "round_date": "2024-06-01",
        "close_date": "2024-06-15",
        "board_approval_date": "2024-05-28",
        "investments": [
            {
                "stakeholder_id": "uuid-1",
                "amount": 3000000,
                "shares": 2400000,
                "pro_rata_rights": true
            },
            {
                "stakeholder_id": "uuid-2",
                "amount": 2000000,
                "shares": 1600000,
                "pro_rata_rights": true
            }
        ],
        "terms_sheet_document_id": "uuid-of-document",
        "legal_documents": ["uuid-of-spa", "uuid-of-ira", "uuid-of-charter"]
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rounds_company ON funding_rounds (company_id);
```

### Transactions (Audit Trail)

```sql
-- Chronological record of all equity events
CREATE TABLE transactions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    transaction_type    VARCHAR(50) NOT NULL,
    transaction_date    DATE NOT NULL,
    security_id         UUID REFERENCES securities(id),
    stakeholder_id      UUID REFERENCES stakeholders(id),
    -- Transaction details in JSONB (varies by type)
    details             JSONB NOT NULL DEFAULT '{}',
    /*  details example (option exercise):
    {
        "shares_exercised": 10000,
        "exercise_price": 0.50,
        "total_cost": 5000.00,
        "exercise_type": "cash",
        "resulting_holding_id": "uuid-of-new-stock-holding",
        "tax_withholding": {
            "federal": 1200.00,
            "state": 450.00,
            "method": "shares_withheld"
        },
        "form_3921_generated": true
    }
    */
    performed_by_user_id UUID,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transactions_company ON transactions (company_id, transaction_date DESC);
CREATE INDEX idx_transactions_security ON transactions (security_id);
CREATE INDEX idx_transactions_stakeholder ON transactions (stakeholder_id);
CREATE INDEX idx_transactions_type ON transactions (company_id, transaction_type);
CREATE INDEX idx_transactions_details ON transactions USING GIN (details);
```

### Documents

```sql
CREATE TABLE documents (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    document_type       VARCHAR(50) NOT NULL,
    title               TEXT NOT NULL,
    file_path           TEXT,
    mime_type           VARCHAR(100),
    -- E-signature and metadata
    details             JSONB NOT NULL DEFAULT '{}',
    /*  details example:
    {
        "esign_provider": "docusign",
        "esign_envelope_id": "abc-123-def",
        "esign_status": "signed",
        "signers": [
            {
                "stakeholder_id": "uuid-1",
                "name": "Alice Chen",
                "email": "alice@startup.com",
                "role": "grantee",
                "signed_at": "2024-03-16T14:30:00Z"
            },
            {
                "stakeholder_id": null,
                "name": "Bob Founder",
                "email": "bob@startup.com",
                "role": "company_officer",
                "signed_at": "2024-03-15T10:00:00Z"
            }
        ],
        "related_securities": ["uuid-of-grant"],
        "related_round": "uuid-of-round"
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_company ON documents (company_id);
CREATE INDEX idx_documents_type ON documents (company_id, document_type);
CREATE INDEX idx_documents_details ON documents USING GIN (details);
```

### Compliance Alerts

```sql
CREATE TABLE compliance_alerts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    alert_type          VARCHAR(50) NOT NULL,
    severity            VARCHAR(10) NOT NULL DEFAULT 'warning',
    title               TEXT NOT NULL,
    description         TEXT NOT NULL,
    -- Alert-specific details
    details             JSONB NOT NULL DEFAULT '{}',
    /*  details example (Rule 701):
    {
        "threshold": 10000000,
        "current_value": 9500000,
        "percentage_used": 0.95,
        "window_start": "2023-07-01",
        "window_end": "2024-06-30",
        "contributing_grants": ["uuid-1", "uuid-2", "uuid-3"]
    }
    */
    acknowledged_at     TIMESTAMPTZ,
    resolved_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_company ON compliance_alerts (company_id);
CREATE INDEX idx_alerts_unresolved ON compliance_alerts (company_id) WHERE resolved_at IS NULL;
```

### Users & Access

```sql
CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT NOT NULL UNIQUE,
    password_hash       TEXT,
    name                TEXT NOT NULL,
    mfa_enabled         BOOLEAN DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_company_access (
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    role                VARCHAR(30) NOT NULL,
    stakeholder_id      UUID REFERENCES stakeholders(id),
    permissions         JSONB NOT NULL DEFAULT '{}',
    /*  permissions example:
    {
        "cap_table": "read",
        "grants": "write",
        "valuations": "read",
        "documents": "write",
        "compliance": "read",
        "admin": false
    }
    */
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, company_id)
);

CREATE INDEX idx_user_access_company ON user_company_access (company_id);

CREATE TABLE api_tokens (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                TEXT NOT NULL,
    token_hash          TEXT NOT NULL,
    scopes              TEXT[] NOT NULL,
    expires_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Row-Level Security
ALTER TABLE securities ENABLE ROW LEVEL SECURITY;
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;
ALTER TABLE stakeholders ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON securities
    USING (company_id = current_setting('app.current_company_id')::UUID);
CREATE POLICY tenant_isolation ON transactions
    USING (company_id = current_setting('app.current_company_id')::UUID);
CREATE POLICY tenant_isolation ON stakeholders
    USING (company_id = current_setting('app.current_company_id')::UUID);
```

---

## Query Examples

```sql
-- All active ISO grants for a stakeholder with vesting details
SELECT
    s.id,
    s.quantity AS total_shares,
    s.terms->>'exercise_price' AS exercise_price,
    s.terms->>'grant_date' AS grant_date,
    s.terms->'vesting'->>'start_date' AS vesting_start,
    (s.terms->>'shares_vested')::BIGINT AS shares_vested,
    (s.terms->>'shares_exercised')::BIGINT AS shares_exercised,
    s.quantity - (s.terms->>'shares_exercised')::BIGINT
               - (s.terms->>'shares_cancelled')::BIGINT AS shares_outstanding
FROM securities s
WHERE s.company_id = $1
  AND s.stakeholder_id = $2
  AND s.security_type = 'stock_option'
  AND s.terms->>'grant_type' = 'iso'
  AND s.status = 'active';

-- All UK EMI grants with HMRC notification status
SELECT
    s.id,
    st.display_name,
    s.quantity,
    s.terms->>'exercise_price' AS exercise_price,
    s.terms->>'hmrc_notification_date' AS notification_date,
    s.terms->>'hmrc_notification_deadline' AS notification_deadline,
    CASE
        WHEN s.terms->>'hmrc_notification_date' IS NOT NULL THEN 'notified'
        WHEN (s.terms->>'hmrc_notification_deadline')::DATE < CURRENT_DATE THEN 'overdue'
        ELSE 'pending'
    END AS notification_status
FROM securities s
JOIN stakeholders st ON st.id = s.stakeholder_id
WHERE s.company_id = $1
  AND s.security_type = 'stock_option'
  AND s.terms->>'grant_type' = 'emi'
  AND s.status = 'active';

-- Fully diluted share count
SELECT
    SUM(CASE WHEN security_type IN ('common_stock', 'preferred_stock') AND status = 'active'
             THEN quantity ELSE 0 END) AS outstanding_shares,
    SUM(CASE WHEN security_type = 'stock_option' AND status = 'active'
             THEN quantity - COALESCE((terms->>'shares_exercised')::BIGINT, 0)
                           - COALESCE((terms->>'shares_cancelled')::BIGINT, 0)
             ELSE 0 END) AS unexercised_options,
    SUM(CASE WHEN security_type = 'rsu' AND status = 'active'
             THEN quantity - COALESCE((terms->>'units_settled')::BIGINT, 0)
                           - COALESCE((terms->>'units_cancelled')::BIGINT, 0)
             ELSE 0 END) AS unvested_rsus,
    SUM(CASE WHEN security_type = 'warrant' AND status = 'outstanding'
             THEN quantity - COALESCE((terms->>'shares_exercised')::BIGINT, 0)
             ELSE 0 END) AS outstanding_warrants
FROM securities
WHERE company_id = $1;

-- JSONB containment query: all securities with pro-rata rights
SELECT * FROM securities
WHERE company_id = $1
  AND terms @> '{"has_pro_rata_rights": true}';
```

---

## JSON Schema Validation (Application Layer)

```jsonc
// JSON Schema for stock_option terms (validated before INSERT/UPDATE)
{
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "required": ["grant_type", "exercise_price", "fmv_at_grant", "expiration_date", "vesting"],
    "properties": {
        "grant_type": {
            "type": "string",
            "enum": ["iso", "nso", "emi", "bspce", "esop"]
        },
        "exercise_price": { "type": "number", "minimum": 0 },
        "fmv_at_grant": { "type": "number", "minimum": 0 },
        "expiration_date": { "type": "string", "format": "date" },
        "vesting": {
            "type": "object",
            "required": ["start_date", "total_months"],
            "properties": {
                "start_date": { "type": "string", "format": "date" },
                "total_months": { "type": "integer", "minimum": 1 },
                "cliff_months": { "type": "integer", "minimum": 0 },
                "cliff_percentage": { "type": "number", "minimum": 0, "maximum": 1 },
                "frequency": { "type": "string", "enum": ["monthly", "quarterly", "annually"] }
            }
        },
        "shares_vested": { "type": "integer", "minimum": 0 },
        "shares_exercised": { "type": "integer", "minimum": 0 },
        "shares_cancelled": { "type": "integer", "minimum": 0 },
        // EMI-specific (optional)
        "hmrc_valuation_ref": { "type": "string" },
        "hmrc_notification_date": { "type": "string", "format": "date" },
        "emi_qualifying_conditions": { "type": "object" }
    }
}
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Company / Issuer | 1 | With `details` JSONB for jurisdiction-specific fields |
| Stakeholders | 1 | With `details` JSONB for PII, roles, employment, jurisdiction fields |
| Securities Structure | 2 | Stock classes (with `terms` JSONB), stock plans (with `terms` JSONB) |
| Securities | 1 | Unified table for all security types with `terms` JSONB |
| Valuations | 1 | With `details` JSONB for methodology and inputs |
| Fundraising | 1 | With `details` JSONB for investments and terms |
| Transactions | 1 | Audit trail with `details` JSONB per transaction type |
| Documents | 1 | With `details` JSONB for e-signature and signer data |
| Compliance | 1 | With `details` JSONB for threshold data |
| Users & Access | 3 | Users, company access (with `permissions` JSONB), API tokens |
| **Total** | **13** | Compared to ~25 in the normalized model |

---

## Key Design Decisions

1. **Unified `securities` table**: Instead of separate tables for stock holdings, option grants, RSU grants, SAFEs, convertible notes, and warrants (~6 tables), a single `securities` table uses `security_type` discrimination and type-specific `terms` JSONB. This dramatically reduces table count and simplifies queries that span security types (e.g., fully diluted calculations).

2. **JSONB `terms` columns for type-specific data**: Each entity uses a `terms` or `details` JSONB column for fields that vary by type or jurisdiction. This is validated at the application layer using versioned JSON Schemas (aligned with OCF's own JSON Schema approach), not at the database level.

3. **Relational columns for universal, indexed fields**: Fields queried in WHERE clauses or JOINs (company_id, stakeholder_id, security_type, status, issue_date) are relational columns. Fields accessed after row retrieval (vesting details, EMI notification dates, SAFE side letter terms) live in JSONB.

4. **GIN indexes on JSONB for containment queries**: PostgreSQL GIN indexes on JSONB columns support efficient `@>` containment queries (e.g., find all securities with `pro_rata_rights: true`), enabling flexible search without per-field indexes.

5. **13 tables vs 25**: The hybrid approach achieves the same functional coverage as the normalized model with roughly half the tables. This reduces migration complexity, simplifies the ORM layer, and makes the codebase more approachable for new contributors to an open-source project.

6. **Multi-jurisdiction without DDL**: Adding UK EMI support requires no schema migration — just new fields in the `terms` JSONB and a new JSON Schema validator. This is critical for an open-source project where community contributors may add jurisdiction support independently.

7. **Reporting data pre-computation**: The `reporting_data` JSONB column on securities stores pre-computed ASC 718 expense schedules, avoiding expensive recalculation on every report request. This data is refreshed when underlying parameters change.

8. **Investments embedded in round JSONB**: Rather than a separate `round_investments` table, individual investments are stored in the funding round's `details` JSONB. This trades query flexibility (you cannot JOIN directly to investments) for simplicity, which is acceptable because investment-level queries are infrequent compared to round-level queries.

9. **Permissions in JSONB**: User-company access permissions are stored in a `permissions` JSONB column rather than a separate permissions table. This supports fine-grained, per-feature permissions (cap_table: read, grants: write) without a junction table, and new permission types can be added without DDL.

10. **OCF round-trip fidelity**: Because OCF itself is JSON-based, the JSONB `terms` columns can store OCF-compatible data structures directly. Import and export require minimal transformation — OCF JSON objects map almost 1:1 to JSONB column contents.
