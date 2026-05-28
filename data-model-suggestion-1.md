# Data Model Suggestion 1: Entity-Centric Normalized Relational (OCF-Aligned)

> Project: Startup Cap Table Manager · Created: 2026-05-12

## Philosophy

This model follows a traditional normalized relational approach where every distinct concept in the equity management domain receives its own table with well-defined foreign key relationships. The schema is designed to mirror the Open Cap Format (OCF) data standard maintained by the Open Cap Table Coalition (49+ member law firms and equity platforms including Carta, Cooley, and Wilson Sonsini), ensuring that data can be imported from and exported to the OCF JSON format with minimal transformation.

The core principle is **structural fidelity to legal and financial reality**: each security class, stock plan, stakeholder, and transaction is a first-class entity with its own lifecycle and referential integrity constraints. This ensures that the database can always produce a complete, auditable, point-in-time cap table that matches the legal instruments it represents.

Normalized relational designs are the backbone of every major financial system — from bank ledgers to securities settlement platforms. Carta, Pulley, and Eqvista all use relational databases internally. The OCF standard itself defines discrete object types (Issuer, Stakeholder, StockClass, StockPlan, Valuation, VestingTerms, and Transaction) that map cleanly to relational tables.

**Best for:** Teams prioritizing data integrity, regulatory compliance, and interoperability with the OCF ecosystem from day one.

**Trade-offs:**
- Pro: Maximum referential integrity — cascade constraints prevent orphaned records and enforce business rules at the database level
- Pro: Direct OCF import/export mapping — each OCF object type maps to one table
- Pro: Complex cross-entity queries (e.g., "all ISO grants exceeding $100K FMV for stakeholder X across all stock plans") are natural JOINs
- Pro: Well-understood by any developer with SQL experience
- Con: High table count (~40–50 tables) increases migration complexity and schema evolution overhead
- Con: Multi-jurisdiction variations (EMI vs ISO vs BSPCE) require either additional columns or separate tables, leading to schema sprawl
- Con: Schema changes for new security types or jurisdiction-specific fields require DDL migrations rather than simple data insertion
- Con: Waterfall calculations require complex multi-table JOINs that can be slow without careful indexing

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Open Cap Format (OCF) | Primary schema inspiration — each OCF object type maps to a table; OCF transaction types map to the `transaction_type` enum |
| IRS Section 409A | `valuations` table stores FMV determinations with methodology, linked to grants via `valuation_id` |
| IRC §422 (ISO) | `stock_option_grants` table tracks ISO vs NSO classification, $100K annual limit tracking via computed rolling sums |
| SEC Rule 701 | `rule_701_tracking` view computes rolling 12-month issuance totals from `transactions` table |
| FASB ASC 718 | `asc_718_expense_periods` table pre-computes compensation expense by grant and period for financial reporting |
| FASB ASC 820 | `valuations` table includes `fair_value_level` (1/2/3) per ASC 820 hierarchy |
| ISO 3166-1 | `jurisdictions` reference table for multi-jurisdiction stakeholder and company data |
| GDPR / CCPA | PII columns marked; `stakeholder_consents` table tracks data processing consent and deletion requests |
| OAuth 2.0 / OIDC | `api_tokens` and `oauth_clients` tables support partner API access patterns matching Carta's API model |
| OpenAPI 3.1 | Schema designed to be directly expressible as OpenAPI resource definitions |

---

## Core Entity Tables

### Company / Issuer Management

```sql
-- The issuing company (tenant). Multi-tenant via company_id on all tables.
CREATE TABLE companies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    legal_name      TEXT NOT NULL,
    dba_name        TEXT,
    jurisdiction     VARCHAR(10) NOT NULL,  -- ISO 3166-1 alpha-2 (e.g., 'US-DE' for Delaware)
    entity_type     VARCHAR(50) NOT NULL,   -- 'c_corp', 'llc', 's_corp', etc.
    ein             VARCHAR(20),            -- US Employer Identification Number
    incorporation_date DATE,
    address_line_1  TEXT,
    address_line_2  TEXT,
    city            TEXT,
    state_province  VARCHAR(10),
    postal_code     VARCHAR(20),
    country         VARCHAR(2) NOT NULL DEFAULT 'US',  -- ISO 3166-1 alpha-2
    fiscal_year_end VARCHAR(5),             -- 'MM-DD' format, e.g., '12-31'
    status          VARCHAR(20) NOT NULL DEFAULT 'active',  -- 'active', 'dissolved', 'merged'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_companies_jurisdiction ON companies (jurisdiction);
CREATE INDEX idx_companies_status ON companies (status);
```

