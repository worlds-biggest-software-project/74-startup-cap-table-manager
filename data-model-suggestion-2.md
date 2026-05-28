# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Startup Cap Table Manager · Created: 2026-05-12

## Philosophy

This model treats the cap table as a financial ledger: every equity action is an immutable event appended to an event store, and the current state of the cap table is a projection derived by replaying those events. This is the Command Query Responsibility Segregation (CQRS) + Event Sourcing pattern, where writes go to an append-only event log and reads come from materialised views that are rebuilt from events.

The core principle is **the event log is the single source of truth**. The current cap table is a derived view — a projection — that can be reconstructed at any point in time by replaying events up to that date. This makes the system inherently auditable: there is no way to silently alter historical data without it being visible in the event stream. For a domain like equity management — where IRS Section 409A demands defensible audit trails, SEC Rule 701 requires rolling 12-month issuance tracking, and ASC 718 requires grant-date fair value calculations over multi-year vesting periods — event sourcing provides compliance guarantees that are difficult to achieve with mutable relational tables.

Double-entry accounting ledgers, bank core systems, and securities settlement platforms have used event-sourced (or ledger-first) designs for decades. Modern implementations (EventStoreDB, Axon Framework, Marten) bring this pattern to application development. Cap table management is a natural fit: every share issuance, option grant, exercise, transfer, and cancellation is a discrete, timestamped event with defined before/after states.

**Best for:** Teams prioritizing regulatory compliance, complete audit trails, temporal queries ("what was the cap table on March 15, 2024?"), and AI-powered analytics on equity change patterns.

**Trade-offs:**
- Pro: Complete, immutable audit trail — every change is preserved and can never be silently modified
- Pro: Point-in-time reconstruction — replay events to any date for 409A, ASC 718, or investor reporting
- Pro: Natural fit for compliance monitoring — Rule 701 rolling windows are just event stream aggregations
- Pro: AI analytics on event patterns — option exercise behaviour, fundraising velocity, dilution trajectories
- Pro: No data loss on schema evolution — old events remain valid; new event types are simply added
- Con: Higher implementation complexity — requires event store, projection engine, and read model synchronisation
- Con: Eventual consistency between writes and reads — cap table view may lag behind latest events by milliseconds to seconds
- Con: Event schema evolution requires careful versioning — changing event payload structure affects replay
- Con: Simple queries (e.g., "how many shares does Alice own?") require reading from a materialised view rather than a direct SELECT
- Con: Storage grows monotonically — every event is retained forever; requires snapshotting for performance

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Open Cap Format (OCF) | OCF transaction types map directly to event types; OCF export is a projection of the event stream |
| IRS Section 409A | Valuation events are immutable; grant events reference the active valuation — audit trail is inherent |
| IRC §422 (ISO) | ISO grant events carry exercise price and FMV; $100K annual limit is a stream aggregation query |
| SEC Rule 701 | Rolling 12-month issuance is a windowed aggregation over the event stream — no derived table needed |
| SEC Rule 12g | Shareholder count is a projection of issuance/transfer events; threshold alerts are projection-triggered |
| FASB ASC 718 | Compensation expense is a time-windowed projection over grant, vest, and forfeiture events |
| FASB ASC 820 | Valuation methodology is captured in valuation events with immutable fair_value_level |
| GDPR / CCPA | Event store supports "right to be informed" (full history); erasure requires crypto-shredding pattern |
| ISO 3166-1 | Jurisdiction codes in company and stakeholder events |

---

## Event Store

```sql
-- The single source of truth: an append-only event log
CREATE TABLE equity_events (
    event_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id           UUID NOT NULL,          -- aggregate root ID (company_id for most events)
    stream_type         VARCHAR(30) NOT NULL,    -- 'company', 'stakeholder', 'grant', 'safe', etc.
    event_type          VARCHAR(80) NOT NULL,     -- see Event Type Catalogue below
    event_version       INTEGER NOT NULL,         -- monotonically increasing per stream
    occurred_at         TIMESTAMPTZ NOT NULL,     -- when the event happened in the real world
    recorded_at         TIMESTAMPTZ NOT NULL DEFAULT now(),  -- when we recorded it
    -- Event payload (the actual data)
    payload             JSONB NOT NULL,
    -- Metadata
    company_id          UUID NOT NULL,            -- denormalized for partitioning and RLS
    caused_by_event_id  UUID,                     -- causal chain (e.g., exercise event caused by grant event)
    correlation_id      UUID,                     -- groups related events (e.g., all events in a funding round)
    actor_user_id       UUID,                     -- who performed the action
    actor_ip            INET,
    schema_version      INTEGER NOT NULL DEFAULT 1,  -- payload schema version for evolution
    -- Immutability enforcement
    CONSTRAINT no_update CHECK (TRUE)             -- enforced by triggers + REVOKE UPDATE
) PARTITION BY RANGE (recorded_at);

-- Partition by year for performance
CREATE TABLE equity_events_2024 PARTITION OF equity_events
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
CREATE TABLE equity_events_2025 PARTITION OF equity_events
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
CREATE TABLE equity_events_2026 PARTITION OF equity_events
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

-- Critical indexes for event replay and querying
CREATE INDEX idx_events_stream ON equity_events (stream_id, event_version);
CREATE INDEX idx_events_company ON equity_events (company_id, occurred_at);
CREATE INDEX idx_events_type ON equity_events (company_id, event_type, occurred_at);
CREATE INDEX idx_events_correlation ON equity_events (correlation_id);
CREATE INDEX idx_events_payload ON equity_events USING GIN (payload);

-- Prevent updates and deletes on the event store (immutability)
CREATE OR REPLACE FUNCTION prevent_event_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'equity_events is append-only: UPDATE and DELETE are prohibited';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER enforce_immutability
    BEFORE UPDATE OR DELETE ON equity_events
    FOR EACH ROW EXECUTE FUNCTION prevent_event_mutation();

-- Optimistic concurrency: ensure no two events have the same version in a stream
CREATE UNIQUE INDEX idx_events_stream_version ON equity_events (stream_id, event_version);
```

## Event Type Catalogue

```sql
-- Reference table documenting all event types (not enforced as FK — events are the authority)
CREATE TABLE event_type_registry (
    event_type          VARCHAR(80) PRIMARY KEY,
    category            VARCHAR(30) NOT NULL,
    description         TEXT NOT NULL,
    payload_schema      JSONB,               -- JSON Schema for the payload
    schema_version      INTEGER NOT NULL DEFAULT 1,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Seed the registry
INSERT INTO event_type_registry (event_type, category, description) VALUES
-- Company lifecycle
('company.incorporated',           'company',    'Company was incorporated'),
('company.details_updated',        'company',    'Company details (name, address, etc.) changed'),
('company.dissolved',              'company',    'Company was dissolved'),
-- Stock classes
('stock_class.authorized',         'structure',  'New stock class authorized in charter'),
('stock_class.shares_increased',   'structure',  'Authorized shares increased for a stock class'),
('stock_class.terms_amended',      'structure',  'Preferred terms (liquidation pref, participation, etc.) amended'),
-- Stock plans
('stock_plan.adopted',             'structure',  'Equity incentive plan adopted by board'),
('stock_plan.shares_increased',    'structure',  'Share reserve increased for a stock plan'),
('stock_plan.terminated',          'structure',  'Stock plan terminated'),
-- Stakeholders
('stakeholder.created',            'stakeholder','New stakeholder added to the cap table'),
('stakeholder.details_updated',    'stakeholder','Stakeholder personal/entity details changed'),
('stakeholder.employment_started', 'stakeholder','Employee started employment'),
('stakeholder.employment_ended',   'stakeholder','Employee terminated/resigned'),
-- Stock issuances
('stock.issued',                   'equity',     'Shares issued to a stakeholder'),
('stock.transferred',              'equity',     'Shares transferred between stakeholders'),
('stock.cancelled',                'equity',     'Shares cancelled/retired'),
('stock.repurchased',              'equity',     'Company repurchased shares from stakeholder'),
('stock.split',                    'equity',     'Stock split applied to a class'),
-- Option grants
('option.granted',                 'equity',     'Stock option grant issued'),
('option.vested',                  'equity',     'Portion of option grant vested'),
('option.exercised',               'equity',     'Option shares exercised'),
('option.cancelled',               'equity',     'Option grant cancelled/forfeited'),
('option.expired',                 'equity',     'Option grant expired unexercised'),
('option.acceleration_triggered',  'equity',     'Vesting acceleration triggered'),
-- RSU grants
('rsu.granted',                    'equity',     'RSU grant issued'),
('rsu.vested',                     'equity',     'RSU units vested'),
('rsu.settled',                    'equity',     'RSU units settled (shares delivered)'),
('rsu.cancelled',                  'equity',     'RSU grant cancelled/forfeited'),
-- SAFEs
('safe.issued',                    'convertible','SAFE issued to investor'),
('safe.converted',                 'convertible','SAFE converted to equity in a priced round'),
('safe.cancelled',                 'convertible','SAFE cancelled'),
-- Convertible notes
('note.issued',                    'convertible','Convertible note issued'),
('note.interest_accrued',          'convertible','Interest accrued on convertible note'),
('note.converted',                 'convertible','Convertible note converted to equity'),
('note.repaid',                    'convertible','Convertible note repaid at maturity'),
-- Warrants
('warrant.issued',                 'convertible','Warrant issued'),
('warrant.exercised',              'convertible','Warrant exercised'),
('warrant.expired',                'convertible','Warrant expired'),
-- Valuations
('valuation.completed',            'valuation',  '409A or other valuation completed'),
('valuation.superseded',           'valuation',  'Previous valuation superseded by new one'),
-- Funding rounds
('round.opened',                   'fundraising','Funding round opened'),
('round.investment_received',      'fundraising','Investment received in a funding round'),
('round.closed',                   'fundraising','Funding round closed'),
-- Compliance
('compliance.alert_raised',        'compliance', 'Compliance threshold alert raised'),
('compliance.alert_resolved',      'compliance', 'Compliance alert resolved'),
-- Documents
('document.created',               'document',   'Document uploaded or generated'),
('document.signed',                'document',   'Document signed by a party'),
('document.fully_executed',        'document',   'All parties have signed the document');
```