### Stakeholder Management

```sql
-- Any person or entity with an interest in the company's equity
CREATE TABLE stakeholders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id      UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_type VARCHAR(20) NOT NULL,  -- 'individual', 'entity'
    -- Individual fields
    first_name      TEXT,
    last_name       TEXT,
    email           TEXT,
    -- Entity fields
    entity_name     TEXT,
    -- Shared fields
    tax_id          TEXT,                    -- SSN or EIN (encrypted at rest)
    tax_id_type     VARCHAR(20),            -- 'ssn', 'ein', 'tin', 'national_id'
    country         VARCHAR(2) DEFAULT 'US', -- ISO 3166-1 alpha-2
    accredited_investor BOOLEAN DEFAULT FALSE,
    relationship    VARCHAR(30) NOT NULL,   -- 'founder', 'employee', 'investor', 'advisor', 'board_member'
    employment_status VARCHAR(20),          -- 'active', 'terminated', 'resigned', 'deceased'
    employment_start_date DATE,
    employment_end_date DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_stakeholder_name CHECK (
        (stakeholder_type = 'individual' AND first_name IS NOT NULL AND last_name IS NOT NULL)
        OR (stakeholder_type = 'entity' AND entity_name IS NOT NULL)
    )
);

CREATE INDEX idx_stakeholders_company ON stakeholders (company_id);
CREATE INDEX idx_stakeholders_email ON stakeholders (email);
CREATE INDEX idx_stakeholders_relationship ON stakeholders (company_id, relationship);

-- Stakeholder roles (a stakeholder can have multiple roles)
CREATE TABLE stakeholder_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stakeholder_id  UUID NOT NULL REFERENCES stakeholders(id) ON DELETE CASCADE,
    role            VARCHAR(30) NOT NULL,  -- 'shareholder', 'option_holder', 'board_member', 'officer', 'advisor'
    title           TEXT,                  -- e.g., 'CEO', 'CTO', 'Board Director'
    effective_date  DATE NOT NULL,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stakeholder_roles_stakeholder ON stakeholder_roles (stakeholder_id);

-- GDPR/CCPA consent tracking
CREATE TABLE stakeholder_consents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stakeholder_id  UUID NOT NULL REFERENCES stakeholders(id) ON DELETE CASCADE,
    consent_type    VARCHAR(30) NOT NULL,  -- 'data_processing', 'marketing', 'portal_access'
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    revoked_at      TIMESTAMPTZ,
    legal_basis     VARCHAR(30),           -- 'consent', 'legitimate_interest', 'contract_performance'
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Securities Structure

```sql
-- Stock classes defined in the company's charter/articles
CREATE TABLE stock_classes (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                    TEXT NOT NULL,           -- 'Common', 'Series A Preferred', etc.
    class_type              VARCHAR(20) NOT NULL,    -- 'common', 'preferred'
    authorized_shares       BIGINT NOT NULL,
    par_value               NUMERIC(10,6) DEFAULT 0.0001,
    price_per_share         NUMERIC(20,6),           -- current/last-round price
    seniority               INTEGER NOT NULL DEFAULT 1,  -- liquidation preference order
    votes_per_share         NUMERIC(10,4) DEFAULT 1.0,
    -- Preferred stock terms
    liquidation_preference_multiple NUMERIC(5,2),    -- e.g., 1.0 for 1x
    participation_cap_multiple      NUMERIC(5,2),    -- NULL = full participation
    is_participating        BOOLEAN DEFAULT FALSE,
    conversion_ratio        NUMERIC(10,6) DEFAULT 1.0,
    anti_dilution_type      VARCHAR(30),             -- 'broad_weighted_average', 'narrow_weighted_average', 'full_ratchet'
    cumulative_dividends    BOOLEAN DEFAULT FALSE,
    dividend_rate           NUMERIC(5,4),            -- annual rate if cumulative
    board_seats             INTEGER DEFAULT 0,
    -- Conversion triggers
    auto_convert_on_ipo     BOOLEAN DEFAULT TRUE,
    auto_convert_threshold  NUMERIC(20,2),           -- minimum IPO valuation for auto-conversion
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stock_classes_company ON stock_classes (company_id);
CREATE INDEX idx_stock_classes_seniority ON stock_classes (company_id, seniority);

-- Stock plans (option pools)
CREATE TABLE stock_plans (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stock_class_id          UUID NOT NULL REFERENCES stock_classes(id),
    plan_name               TEXT NOT NULL,            -- '2024 Equity Incentive Plan'
    plan_type               VARCHAR(30) NOT NULL,     -- 'iso', 'nso', 'rsu', 'mixed'
    board_approval_date     DATE NOT NULL,
    shareholder_approval_date DATE,
    total_shares_reserved   BIGINT NOT NULL,
    shares_issued           BIGINT NOT NULL DEFAULT 0,
    shares_available        BIGINT GENERATED ALWAYS AS (total_shares_reserved - shares_issued) STORED,
    expiration_date         DATE,
    status                  VARCHAR(20) NOT NULL DEFAULT 'active',  -- 'active', 'frozen', 'terminated'
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stock_plans_company ON stock_plans (company_id);
```

### Vesting Schedules

```sql
-- Reusable vesting schedule templates
CREATE TABLE vesting_schedules (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                    TEXT NOT NULL,            -- '4-year with 1-year cliff'
    total_vesting_months    INTEGER NOT NULL,         -- 48
    cliff_months            INTEGER DEFAULT 0,       -- 12
    vesting_frequency       VARCHAR(20) NOT NULL DEFAULT 'monthly',  -- 'monthly', 'quarterly', 'annually'
    cliff_percentage        NUMERIC(5,4),            -- percentage vesting at cliff (e.g., 0.25 for 25%)
    acceleration_on_single_trigger BOOLEAN DEFAULT FALSE,
    acceleration_on_double_trigger BOOLEAN DEFAULT FALSE,
    acceleration_percentage NUMERIC(5,4),            -- fraction accelerated (1.0 = full)
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Individual vesting milestones (for custom/performance-based vesting)
CREATE TABLE vesting_milestones (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vesting_schedule_id     UUID NOT NULL REFERENCES vesting_schedules(id) ON DELETE CASCADE,
    milestone_name          TEXT,
    vesting_date            DATE,                    -- NULL for performance milestones
    percentage              NUMERIC(5,4) NOT NULL,   -- fraction of total that vests
    is_performance_based    BOOLEAN DEFAULT FALSE,
    performance_condition   TEXT,
    sort_order              INTEGER NOT NULL,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vesting_milestones_schedule ON vesting_milestones (vesting_schedule_id, sort_order);
```

### Securities & Grants

```sql
-- Active stock holdings (issued shares on the cap table)
CREATE TABLE stock_holdings (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id          UUID NOT NULL REFERENCES stakeholders(id),
    stock_class_id          UUID NOT NULL REFERENCES stock_classes(id),
    certificate_number      TEXT,
    shares                  BIGINT NOT NULL,
    cost_basis_per_share    NUMERIC(20,6),
    acquisition_date        DATE NOT NULL,
    acquisition_type        VARCHAR(30) NOT NULL,    -- 'founding', 'purchase', 'exercise', 'conversion', 'transfer', 'grant'
    is_restricted           BOOLEAN DEFAULT FALSE,
    restriction_end_date    DATE,
    section_83b_filed       BOOLEAN DEFAULT FALSE,
    section_83b_filing_date DATE,
    status                  VARCHAR(20) NOT NULL DEFAULT 'active',  -- 'active', 'cancelled', 'transferred', 'repurchased'
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stock_holdings_company ON stock_holdings (company_id);
CREATE INDEX idx_stock_holdings_stakeholder ON stock_holdings (stakeholder_id);
CREATE INDEX idx_stock_holdings_class ON stock_holdings (stock_class_id);

-- Stock option grants
CREATE TABLE stock_option_grants (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id          UUID NOT NULL REFERENCES stakeholders(id),
    stock_plan_id           UUID NOT NULL REFERENCES stock_plans(id),
    stock_class_id          UUID NOT NULL REFERENCES stock_classes(id),
    vesting_schedule_id     UUID REFERENCES vesting_schedules(id),
    valuation_id            UUID REFERENCES valuations(id),       -- 409A FMV at grant
    grant_type              VARCHAR(10) NOT NULL,    -- 'iso', 'nso'
    grant_number            TEXT,
    grant_date              DATE NOT NULL,
    total_shares            BIGINT NOT NULL,
    exercise_price          NUMERIC(20,6) NOT NULL,  -- must be >= 409A FMV
    fmv_at_grant            NUMERIC(20,6) NOT NULL,  -- 409A fair market value
    vesting_start_date      DATE NOT NULL,
    expiration_date         DATE NOT NULL,            -- typically grant_date + 10 years
    shares_vested           BIGINT NOT NULL DEFAULT 0,
    shares_exercised        BIGINT NOT NULL DEFAULT 0,
    shares_cancelled        BIGINT NOT NULL DEFAULT 0,
    shares_outstanding      BIGINT GENERATED ALWAYS AS (total_shares - shares_exercised - shares_cancelled) STORED,
    early_exercise_allowed  BOOLEAN DEFAULT FALSE,
    status                  VARCHAR(20) NOT NULL DEFAULT 'active',
    -- Board approval
    board_approval_date     DATE,
    board_approval_document_id UUID,
    -- Cancellation / termination
    cancellation_date       DATE,
    post_termination_exercise_months INTEGER DEFAULT 3,  -- typically 90 days
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_grants_company ON stock_option_grants (company_id);
CREATE INDEX idx_grants_stakeholder ON stock_option_grants (stakeholder_id);
CREATE INDEX idx_grants_plan ON stock_option_grants (stock_plan_id);
CREATE INDEX idx_grants_status ON stock_option_grants (company_id, status);
CREATE INDEX idx_grants_expiration ON stock_option_grants (expiration_date) WHERE status = 'active';

-- RSU grants
CREATE TABLE rsu_grants (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id          UUID NOT NULL REFERENCES stakeholders(id),
    stock_plan_id           UUID NOT NULL REFERENCES stock_plans(id),
    stock_class_id          UUID NOT NULL REFERENCES stock_classes(id),
    vesting_schedule_id     UUID REFERENCES vesting_schedules(id),
    grant_date              DATE NOT NULL,
    total_units             BIGINT NOT NULL,
    fmv_at_grant            NUMERIC(20,6) NOT NULL,
    units_vested            BIGINT NOT NULL DEFAULT 0,
    units_settled           BIGINT NOT NULL DEFAULT 0,
    units_cancelled         BIGINT NOT NULL DEFAULT 0,
    settlement_type         VARCHAR(20) DEFAULT 'shares',  -- 'shares', 'cash', 'net_settlement'
    status                  VARCHAR(20) NOT NULL DEFAULT 'active',
    board_approval_date     DATE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rsu_grants_company ON rsu_grants (company_id);
CREATE INDEX idx_rsu_grants_stakeholder ON rsu_grants (stakeholder_id);
```

### Convertible Instruments

```sql
-- SAFEs (Simple Agreements for Future Equity)
CREATE TABLE safes (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id          UUID NOT NULL REFERENCES stakeholders(id),
    investment_amount       NUMERIC(20,2) NOT NULL,
    safe_type               VARCHAR(30) NOT NULL,    -- 'pre_money', 'post_money', 'mfn', 'uncapped'
    valuation_cap           NUMERIC(20,2),
    discount_rate           NUMERIC(5,4),            -- e.g., 0.20 for 20% discount
    has_pro_rata_rights     BOOLEAN DEFAULT FALSE,
    has_mfn_provision       BOOLEAN DEFAULT FALSE,
    issue_date              DATE NOT NULL,
    conversion_date         DATE,
    converted_to_stock_class_id UUID REFERENCES stock_classes(id),
    converted_shares        BIGINT,
    status                  VARCHAR(20) NOT NULL DEFAULT 'outstanding',  -- 'outstanding', 'converted', 'cancelled'
    document_id             UUID,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_safes_company ON safes (company_id);
CREATE INDEX idx_safes_stakeholder ON safes (stakeholder_id);
CREATE INDEX idx_safes_status ON safes (company_id, status);

-- Convertible notes
CREATE TABLE convertible_notes (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id          UUID NOT NULL REFERENCES stakeholders(id),
    principal_amount        NUMERIC(20,2) NOT NULL,
    interest_rate           NUMERIC(5,4) NOT NULL,   -- annual rate (e.g., 0.05 for 5%)
    interest_accrual_method VARCHAR(20) DEFAULT 'simple',  -- 'simple', 'compound'
    valuation_cap           NUMERIC(20,2),
    discount_rate           NUMERIC(5,4),
    maturity_date           DATE NOT NULL,
    issue_date              DATE NOT NULL,
    conversion_trigger      VARCHAR(30) DEFAULT 'qualified_financing',
    qualified_financing_threshold NUMERIC(20,2),     -- minimum raise to trigger conversion
    conversion_date         DATE,
    converted_to_stock_class_id UUID REFERENCES stock_classes(id),
    converted_shares        BIGINT,
    accrued_interest_at_conversion NUMERIC(20,2),
    status                  VARCHAR(20) NOT NULL DEFAULT 'outstanding',
    document_id             UUID,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notes_company ON convertible_notes (company_id);
CREATE INDEX idx_notes_status ON convertible_notes (company_id, status);
CREATE INDEX idx_notes_maturity ON convertible_notes (maturity_date) WHERE status = 'outstanding';

-- Warrants
CREATE TABLE warrants (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_id          UUID NOT NULL REFERENCES stakeholders(id),
    stock_class_id          UUID NOT NULL REFERENCES stock_classes(id),
    shares                  BIGINT NOT NULL,
    exercise_price          NUMERIC(20,6) NOT NULL,
    issue_date              DATE NOT NULL,
    expiration_date         DATE NOT NULL,
    shares_exercised        BIGINT NOT NULL DEFAULT 0,
    status                  VARCHAR(20) NOT NULL DEFAULT 'outstanding',
    document_id             UUID,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_warrants_company ON warrants (company_id);
```

### Valuations

```sql
-- 409A and other valuations
CREATE TABLE valuations (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    valuation_type          VARCHAR(30) NOT NULL,     -- '409a', 'hmrc_emi', 'fair_value', 'board_determined'
    valuation_date          DATE NOT NULL,            -- "as of" date
    price_per_share         NUMERIC(20,6) NOT NULL,
    enterprise_value        NUMERIC(20,2),
    methodology             VARCHAR(30),              -- 'dcf', 'market_comparable', 'asset_based', 'backsolve', 'hybrid'
    fair_value_level        INTEGER CHECK (fair_value_level IN (1, 2, 3)),  -- ASC 820 hierarchy
    provider_name           TEXT,                     -- '409A Valuation Corp', 'AI Engine', etc.
    provider_type           VARCHAR(20),              -- 'independent', 'ai_assisted', 'board'
    report_date             DATE,                     -- date report was delivered
    effective_start_date    DATE NOT NULL,            -- first date grants can use this FMV
    effective_end_date      DATE,                     -- superseded date
    report_document_id      UUID,
    status                  VARCHAR(20) NOT NULL DEFAULT 'active',  -- 'draft', 'active', 'superseded'
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_valuations_company ON valuations (company_id);
CREATE INDEX idx_valuations_effective ON valuations (company_id, effective_start_date DESC);
CREATE UNIQUE INDEX idx_valuations_active ON valuations (company_id) WHERE status = 'active';
```

### Fundraising Rounds

```sql
-- Funding rounds
CREATE TABLE funding_rounds (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    round_name              TEXT NOT NULL,            -- 'Seed', 'Series A', 'Series B'
    round_type              VARCHAR(30) NOT NULL,     -- 'priced', 'safe', 'convertible_note', 'bridge'
    stock_class_id          UUID REFERENCES stock_classes(id),  -- for priced rounds
    pre_money_valuation     NUMERIC(20,2),
    post_money_valuation    NUMERIC(20,2),
    total_raised            NUMERIC(20,2),
    price_per_share         NUMERIC(20,6),
    shares_issued           BIGINT,
    lead_investor_id        UUID REFERENCES stakeholders(id),
    round_date              DATE,
    close_date              DATE,
    status                  VARCHAR(20) NOT NULL DEFAULT 'open',  -- 'modelling', 'open', 'closed', 'cancelled'
    board_approval_date     DATE,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rounds_company ON funding_rounds (company_id);

-- Individual investments in a round
CREATE TABLE round_investments (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    funding_round_id        UUID NOT NULL REFERENCES funding_rounds(id) ON DELETE CASCADE,
    stakeholder_id          UUID NOT NULL REFERENCES stakeholders(id),
    investment_amount       NUMERIC(20,2) NOT NULL,
    shares_purchased        BIGINT,
    pro_rata_rights         BOOLEAN DEFAULT FALSE,
    side_letter             BOOLEAN DEFAULT FALSE,
    document_id             UUID,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_investments_round ON round_investments (funding_round_id);
CREATE INDEX idx_investments_stakeholder ON round_investments (stakeholder_id);
```

### Transactions (Audit Log)

```sql
-- All equity transactions in chronological order (OCF-aligned)
CREATE TABLE transactions (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    transaction_type        VARCHAR(50) NOT NULL,
    -- Types: 'stock_issuance', 'stock_transfer', 'stock_cancellation', 'stock_repurchase',
    --        'option_grant', 'option_exercise', 'option_cancellation',
    --        'rsu_grant', 'rsu_vest', 'rsu_settlement',
    --        'safe_issuance', 'safe_conversion',
    --        'note_issuance', 'note_conversion',
    --        'warrant_issuance', 'warrant_exercise',
    --        'stock_class_authorization', 'stock_split', 'stock_plan_adoption'
    transaction_date        DATE NOT NULL,
    effective_date          DATE NOT NULL,
    -- Polymorphic reference to the affected security
    security_type           VARCHAR(30),  -- 'stock_holding', 'option_grant', 'rsu_grant', 'safe', 'convertible_note', 'warrant'
    security_id             UUID,
    stakeholder_id          UUID REFERENCES stakeholders(id),
    -- Quantities
    shares                  BIGINT,
    price_per_share         NUMERIC(20,6),
    total_amount            NUMERIC(20,2),
    -- References
    funding_round_id        UUID REFERENCES funding_rounds(id),
    valuation_id            UUID REFERENCES valuations(id),
    board_approval_id       UUID,
    document_id             UUID,
    -- Metadata
    description             TEXT,
    performed_by_user_id    UUID,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transactions_company ON transactions (company_id, transaction_date DESC);
CREATE INDEX idx_transactions_stakeholder ON transactions (stakeholder_id, transaction_date DESC);
CREATE INDEX idx_transactions_security ON transactions (security_type, security_id);
CREATE INDEX idx_transactions_type ON transactions (company_id, transaction_type);
```

### Documents & E-Signatures

```sql
-- Document management for equity-related legal documents
CREATE TABLE documents (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    document_type           VARCHAR(50) NOT NULL,
    -- Types: 'grant_agreement', 'exercise_notice', 'board_consent', 'safe_agreement',
    --        'subscription_agreement', 'stock_purchase_agreement', '409a_report',
    --        'charter_amendment', 'investor_rights_agreement', '83b_election'
    title                   TEXT NOT NULL,
    file_path               TEXT,                    -- S3/GCS path
    mime_type               VARCHAR(100),
    file_size_bytes         BIGINT,
    -- E-signature status
    esign_provider          VARCHAR(30),             -- 'docusign', 'dropbox_sign', 'internal'
    esign_envelope_id       TEXT,                    -- provider's envelope/document ID
    esign_status            VARCHAR(20) DEFAULT 'draft',  -- 'draft', 'sent', 'signed', 'declined', 'voided'
    -- References
    stakeholder_id          UUID REFERENCES stakeholders(id),
    funding_round_id        UUID REFERENCES funding_rounds(id),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_company ON documents (company_id);
CREATE INDEX idx_documents_type ON documents (company_id, document_type);

-- Document signatures (multiple signers per document)
CREATE TABLE document_signatures (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id             UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    stakeholder_id          UUID REFERENCES stakeholders(id),
    signer_name             TEXT NOT NULL,
    signer_email            TEXT NOT NULL,
    role                    VARCHAR(30) NOT NULL,    -- 'grantee', 'company_officer', 'board_member', 'investor'
    status                  VARCHAR(20) NOT NULL DEFAULT 'pending',  -- 'pending', 'signed', 'declined'
    signed_at               TIMESTAMPTZ,
    ip_address              INET,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_signatures_document ON document_signatures (document_id);
```

### ASC 718 Reporting

```sql
-- Pre-computed stock compensation expense by grant and period
CREATE TABLE asc_718_expense_periods (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    grant_type              VARCHAR(20) NOT NULL,    -- 'stock_option', 'rsu', 'restricted_stock'
    grant_id                UUID NOT NULL,           -- references stock_option_grants or rsu_grants
    period_start            DATE NOT NULL,
    period_end              DATE NOT NULL,
    expense_amount          NUMERIC(20,2) NOT NULL,
    cumulative_expense      NUMERIC(20,2) NOT NULL,
    -- Option pricing model inputs (for stock options)
    pricing_model           VARCHAR(30),             -- 'black_scholes', 'binomial', 'monte_carlo'
    expected_volatility     NUMERIC(5,4),
    risk_free_rate          NUMERIC(5,4),
    expected_term_years     NUMERIC(5,2),
    expected_dividend_yield NUMERIC(5,4),
    fair_value_per_unit     NUMERIC(20,6),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_asc718_company ON asc_718_expense_periods (company_id, period_start);
CREATE INDEX idx_asc718_grant ON asc_718_expense_periods (grant_id);
```

### Compliance Monitoring

```sql
-- Compliance threshold tracking
CREATE TABLE compliance_alerts (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    alert_type              VARCHAR(50) NOT NULL,
    -- Types: 'rule_701_approaching', 'rule_701_exceeded', 'rule_12g_approaching',
    --        'option_expiring', '83b_window_closing', 'iso_100k_limit',
    --        '409a_expiring', 'safe_mfn_triggered'
    severity                VARCHAR(10) NOT NULL DEFAULT 'warning',  -- 'info', 'warning', 'critical'
    title                   TEXT NOT NULL,
    description             TEXT NOT NULL,
    threshold_value         NUMERIC(20,2),
    current_value           NUMERIC(20,2),
    related_entity_type     VARCHAR(30),
    related_entity_id       UUID,
    acknowledged_at         TIMESTAMPTZ,
    acknowledged_by         UUID,
    resolved_at             TIMESTAMPTZ,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alerts_company ON compliance_alerts (company_id);
CREATE INDEX idx_alerts_unresolved ON compliance_alerts (company_id) WHERE resolved_at IS NULL;
```

### User Access & Multi-Tenancy

```sql
-- Application users (separate from stakeholders — a user may be linked to a stakeholder)
CREATE TABLE users (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email                   TEXT NOT NULL UNIQUE,
    password_hash           TEXT,
    name                    TEXT NOT NULL,
    mfa_enabled             BOOLEAN DEFAULT FALSE,
    last_login_at           TIMESTAMPTZ,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- User access to companies with role-based permissions
CREATE TABLE user_company_access (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id                 UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    role                    VARCHAR(30) NOT NULL,    -- 'admin', 'editor', 'viewer', 'investor', 'employee'
    stakeholder_id          UUID REFERENCES stakeholders(id),  -- link user to their stakeholder record
    invited_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    accepted_at             TIMESTAMPTZ,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, company_id)
);

CREATE INDEX idx_user_access_company ON user_company_access (company_id);

-- API tokens for partner integrations
CREATE TABLE api_tokens (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id              UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                    TEXT NOT NULL,
    token_hash              TEXT NOT NULL,
    scopes                  TEXT[] NOT NULL,          -- e.g., '{cap_table:read, grants:write}'
    last_used_at            TIMESTAMPTZ,
    expires_at              TIMESTAMPTZ,
    created_by              UUID REFERENCES users(id),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Row-Level Security policy for multi-tenancy
ALTER TABLE stock_holdings ENABLE ROW LEVEL SECURITY;
ALTER TABLE stock_option_grants ENABLE ROW LEVEL SECURITY;
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;
-- (Apply to all tenant-scoped tables)

CREATE POLICY tenant_isolation ON stock_holdings
    USING (company_id = current_setting('app.current_company_id')::UUID);
CREATE POLICY tenant_isolation ON stock_option_grants
    USING (company_id = current_setting('app.current_company_id')::UUID);
CREATE POLICY tenant_isolation ON transactions
    USING (company_id = current_setting('app.current_company_id')::UUID);
```

---

## Useful Views

```sql
-- Current cap table summary by stakeholder and stock class
CREATE VIEW cap_table_summary AS
SELECT
    c.id AS company_id,
    c.legal_name AS company_name,
    s.id AS stakeholder_id,
    COALESCE(s.first_name || ' ' || s.last_name, s.entity_name) AS stakeholder_name,
    sc.name AS stock_class,
    sc.class_type,
    SUM(sh.shares) AS shares_held,
    SUM(sh.shares) * 100.0 / NULLIF(
        SUM(SUM(sh.shares)) OVER (PARTITION BY c.id), 0
    ) AS ownership_percentage
FROM companies c
JOIN stock_holdings sh ON sh.company_id = c.id AND sh.status = 'active'
JOIN stakeholders s ON s.id = sh.stakeholder_id
JOIN stock_classes sc ON sc.id = sh.stock_class_id
GROUP BY c.id, c.legal_name, s.id, s.first_name, s.last_name, s.entity_name, sc.name, sc.class_type;

-- Fully diluted share count
CREATE VIEW fully_diluted_shares AS
SELECT
    c.id AS company_id,
    SUM(sh.shares) AS outstanding_shares,
    COALESCE(SUM(og.shares_outstanding), 0) AS unexercised_options,
    COALESCE(SUM(rg.total_units - rg.units_settled - rg.units_cancelled), 0) AS unvested_rsus,
    COALESCE(SUM(w.shares - w.shares_exercised), 0) AS unexercised_warrants,
    SUM(sh.shares)
        + COALESCE(SUM(og.shares_outstanding), 0)
        + COALESCE(SUM(rg.total_units - rg.units_settled - rg.units_cancelled), 0)
        + COALESCE(SUM(w.shares - w.shares_exercised), 0) AS fully_diluted_total
FROM companies c
LEFT JOIN stock_holdings sh ON sh.company_id = c.id AND sh.status = 'active'
LEFT JOIN stock_option_grants og ON og.company_id = c.id AND og.status = 'active'
LEFT JOIN rsu_grants rg ON rg.company_id = c.id AND rg.status = 'active'
LEFT JOIN warrants w ON w.company_id = c.id AND w.status = 'outstanding'
GROUP BY c.id;

-- Rule 701 rolling 12-month tracking
CREATE VIEW rule_701_tracking AS
SELECT
    company_id,
    transaction_date,
    SUM(total_amount) OVER (
        PARTITION BY company_id
        ORDER BY transaction_date
        RANGE BETWEEN INTERVAL '12 months' PRECEDING AND CURRENT ROW
    ) AS rolling_12_month_issuance
FROM transactions
WHERE transaction_type IN ('option_grant', 'rsu_grant', 'stock_issuance')
  AND security_type IN ('option_grant', 'rsu_grant')
ORDER BY company_id, transaction_date;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Company / Issuer | 1 | Core tenant table |
| Stakeholders | 3 | Stakeholders, roles, consents |
| Securities Structure | 2 | Stock classes, stock plans |
| Vesting | 2 | Schedule templates, milestones |
| Equity Holdings | 4 | Stock holdings, option grants, RSU grants, warrants |
| Convertible Instruments | 2 | SAFEs, convertible notes |
| Valuations | 1 | 409A and other FMV determinations |
| Fundraising | 2 | Rounds, individual investments |
| Transactions | 1 | Chronological audit log |
| Documents | 2 | Documents, signatures |
| Compliance | 1 | Alerts and threshold tracking |
| Reporting | 1 | ASC 718 expense periods |
| Users & Access | 3 | Users, company access, API tokens |
| **Total** | **25** | Plus 3 views |

---

## Key Design Decisions

1. **OCF object alignment**: Each OCF object type (Issuer, Stakeholder, StockClass, StockPlan, VestingTerms, Valuation, Transaction) maps directly to a table, enabling round-trip OCF import/export with minimal transformation logic.

2. **Separate tables per security type**: Stock holdings, option grants, RSU grants, SAFEs, convertible notes, and warrants each get their own table rather than a single polymorphic `securities` table. This preserves type-specific constraints (e.g., options have exercise prices, SAFEs have valuation caps) and avoids NULL-heavy rows.

3. **Transactions table as chronological log**: While the individual security tables hold current state, the `transactions` table provides a chronological record of every equity event. This is not a full event-sourced design (the security tables are the source of truth), but it provides the audit trail required for 409A compliance and SEC examination readiness.

4. **Stakeholders vs Users separation**: Stakeholders represent legal persons with equity interests (may not have platform accounts). Users represent application login accounts. A user may be linked to a stakeholder, but many stakeholders (especially early investors) will never log in.

5. **Multi-tenancy via `company_id` + RLS**: Every tenant-scoped table includes a `company_id` foreign key, and PostgreSQL Row-Level Security policies enforce tenant isolation at the database level. This is the most cost-effective multi-tenant approach and is well-supported by frameworks like Supabase.

6. **Computed columns for derived state**: `shares_available` on stock plans and `shares_outstanding` on option grants use `GENERATED ALWAYS AS ... STORED` to keep derived values consistent without application-level calculation.

7. **409A valuation lifecycle**: The `valuations` table supports the full lifecycle (draft -> active -> superseded) with a unique partial index ensuring only one active valuation per company. Grants link to the valuation in effect at grant date via `valuation_id`.

8. **ISO $100K annual limit tracking**: The combination of `grant_type = 'iso'`, `fmv_at_grant`, `total_shares`, and `vesting_start_date` enables the application to compute rolling ISO FMV limits per stakeholder per calendar year, as required by IRC §422.

9. **Document-signature two-table pattern**: Separating `documents` from `document_signatures` supports multi-party signing workflows (e.g., a stock option grant agreement signed by both the company officer and the grantee) and maps cleanly to DocuSign's envelope/recipient model.

10. **Compliance alerts as first-class entities**: Rather than computing compliance thresholds only on demand, the `compliance_alerts` table stores alerts as persistent records with acknowledgment and resolution tracking, enabling dashboard views and notification workflows.