## Event Payload Examples

```jsonc
// option.granted event payload
{
    "grant_id": "550e8400-e29b-41d4-a716-446655440000",
    "stakeholder_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "stock_plan_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "stock_class_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
    "grant_type": "iso",
    "total_shares": 50000,
    "exercise_price": 0.50,
    "fmv_at_grant": 0.50,
    "valuation_id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "grant_date": "2025-03-15",
    "vesting_start_date": "2025-03-15",
    "expiration_date": "2035-03-15",
    "vesting_schedule": {
        "total_months": 48,
        "cliff_months": 12,
        "cliff_percentage": 0.25,
        "frequency": "monthly"
    },
    "early_exercise_allowed": false,
    "board_approval_date": "2025-03-10",
    "document_id": "d4e5f6a7-b8c9-0123-defa-234567890123"
}

// stock.issued event payload (e.g., from a priced round)
{
    "holding_id": "e5f6a7b8-c9d0-1234-efab-345678901234",
    "stakeholder_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "stock_class_id": "f6a7b8c9-d0e1-2345-fabc-456789012345",
    "shares": 1000000,
    "price_per_share": 1.25,
    "total_amount": 1250000.00,
    "acquisition_type": "purchase",
    "funding_round_id": "a7b8c9d0-e1f2-3456-abcd-567890123456",
    "certificate_number": "CS-001"
}

// safe.converted event payload
{
    "safe_id": "b8c9d0e1-f2a3-4567-bcde-678901234567",
    "stakeholder_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "investment_amount": 500000.00,
    "safe_type": "post_money",
    "valuation_cap": 10000000.00,
    "conversion_price": 0.8333,
    "shares_issued": 600000,
    "stock_class_id": "f6a7b8c9-d0e1-2345-fabc-456789012345",
    "funding_round_id": "a7b8c9d0-e1f2-3456-abcd-567890123456",
    "resulting_holding_id": "c9d0e1f2-a3b4-5678-cdef-789012345678"
}

// valuation.completed event payload
{
    "valuation_id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "valuation_type": "409a",
    "valuation_date": "2025-03-01",
    "price_per_share": 0.50,
    "enterprise_value": 5000000.00,
    "methodology": "hybrid",
    "fair_value_level": 3,
    "provider_name": "AI Valuation Engine",
    "provider_type": "ai_assisted",
    "effective_start_date": "2025-03-01"
}
```

---

## Read Models (Materialised Projections)

These tables are derived from the event store and rebuilt on demand. They are the "query" side of CQRS.

### Current State Projections

```sql
-- Materialised view: current cap table (rebuilt from events)
CREATE TABLE rm_cap_table (
    company_id          UUID NOT NULL,
    stakeholder_id      UUID NOT NULL,
    stock_class_id      UUID NOT NULL,
    total_shares        BIGINT NOT NULL DEFAULT 0,
    last_event_id       UUID NOT NULL,          -- last event that updated this row
    last_updated_at     TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (company_id, stakeholder_id, stock_class_id)
);

CREATE INDEX idx_rm_cap_company ON rm_cap_table (company_id);
CREATE INDEX idx_rm_cap_stakeholder ON rm_cap_table (stakeholder_id);

-- Materialised view: current option grants
CREATE TABLE rm_option_grants (
    grant_id            UUID PRIMARY KEY,
    company_id          UUID NOT NULL,
    stakeholder_id      UUID NOT NULL,
    stock_plan_id       UUID NOT NULL,
    stock_class_id      UUID NOT NULL,
    grant_type          VARCHAR(10) NOT NULL,
    grant_date          DATE NOT NULL,
    total_shares        BIGINT NOT NULL,
    exercise_price      NUMERIC(20,6) NOT NULL,
    fmv_at_grant        NUMERIC(20,6) NOT NULL,
    vesting_start_date  DATE NOT NULL,
    expiration_date     DATE NOT NULL,
    shares_vested       BIGINT NOT NULL DEFAULT 0,
    shares_exercised    BIGINT NOT NULL DEFAULT 0,
    shares_cancelled    BIGINT NOT NULL DEFAULT 0,
    shares_outstanding  BIGINT NOT NULL DEFAULT 0,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_grants_company ON rm_option_grants (company_id);
CREATE INDEX idx_rm_grants_stakeholder ON rm_option_grants (stakeholder_id);
CREATE INDEX idx_rm_grants_status ON rm_option_grants (company_id, status);

-- Materialised view: current SAFEs
CREATE TABLE rm_safes (
    safe_id             UUID PRIMARY KEY,
    company_id          UUID NOT NULL,
    stakeholder_id      UUID NOT NULL,
    investment_amount   NUMERIC(20,2) NOT NULL,
    safe_type           VARCHAR(30) NOT NULL,
    valuation_cap       NUMERIC(20,2),
    discount_rate       NUMERIC(5,4),
    issue_date          DATE NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'outstanding',
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_safes_company ON rm_safes (company_id);

-- Materialised view: current convertible notes
CREATE TABLE rm_convertible_notes (
    note_id             UUID PRIMARY KEY,
    company_id          UUID NOT NULL,
    stakeholder_id      UUID NOT NULL,
    principal_amount    NUMERIC(20,2) NOT NULL,
    accrued_interest    NUMERIC(20,2) NOT NULL DEFAULT 0,
    interest_rate       NUMERIC(5,4) NOT NULL,
    valuation_cap       NUMERIC(20,2),
    discount_rate       NUMERIC(5,4),
    maturity_date       DATE NOT NULL,
    issue_date          DATE NOT NULL,
    status              VARCHAR(20) NOT NULL DEFAULT 'outstanding',
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

-- Materialised view: stakeholders
CREATE TABLE rm_stakeholders (
    stakeholder_id      UUID PRIMARY KEY,
    company_id          UUID NOT NULL,
    stakeholder_type    VARCHAR(20) NOT NULL,
    display_name        TEXT NOT NULL,
    email               TEXT,
    relationship        VARCHAR(30) NOT NULL,
    employment_status   VARCHAR(20),
    country             VARCHAR(2),
    accredited_investor BOOLEAN DEFAULT FALSE,
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_stakeholders_company ON rm_stakeholders (company_id);

-- Materialised view: companies
CREATE TABLE rm_companies (
    company_id          UUID PRIMARY KEY,
    legal_name          TEXT NOT NULL,
    jurisdiction        VARCHAR(10) NOT NULL,
    entity_type         VARCHAR(50),
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

-- Materialised view: stock classes
CREATE TABLE rm_stock_classes (
    stock_class_id      UUID PRIMARY KEY,
    company_id          UUID NOT NULL,
    name                TEXT NOT NULL,
    class_type          VARCHAR(20) NOT NULL,
    authorized_shares   BIGINT NOT NULL,
    par_value           NUMERIC(10,6),
    price_per_share     NUMERIC(20,6),
    seniority           INTEGER NOT NULL,
    liquidation_preference_multiple NUMERIC(5,2),
    is_participating    BOOLEAN DEFAULT FALSE,
    participation_cap_multiple NUMERIC(5,2),
    conversion_ratio    NUMERIC(10,6),
    anti_dilution_type  VARCHAR(30),
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_classes_company ON rm_stock_classes (company_id);

-- Materialised view: active valuations
CREATE TABLE rm_valuations (
    valuation_id        UUID PRIMARY KEY,
    company_id          UUID NOT NULL,
    valuation_type      VARCHAR(30) NOT NULL,
    valuation_date      DATE NOT NULL,
    price_per_share     NUMERIC(20,6) NOT NULL,
    methodology         VARCHAR(30),
    fair_value_level    INTEGER,
    status              VARCHAR(20) NOT NULL,
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rm_valuations_company ON rm_valuations (company_id);
```

### Aggregate Projections

```sql
-- Materialised view: fully diluted share count per company
CREATE TABLE rm_fully_diluted (
    company_id          UUID PRIMARY KEY,
    outstanding_shares  BIGINT NOT NULL DEFAULT 0,
    unexercised_options BIGINT NOT NULL DEFAULT 0,
    unvested_rsus       BIGINT NOT NULL DEFAULT 0,
    outstanding_warrants BIGINT NOT NULL DEFAULT 0,
    convertible_safe_shares BIGINT NOT NULL DEFAULT 0,  -- estimated conversion shares
    convertible_note_shares BIGINT NOT NULL DEFAULT 0,
    fully_diluted_total BIGINT NOT NULL DEFAULT 0,
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL
);

-- Materialised view: Rule 701 rolling 12-month issuance
CREATE TABLE rm_rule_701 (
    company_id          UUID NOT NULL,
    as_of_date          DATE NOT NULL,
    rolling_12m_issuance NUMERIC(20,2) NOT NULL,
    threshold_10m       BOOLEAN NOT NULL DEFAULT FALSE,  -- true if > $10M
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (company_id, as_of_date)
);

-- Materialised view: ASC 718 compensation expense
CREATE TABLE rm_asc_718 (
    company_id          UUID NOT NULL,
    grant_id            UUID NOT NULL,
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    expense_amount      NUMERIC(20,2) NOT NULL,
    cumulative_expense  NUMERIC(20,2) NOT NULL,
    fair_value_per_unit NUMERIC(20,6),
    last_event_id       UUID NOT NULL,
    last_updated_at     TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (company_id, grant_id, period_start)
);
```

### Snapshots (Performance Optimisation)

```sql
-- Periodic snapshots to avoid replaying entire event history
CREATE TABLE event_snapshots (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id           UUID NOT NULL,
    stream_type         VARCHAR(30) NOT NULL,
    snapshot_version    INTEGER NOT NULL,        -- event_version at time of snapshot
    state               JSONB NOT NULL,           -- full projected state at this point
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_snapshots_stream ON event_snapshots (stream_id, snapshot_version DESC);
```

---

## Projection Engine

```sql
-- Projection checkpoint tracking (which events have been applied to which read model)
CREATE TABLE projection_checkpoints (
    projection_name     VARCHAR(80) PRIMARY KEY,  -- e.g., 'rm_cap_table', 'rm_option_grants'
    last_event_id       UUID NOT NULL,
    last_event_version  BIGINT NOT NULL,
    last_processed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    status              VARCHAR(20) NOT NULL DEFAULT 'running',  -- 'running', 'paused', 'rebuilding'
    error_message       TEXT
);

-- Example: projection function for option.granted events
CREATE OR REPLACE FUNCTION project_option_granted(event_payload JSONB, event_id UUID)
RETURNS VOID AS $$
BEGIN
    INSERT INTO rm_option_grants (
        grant_id, company_id, stakeholder_id, stock_plan_id, stock_class_id,
        grant_type, grant_date, total_shares, exercise_price, fmv_at_grant,
        vesting_start_date, expiration_date, shares_outstanding, status,
        last_event_id, last_updated_at
    ) VALUES (
        (event_payload->>'grant_id')::UUID,
        (event_payload->>'company_id')::UUID,
        (event_payload->>'stakeholder_id')::UUID,
        (event_payload->>'stock_plan_id')::UUID,
        (event_payload->>'stock_class_id')::UUID,
        event_payload->>'grant_type',
        (event_payload->>'grant_date')::DATE,
        (event_payload->>'total_shares')::BIGINT,
        (event_payload->>'exercise_price')::NUMERIC,
        (event_payload->>'fmv_at_grant')::NUMERIC,
        (event_payload->>'vesting_start_date')::DATE,
        (event_payload->>'expiration_date')::DATE,
        (event_payload->>'total_shares')::BIGINT,
        'active',
        event_id,
        now()
    );
END;
$$ LANGUAGE plpgsql;

-- Example: projection function for option.exercised events
CREATE OR REPLACE FUNCTION project_option_exercised(event_payload JSONB, event_id UUID)
RETURNS VOID AS $$
DECLARE
    v_shares_exercised BIGINT := (event_payload->>'shares_exercised')::BIGINT;
BEGIN
    -- Update option grant read model
    UPDATE rm_option_grants SET
        shares_exercised = shares_exercised + v_shares_exercised,
        shares_outstanding = shares_outstanding - v_shares_exercised,
        status = CASE
            WHEN shares_outstanding - v_shares_exercised <= 0 THEN 'fully_exercised'
            ELSE status
        END,
        last_event_id = event_id,
        last_updated_at = now()
    WHERE grant_id = (event_payload->>'grant_id')::UUID;

    -- Add shares to cap table read model
    INSERT INTO rm_cap_table (company_id, stakeholder_id, stock_class_id, total_shares, last_event_id, last_updated_at)
    VALUES (
        (event_payload->>'company_id')::UUID,
        (event_payload->>'stakeholder_id')::UUID,
        (event_payload->>'stock_class_id')::UUID,
        v_shares_exercised,
        event_id,
        now()
    )
    ON CONFLICT (company_id, stakeholder_id, stock_class_id)
    DO UPDATE SET
        total_shares = rm_cap_table.total_shares + v_shares_exercised,
        last_event_id = event_id,
        last_updated_at = now();
END;
$$ LANGUAGE plpgsql;
```

---

## Point-in-Time Query Examples

```sql
-- Reconstruct the cap table as of a specific date
-- (This replays events from the event store, not from a read model)
WITH events_up_to AS (
    SELECT
        payload->>'stakeholder_id' AS stakeholder_id,
        payload->>'stock_class_id' AS stock_class_id,
        CASE
            WHEN event_type = 'stock.issued' THEN (payload->>'shares')::BIGINT
            WHEN event_type = 'stock.cancelled' THEN -(payload->>'shares')::BIGINT
            WHEN event_type = 'stock.transferred' THEN
                CASE
                    WHEN payload->>'stakeholder_id' = payload->>'to_stakeholder_id'
                    THEN (payload->>'shares')::BIGINT
                    ELSE -(payload->>'shares')::BIGINT
                END
            WHEN event_type = 'option.exercised' THEN (payload->>'shares_exercised')::BIGINT
            ELSE 0
        END AS share_delta
    FROM equity_events
    WHERE company_id = '...'
      AND occurred_at <= '2024-03-15T23:59:59Z'  -- point-in-time
      AND event_type IN ('stock.issued', 'stock.cancelled', 'stock.transferred', 'option.exercised')
)
SELECT
    stakeholder_id,
    stock_class_id,
    SUM(share_delta) AS shares_held
FROM events_up_to
GROUP BY stakeholder_id, stock_class_id
HAVING SUM(share_delta) > 0
ORDER BY shares_held DESC;

-- Rule 701 rolling 12-month issuance from events
SELECT
    occurred_at::DATE AS event_date,
    SUM(
        CASE
            WHEN event_type IN ('option.granted', 'rsu.granted')
            THEN (payload->>'total_shares')::BIGINT * (payload->>'fmv_at_grant')::NUMERIC
            WHEN event_type = 'stock.issued' AND payload->>'acquisition_type' = 'grant'
            THEN (payload->>'shares')::BIGINT * (payload->>'price_per_share')::NUMERIC
            ELSE 0
        END
    ) OVER (
        ORDER BY occurred_at
        RANGE BETWEEN INTERVAL '12 months' PRECEDING AND CURRENT ROW
    ) AS rolling_12m_issuance_value
FROM equity_events
WHERE company_id = '...'
  AND event_type IN ('option.granted', 'rsu.granted', 'stock.issued')
ORDER BY occurred_at;
```

---

## Supporting Tables (Non-Event)

```sql
-- Users and access control (operational, not event-sourced)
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
    company_id          UUID NOT NULL,
    role                VARCHAR(30) NOT NULL,
    stakeholder_id      UUID,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, company_id)
);

-- Document storage metadata (documents referenced by events)
CREATE TABLE documents (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL,
    document_type       VARCHAR(50) NOT NULL,
    title               TEXT NOT NULL,
    file_path           TEXT,
    mime_type           VARCHAR(100),
    esign_provider      VARCHAR(30),
    esign_envelope_id   TEXT,
    esign_status        VARCHAR(20) DEFAULT 'draft',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_company ON documents (company_id);

-- API tokens
CREATE TABLE api_tokens (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL,
    name                TEXT NOT NULL,
    token_hash          TEXT NOT NULL,
    scopes              TEXT[] NOT NULL,
    expires_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Idempotency keys (prevent duplicate event recording)
CREATE TABLE idempotency_keys (
    key                 VARCHAR(255) PRIMARY KEY,
    event_id            UUID NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Create a TTL cleanup for old idempotency keys
CREATE INDEX idx_idempotency_created ON idempotency_keys (created_at);
```

---

## GDPR Crypto-Shredding Pattern

```sql
-- Per-stakeholder encryption keys for GDPR erasure
-- When a stakeholder exercises right-to-erasure, delete their key
-- rather than deleting events (which would break the event stream)
CREATE TABLE stakeholder_encryption_keys (
    stakeholder_id      UUID PRIMARY KEY,
    company_id          UUID NOT NULL,
    encryption_key      BYTEA NOT NULL,         -- AES-256 key (encrypted with master key)
    key_version         INTEGER NOT NULL DEFAULT 1,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at          TIMESTAMPTZ              -- set on erasure request; key is zeroed
);

-- PII fields in event payloads are encrypted with the stakeholder's key.
-- On GDPR erasure: zero the key in stakeholder_encryption_keys.
-- Events remain in the stream but PII becomes unreadable.
-- Read models are purged of the stakeholder's data.
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | Partitioned by year; append-only |
| Event Registry | 1 | Event type documentation |
| Read Models — Current State | 7 | Cap table, grants, SAFEs, notes, stakeholders, companies, stock classes |
| Read Models — Aggregates | 3 | Fully diluted, Rule 701, ASC 718 |
| Read Models — Valuations | 1 | Active valuations |
| Snapshots | 1 | Performance optimisation |
| Projection Engine | 1 | Checkpoint tracking |
| Users & Access | 2 | Users, company access |
| Documents | 1 | Document metadata |
| API & Infrastructure | 2 | API tokens, idempotency keys |
| GDPR | 1 | Crypto-shredding keys |
| **Total** | **21** | Plus projection functions |

---

## Key Design Decisions

1. **Single event table with JSONB payload**: Rather than separate tables per event type, all events go into `equity_events` with a typed JSONB payload. This simplifies the event store, enables cross-type queries, and allows new event types to be added without DDL changes.

2. **Partitioned by `recorded_at`**: Annual partitioning keeps query performance manageable as the event store grows. Older partitions can be moved to cold storage without affecting current operations.

3. **Immutability enforced at the database level**: A trigger prevents UPDATE and DELETE on the event store. Combined with REVOKE UPDATE, DELETE permissions on the application role, this provides defense-in-depth for audit trail integrity.

4. **Optimistic concurrency via stream version**: The `(stream_id, event_version)` unique index prevents concurrent writes to the same aggregate from creating conflicting states. The application must retry on version conflicts.

5. **Read models are disposable**: Every `rm_*` table can be dropped and rebuilt from the event store. This is critical for schema evolution — when the read model schema needs to change, simply rebuild from events rather than migrating data.

6. **Correlation IDs for multi-event operations**: A funding round involves many events (round opened, investments received, SAFEs converted, shares issued). The `correlation_id` groups them for atomic querying and rollback analysis.

7. **Crypto-shredding for GDPR compliance**: Rather than deleting events (which would break the immutable log), PII in event payloads is encrypted with per-stakeholder keys. On erasure request, the key is destroyed, rendering PII unreadable while preserving event stream integrity.

8. **Snapshots for performance**: For companies with thousands of events, replaying from event zero is expensive. Periodic snapshots capture projected state at a point in time; replay starts from the latest snapshot rather than the beginning.

9. **OCF export as a projection**: OCF-format export is just another projection — replay events, group by OCF object type, and serialize to JSON. This means OCF compatibility is achieved without any additional storage.

10. **Event schema versioning**: The `schema_version` field on each event enables payload schema evolution. Projection functions use version-aware deserialization to handle old and new event formats consistently.
