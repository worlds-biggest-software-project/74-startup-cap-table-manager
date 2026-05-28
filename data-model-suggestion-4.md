# Data Model Suggestion 4: Graph-Relational (Ownership Chains & Waterfall Analysis)

> Project: Startup Cap Table Manager · Created: 2026-05-12

## Philosophy

This model supplements a relational core with a property graph layer that models the complex relationship networks inherent in cap tables: ownership chains (who owns what, through which entities), investor fund hierarchies (LP -> GP -> Fund -> SPV -> Company), SAFE/note conversion dependencies (which instruments convert into which stock classes under which round terms), and liquidation waterfalls (the directed graph of preference stacks and participation rights that determines exit proceeds distribution).

The core principle is **relationships are first-class data**. In a traditional relational cap table, ownership is implicit in foreign keys. In a graph model, ownership is an explicit edge with its own properties (acquisition date, cost basis, vesting status). This makes queries that traverse ownership chains — "who are the ultimate beneficial owners of 5%+ of the company?", "what is the full chain of entities between this LP and their indirect holding?", "which investors have board seat rights through any of their fund vehicles?" — natural graph traversals rather than complex recursive CTEs.

Property graph databases (Neo4j, Amazon Neptune) and graph layers on relational databases (Apache AGE for PostgreSQL, `ltree`, recursive CTEs) are used in financial compliance (anti-money-laundering entity resolution), corporate governance (beneficial ownership registries), and social network analysis. For cap table management, the graph layer is most valuable for: (1) waterfall analysis, where the directed graph of liquidation preferences determines payout order; (2) beneficial ownership analysis for SEC Rule 12g and international transparency registries; and (3) conflict-of-interest detection when investors sit on boards of competing portfolio companies.

**Best for:** Teams building for complex cap tables with multi-layered ownership structures (funds, SPVs, trusts), sophisticated waterfall analysis, beneficial ownership reporting, and AI-powered relationship intelligence.

**Trade-offs:**
- Pro: Ownership chain queries that require recursive CTEs in relational models are simple graph traversals
- Pro: Waterfall analysis maps directly to a directed acyclic graph (DAG) of preference stacks
- Pro: Beneficial ownership analysis (SEC Rule 12g, EU Anti-Money Laundering Directives) is a natural graph query
- Pro: AI-powered conflict-of-interest and relationship intelligence leverage the graph structure
- Pro: Adding new relationship types (board seats, advisory roles, side letters) requires no schema change
- Con: Additional infrastructure complexity — either a graph database (Neo4j) or a graph extension (Apache AGE)
- Con: Most developers are less familiar with graph query languages (Cypher, GQL) than SQL
- Con: Graph databases are generally less mature for ACID transactions than PostgreSQL
- Con: Dual read paths (relational for CRUD, graph for traversals) increase application complexity
- Con: Overkill for simple cap tables with fewer than 50 stakeholders and no multi-entity structures

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Open Cap Format (OCF) | Relational tables store OCF-compatible data; graph edges represent OCF stakeholder-security relationships |
| IRS Section 409A | Valuations in relational layer; graph connects grants to valuations for audit trail traversal |
| IRC §422 (ISO) | ISO grants as graph nodes; edges connect to vesting schedules and exercise events |
| SEC Rule 701 | Relational aggregation for rolling 12-month issuance |
| SEC Rule 12g | Graph traversal for shareholder count including beneficial owners behind entities |
| FASB ASC 718 | Relational table for expense computation; graph connects grants to stakeholders and plans |
| EU Anti-Money Laundering Directive 6 (AMLD6) | Graph traversal for beneficial ownership identification (25%+ indirect ownership) |
| UK PSC Register | Graph query for Persons of Significant Control (25%+ ownership or voting rights) |
| ISO 17442 (LEI) | Legal Entity Identifier stored on entity stakeholder nodes for global identification |
| ISO 3166-1 | Jurisdiction on company and entity nodes |

---

## Relational Core Tables

The relational layer handles standard CRUD operations, transactional integrity, and data that does not benefit from graph traversal.

### Companies

```sql
CREATE TABLE companies (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    legal_name          TEXT NOT NULL,
    dba_name            TEXT,
    jurisdiction        VARCHAR(10) NOT NULL,
    entity_type         VARCHAR(50) NOT NULL,
    ein                 VARCHAR(20),
    country             VARCHAR(2) NOT NULL DEFAULT 'US',
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    incorporation_date  DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_companies_jurisdiction ON companies (jurisdiction);
```

### Stakeholders

```sql
CREATE TABLE stakeholders (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    stakeholder_type    VARCHAR(20) NOT NULL,     -- 'individual', 'entity'
    display_name        TEXT NOT NULL,
    email               TEXT,
    country             VARCHAR(2) DEFAULT 'US',
    relationship        VARCHAR(30) NOT NULL,
    accredited_investor BOOLEAN DEFAULT FALSE,
    -- Entity-specific
    lei                 VARCHAR(20),              -- ISO 17442 Legal Entity Identifier
    parent_entity_id    UUID REFERENCES stakeholders(id),  -- for fund/SPV hierarchies
    -- Individual-specific
    first_name          TEXT,
    last_name           TEXT,
    tax_id_encrypted    TEXT,
    employment_status   VARCHAR(20),
    employment_start_date DATE,
    employment_end_date DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stakeholders_company ON stakeholders (company_id);
CREATE INDEX idx_stakeholders_parent ON stakeholders (parent_entity_id);
CREATE INDEX idx_stakeholders_lei ON stakeholders (lei) WHERE lei IS NOT NULL;
```

### Stock Classes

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
    -- Preferred terms
    liq_pref_multiple   NUMERIC(5,2),
    is_participating    BOOLEAN DEFAULT FALSE,
    participation_cap   NUMERIC(5,2),
    conversion_ratio    NUMERIC(10,6) DEFAULT 1.0,
    anti_dilution_type  VARCHAR(30),
    votes_per_share     NUMERIC(10,4) DEFAULT 1.0,
    auto_convert_on_ipo BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_stock_classes_company ON stock_classes (company_id);
CREATE INDEX idx_stock_classes_seniority ON stock_classes (company_id, seniority);
```

### Securities (Stock Holdings, Options, SAFEs, Notes, Warrants)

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
    -- Common financial fields
    price_per_unit      NUMERIC(20,6),
    total_value         NUMERIC(20,2),
    -- Option/warrant specific
    exercise_price      NUMERIC(20,6),
    expiration_date     DATE,
    grant_type          VARCHAR(10),              -- 'iso', 'nso', 'emi'
    fmv_at_grant        NUMERIC(20,6),
    valuation_id        UUID REFERENCES valuations(id),
    -- Vesting
    vesting_schedule_id UUID REFERENCES vesting_schedules(id),
    vesting_start_date  DATE,
    shares_vested       BIGINT DEFAULT 0,
    shares_exercised    BIGINT DEFAULT 0,
    shares_cancelled    BIGINT DEFAULT 0,
    -- Convertible specific
    valuation_cap       NUMERIC(20,2),
    discount_rate       NUMERIC(5,4),
    interest_rate       NUMERIC(5,4),
    maturity_date       DATE,
    -- Extended attributes
    attributes          JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_securities_company ON securities (company_id);
CREATE INDEX idx_securities_stakeholder ON securities (stakeholder_id);
CREATE INDEX idx_securities_type ON securities (company_id, security_type);
CREATE INDEX idx_securities_status ON securities (company_id, status);
```

### Stock Plans, Vesting Schedules, Valuations, Funding Rounds

```sql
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
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE vesting_schedules (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    name                TEXT NOT NULL,
    total_vesting_months INTEGER NOT NULL,
    cliff_months        INTEGER DEFAULT 0,
    vesting_frequency   VARCHAR(20) NOT NULL DEFAULT 'monthly',
    cliff_percentage    NUMERIC(5,4),
    acceleration_single BOOLEAN DEFAULT FALSE,
    acceleration_double BOOLEAN DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE valuations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    valuation_type      VARCHAR(30) NOT NULL,
    valuation_date      DATE NOT NULL,
    price_per_share     NUMERIC(20,6) NOT NULL,
    enterprise_value    NUMERIC(20,2),
    methodology         VARCHAR(30),
    fair_value_level    INTEGER,
    provider_name       TEXT,
    effective_start_date DATE NOT NULL,
    effective_end_date  DATE,
    status              VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    round_date          DATE,
    close_date          DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE round_investments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    funding_round_id    UUID NOT NULL REFERENCES funding_rounds(id) ON DELETE CASCADE,
    stakeholder_id      UUID NOT NULL REFERENCES stakeholders(id),
    investment_amount   NUMERIC(20,2) NOT NULL,
    shares_purchased    BIGINT,
    pro_rata_rights     BOOLEAN DEFAULT FALSE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Transactions, Documents, Users

```sql
CREATE TABLE transactions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    transaction_type    VARCHAR(50) NOT NULL,
    transaction_date    DATE NOT NULL,
    security_id         UUID REFERENCES securities(id),
    stakeholder_id      UUID REFERENCES stakeholders(id),
    shares              BIGINT,
    price_per_share     NUMERIC(20,6),
    total_amount        NUMERIC(20,2),
    details             JSONB DEFAULT '{}',
    performed_by_user_id UUID,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_transactions_company ON transactions (company_id, transaction_date DESC);
CREATE INDEX idx_transactions_stakeholder ON transactions (stakeholder_id);

CREATE TABLE documents (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    document_type       VARCHAR(50) NOT NULL,
    title               TEXT NOT NULL,
    file_path           TEXT,
    esign_status        VARCHAR(20) DEFAULT 'draft',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email               TEXT NOT NULL UNIQUE,
    password_hash       TEXT,
    name                TEXT NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_company_access (
    user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    company_id          UUID NOT NULL REFERENCES companies(id) ON DELETE CASCADE,
    role                VARCHAR(30) NOT NULL,
    stakeholder_id      UUID REFERENCES stakeholders(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, company_id)
);
```

---

## Graph Layer: Property Graph Tables

The graph layer represents ownership, conversion, and governance relationships as explicit edges in a property graph stored in PostgreSQL.

```sql
-- Graph nodes: a unified node table indexing all entities that participate in relationships
CREATE TABLE graph_nodes (
    node_id             UUID PRIMARY KEY,          -- matches the PK of the source table
    node_type           VARCHAR(30) NOT NULL,
    -- Types: 'company', 'stakeholder', 'stock_class', 'security', 'funding_round',
    --        'valuation', 'stock_plan', 'document'
    company_id          UUID,                       -- for tenant scoping
    label               TEXT NOT NULL,              -- human-readable label
    properties          JSONB DEFAULT '{}',         -- cached/denormalised properties for graph queries
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_nodes_type ON graph_nodes (node_type);
CREATE INDEX idx_graph_nodes_company ON graph_nodes (company_id);
CREATE INDEX idx_graph_nodes_properties ON graph_nodes USING GIN (properties);

-- Graph edges: directed relationships between nodes
CREATE TABLE graph_edges (
    edge_id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_node_id      UUID NOT NULL REFERENCES graph_nodes(node_id) ON DELETE CASCADE,
    target_node_id      UUID NOT NULL REFERENCES graph_nodes(node_id) ON DELETE CASCADE,
    edge_type           VARCHAR(50) NOT NULL,
    -- Edge types (see Edge Type Catalogue below)
    company_id          UUID,                       -- for tenant scoping
    -- Edge properties
    properties          JSONB DEFAULT '{}',
    -- Temporal validity
    effective_from      DATE,
    effective_to        DATE,                       -- NULL = currently valid
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_edges_source ON graph_edges (source_node_id, edge_type);
CREATE INDEX idx_graph_edges_target ON graph_edges (target_node_id, edge_type);
CREATE INDEX idx_graph_edges_type ON graph_edges (edge_type);
CREATE INDEX idx_graph_edges_company ON graph_edges (company_id);
CREATE INDEX idx_graph_edges_temporal ON graph_edges (effective_from, effective_to);
CREATE INDEX idx_graph_edges_properties ON graph_edges USING GIN (properties);

-- Composite index for ownership traversal
CREATE INDEX idx_graph_edges_ownership ON graph_edges (source_node_id, edge_type, effective_to)
    WHERE edge_type IN ('owns_shares', 'holds_options', 'holds_safe', 'holds_note', 'holds_warrant');
```

### Edge Type Catalogue

```sql
-- Documentation of all graph edge types
CREATE TABLE graph_edge_types (
    edge_type           VARCHAR(50) PRIMARY KEY,
    source_node_type    VARCHAR(30) NOT NULL,
    target_node_type    VARCHAR(30) NOT NULL,
    description         TEXT NOT NULL,
    properties_schema   JSONB                       -- JSON Schema for edge properties
);

INSERT INTO graph_edge_types (edge_type, source_node_type, target_node_type, description) VALUES
-- Ownership relationships
('owns_shares',         'stakeholder', 'stock_class',    'Stakeholder owns shares of a stock class'),
('holds_options',       'stakeholder', 'stock_plan',     'Stakeholder holds options under a stock plan'),
('holds_safe',          'stakeholder', 'company',        'Stakeholder holds a SAFE in the company'),
('holds_note',          'stakeholder', 'company',        'Stakeholder holds a convertible note'),
('holds_warrant',       'stakeholder', 'stock_class',    'Stakeholder holds warrants for a stock class'),

-- Entity structure relationships
('subsidiary_of',       'company',     'company',        'Company is a subsidiary of another company'),
('fund_vehicle_of',     'stakeholder', 'stakeholder',    'Entity is a fund vehicle (SPV/fund) of another entity'),
('lp_in',               'stakeholder', 'stakeholder',    'Stakeholder is an LP in a fund entity'),
('gp_of',               'stakeholder', 'stakeholder',    'Stakeholder is a GP of a fund entity'),
('beneficial_owner_of', 'stakeholder', 'stakeholder',    'Individual is the beneficial owner of an entity'),
('trust_beneficiary_of','stakeholder', 'stakeholder',    'Individual is a beneficiary of a trust entity'),

-- Governance relationships
('board_member_of',     'stakeholder', 'company',        'Stakeholder serves on the board of directors'),
('officer_of',          'stakeholder', 'company',        'Stakeholder is an officer of the company'),
('advisor_to',          'stakeholder', 'company',        'Stakeholder advises the company'),
('board_observer_of',   'stakeholder', 'company',        'Stakeholder has board observer rights'),

-- Structural relationships
('issued_under',        'security',    'stock_plan',     'Security was issued under a stock plan'),
('belongs_to_class',    'security',    'stock_class',    'Security belongs to a stock class'),
('authorized_by',       'stock_class', 'company',        'Stock class is authorized by the company charter'),
('converts_to',         'security',    'stock_class',    'Convertible security converts to this stock class'),
('valued_by',           'security',    'valuation',      'Security references this valuation for FMV'),
('funded_by',           'security',    'funding_round',  'Security was issued in this funding round'),

-- Document relationships
('signed_by',           'document',    'stakeholder',    'Document was signed by stakeholder'),
('evidences',           'document',    'security',       'Document is the legal evidence of a security'),

-- Preference/waterfall relationships
('senior_to',           'stock_class', 'stock_class',    'Stock class has liquidation priority over another'),
('pari_passu_with',     'stock_class', 'stock_class',    'Stock classes share the same liquidation priority');
```

### Edge Property Examples

```jsonc
// owns_shares edge properties
{
    "security_id": "uuid-of-holding",
    "shares": 1000000,
    "cost_basis_per_share": 0.0001,
    "acquisition_type": "founding",
    "acquisition_date": "2024-01-15",
    "is_restricted": true,
    "vesting_status": "partially_vested",
    "percentage_of_class": 25.0,
    "percentage_fully_diluted": 20.0,
    "voting_shares": 1000000
}

// fund_vehicle_of edge properties
{
    "fund_name": "Sequoia Capital Fund XV",
    "vintage_year": 2023,
    "fund_size": 2500000000,
    "management_fee": 0.02,
    "carry": 0.20,
    "gp_entity_id": "uuid-of-gp"
}

// beneficial_owner_of edge properties
{
    "ownership_percentage": 100.0,
    "control_type": "direct",
    "psc_nature": "ownership_over_75",  // UK PSC register
    "verification_date": "2024-06-01"
}

// senior_to edge properties (for waterfall)
{
    "preference_multiple": 1.0,
    "is_participating": true,
    "participation_cap": 3.0,
    "conversion_ratio": 1.0
}
```

---

## Graph Queries

### Beneficial Ownership Traversal

```sql
-- Find all ultimate beneficial owners of a company (individuals who own 5%+ through any chain)
WITH RECURSIVE ownership_chain AS (
    -- Start from the company
    SELECT
        e.source_node_id AS owner_id,
        n.node_type AS owner_type,
        n.label AS owner_name,
        (e.properties->>'percentage_fully_diluted')::NUMERIC AS direct_pct,
        (e.properties->>'percentage_fully_diluted')::NUMERIC AS effective_pct,
        1 AS depth,
        ARRAY[e.source_node_id] AS path
    FROM graph_edges e
    JOIN graph_nodes n ON n.node_id = e.source_node_id
    WHERE e.target_node_id = (SELECT node_id FROM graph_nodes WHERE node_id = $1 AND node_type = 'company')
      AND e.edge_type = 'owns_shares'
      AND e.effective_to IS NULL

    UNION ALL

    -- Traverse upward through entity chains (fund_vehicle_of, beneficial_owner_of, lp_in)
    SELECT
        e.source_node_id,
        n.node_type,
        n.label,
        (e.properties->>'ownership_percentage')::NUMERIC AS direct_pct,
        oc.effective_pct * (e.properties->>'ownership_percentage')::NUMERIC / 100.0 AS effective_pct,
        oc.depth + 1,
        oc.path || e.source_node_id
    FROM graph_edges e
    JOIN graph_nodes n ON n.node_id = e.source_node_id
    JOIN ownership_chain oc ON oc.owner_id = e.target_node_id
    WHERE e.edge_type IN ('beneficial_owner_of', 'lp_in', 'gp_of', 'trust_beneficiary_of')
      AND e.effective_to IS NULL
      AND NOT e.source_node_id = ANY(oc.path)  -- prevent cycles
      AND oc.depth < 10  -- safety limit
)
SELECT
    owner_id,
    owner_name,
    owner_type,
    ROUND(effective_pct, 2) AS effective_ownership_pct,
    depth AS chain_depth,
    path
FROM ownership_chain
WHERE owner_type = 'individual'
  AND effective_pct >= 5.0  -- 5% threshold
ORDER BY effective_pct DESC;
```

### Waterfall Analysis via Graph Traversal

```sql
-- Build the liquidation preference waterfall from the seniority graph
WITH preference_stack AS (
    -- Get all stock classes with their seniority edges
    SELECT
        sc.id AS class_id,
        sc.name AS class_name,
        sc.class_type,
        sc.liq_pref_multiple,
        sc.is_participating,
        sc.participation_cap,
        sc.conversion_ratio,
        sc.seniority,
        -- Total invested capital per class
        COALESCE(SUM(ri.investment_amount), 0) AS total_invested
    FROM stock_classes sc
    LEFT JOIN securities s ON s.stock_class_id = sc.id AND s.status = 'active'
        AND s.security_type = 'preferred_stock'
    LEFT JOIN round_investments ri ON ri.stakeholder_id = s.stakeholder_id
    WHERE sc.company_id = $1
    GROUP BY sc.id
    ORDER BY sc.seniority DESC  -- highest seniority (most senior) first
),
-- Calculate waterfall at a given exit valuation
waterfall AS (
    SELECT
        class_id,
        class_name,
        class_type,
        seniority,
        total_invested,
        liq_pref_multiple,
        total_invested * COALESCE(liq_pref_multiple, 0) AS preference_amount,
        is_participating,
        participation_cap,
        conversion_ratio
    FROM preference_stack
)
SELECT
    class_name,
    class_type,
    seniority,
    preference_amount,
    is_participating,
    -- At exit valuation of $X (parameter $2):
    CASE
        WHEN class_type = 'preferred' AND NOT is_participating THEN
            -- Non-participating: MAX(preference, conversion value)
            GREATEST(preference_amount, 0)  -- simplified; full calc uses pro-rata of remainder
        WHEN class_type = 'preferred' AND is_participating THEN
            -- Participating: preference + pro-rata of remainder (up to cap)
            preference_amount  -- simplified; full calc adds participation
        WHEN class_type = 'common' THEN
            0  -- common gets remainder after preferences
    END AS estimated_payout
FROM waterfall
ORDER BY seniority DESC;
```

### Conflict of Interest Detection

```sql
-- Find investors who sit on boards of multiple portfolio companies
SELECT
    n.label AS investor_name,
    n.node_id AS investor_id,
    ARRAY_AGG(DISTINCT cn.label) AS board_seats_at
FROM graph_edges e
JOIN graph_nodes n ON n.node_id = e.source_node_id
JOIN graph_nodes cn ON cn.node_id = e.target_node_id
WHERE e.edge_type = 'board_member_of'
  AND e.effective_to IS NULL
GROUP BY n.node_id, n.label
HAVING COUNT(DISTINCT e.target_node_id) > 1
ORDER BY COUNT(DISTINCT e.target_node_id) DESC;

-- Find all entities connected to a specific investor (network analysis)
WITH RECURSIVE investor_network AS (
    SELECT
        e.target_node_id AS connected_id,
        tn.node_type AS connected_type,
        tn.label AS connected_name,
        e.edge_type AS relationship,
        1 AS depth
    FROM graph_edges e
    JOIN graph_nodes tn ON tn.node_id = e.target_node_id
    WHERE e.source_node_id = $1  -- investor stakeholder ID
      AND e.effective_to IS NULL

    UNION ALL

    SELECT
        e.target_node_id,
        tn.node_type,
        tn.label,
        e.edge_type,
        inv.depth + 1
    FROM graph_edges e
    JOIN graph_nodes tn ON tn.node_id = e.target_node_id
    JOIN investor_network inv ON inv.connected_id = e.source_node_id
    WHERE e.effective_to IS NULL
      AND inv.depth < 5  -- limit traversal depth
)
SELECT DISTINCT connected_name, connected_type, relationship, depth
FROM investor_network
ORDER BY depth, connected_type;
```

### SEC Rule 12g Shareholder Count (Including Beneficial Owners)

```sql
-- Count shareholders including beneficial owners behind entities
WITH RECURSIVE all_owners AS (
    -- Direct shareholders
    SELECT
        s.id AS stakeholder_id,
        s.stakeholder_type,
        s.display_name,
        s.accredited_investor,
        1 AS depth
    FROM stakeholders s
    JOIN securities sec ON sec.stakeholder_id = s.id
    WHERE sec.company_id = $1
      AND sec.security_type IN ('common_stock', 'preferred_stock')
      AND sec.status = 'active'

    UNION

    -- Beneficial owners behind entity stakeholders
    SELECT
        n_owner.node_id,
        'individual',
        n_owner.label,
        (n_owner.properties->>'accredited_investor')::BOOLEAN,
        ao.depth + 1
    FROM all_owners ao
    JOIN graph_edges e ON e.target_node_id = ao.stakeholder_id
    JOIN graph_nodes n_owner ON n_owner.node_id = e.source_node_id
    WHERE ao.stakeholder_type = 'entity'
      AND e.edge_type IN ('beneficial_owner_of', 'lp_in')
      AND e.effective_to IS NULL
      AND n_owner.node_type = 'stakeholder'
      AND ao.depth < 5
)
SELECT
    COUNT(DISTINCT stakeholder_id) AS total_shareholders_of_record,
    COUNT(DISTINCT stakeholder_id) FILTER (WHERE stakeholder_type = 'individual') AS individual_shareholders,
    COUNT(DISTINCT stakeholder_id) FILTER (WHERE accredited_investor = FALSE AND stakeholder_type = 'individual') AS non_accredited_shareholders,
    -- Rule 12g triggers at 2000 total or 500 non-accredited
    COUNT(DISTINCT stakeholder_id) >= 2000 OR
        COUNT(DISTINCT stakeholder_id) FILTER (WHERE accredited_investor = FALSE AND stakeholder_type = 'individual') >= 500
        AS rule_12g_triggered
FROM all_owners;
```

---

## Graph Synchronisation

The graph layer must be kept in sync with the relational layer. This is achieved via PostgreSQL triggers.

```sql
-- Trigger: sync stakeholder changes to graph_nodes
CREATE OR REPLACE FUNCTION sync_stakeholder_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO graph_nodes (node_id, node_type, company_id, label, properties)
        VALUES (
            NEW.id, 'stakeholder', NEW.company_id, NEW.display_name,
            jsonb_build_object(
                'stakeholder_type', NEW.stakeholder_type,
                'relationship', NEW.relationship,
                'country', NEW.country,
                'accredited_investor', NEW.accredited_investor,
                'lei', NEW.lei
            )
        );
    ELSIF TG_OP = 'UPDATE' THEN
        UPDATE graph_nodes SET
            label = NEW.display_name,
            properties = jsonb_build_object(
                'stakeholder_type', NEW.stakeholder_type,
                'relationship', NEW.relationship,
                'country', NEW.country,
                'accredited_investor', NEW.accredited_investor,
                'lei', NEW.lei
            )
        WHERE node_id = NEW.id;
    ELSIF TG_OP = 'DELETE' THEN
        DELETE FROM graph_nodes WHERE node_id = OLD.id;
    END IF;
    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_stakeholder_graph
    AFTER INSERT OR UPDATE OR DELETE ON stakeholders
    FOR EACH ROW EXECUTE FUNCTION sync_stakeholder_to_graph();

-- Trigger: sync security issuances to graph edges
CREATE OR REPLACE FUNCTION sync_security_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        -- Create node for the security
        INSERT INTO graph_nodes (node_id, node_type, company_id, label, properties)
        VALUES (
            NEW.id, 'security', NEW.company_id,
            NEW.security_type || ' #' || LEFT(NEW.id::TEXT, 8),
            jsonb_build_object(
                'security_type', NEW.security_type,
                'quantity', NEW.quantity,
                'status', NEW.status,
                'issue_date', NEW.issue_date
            )
        );

        -- Create ownership edge
        INSERT INTO graph_edges (source_node_id, target_node_id, edge_type, company_id, properties, effective_from)
        VALUES (
            NEW.stakeholder_id, NEW.id,
            CASE NEW.security_type
                WHEN 'common_stock' THEN 'owns_shares'
                WHEN 'preferred_stock' THEN 'owns_shares'
                WHEN 'stock_option' THEN 'holds_options'
                WHEN 'safe' THEN 'holds_safe'
                WHEN 'convertible_note' THEN 'holds_note'
                WHEN 'warrant' THEN 'holds_warrant'
                ELSE 'owns_shares'
            END,
            NEW.company_id,
            jsonb_build_object(
                'security_id', NEW.id,
                'shares', NEW.quantity,
                'acquisition_date', NEW.issue_date,
                'price_per_unit', NEW.price_per_unit
            ),
            NEW.issue_date
        );

        -- Create stock_class edge if applicable
        IF NEW.stock_class_id IS NOT NULL THEN
            INSERT INTO graph_edges (source_node_id, target_node_id, edge_type, company_id, effective_from)
            VALUES (NEW.id, NEW.stock_class_id, 'belongs_to_class', NEW.company_id, NEW.issue_date);
        END IF;

    ELSIF TG_OP = 'UPDATE' THEN
        -- Update node properties
        UPDATE graph_nodes SET
            properties = jsonb_build_object(
                'security_type', NEW.security_type,
                'quantity', NEW.quantity,
                'status', NEW.status,
                'issue_date', NEW.issue_date
            )
        WHERE node_id = NEW.id;

        -- If status changed to cancelled/transferred, set effective_to on ownership edge
        IF NEW.status IN ('cancelled', 'transferred', 'repurchased', 'converted', 'expired')
           AND OLD.status = 'active' THEN
            UPDATE graph_edges SET effective_to = CURRENT_DATE
            WHERE source_node_id = NEW.stakeholder_id
              AND target_node_id = NEW.id
              AND effective_to IS NULL;
        END IF;
    END IF;
    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_security_graph
    AFTER INSERT OR UPDATE ON securities
    FOR EACH ROW EXECUTE FUNCTION sync_security_to_graph();

-- Similar triggers for companies, stock_classes, funding_rounds, etc.
-- (omitted for brevity — follow the same pattern)
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Company / Issuer | 1 | Relational core |
| Stakeholders | 1 | With self-referencing `parent_entity_id` |
| Securities Structure | 3 | Stock classes, stock plans, vesting schedules |
| Securities | 1 | Unified table for all security types |
| Valuations | 1 | Relational |
| Fundraising | 2 | Rounds, investments |
| Transactions | 1 | Audit trail |
| Documents | 1 | Document metadata |
| Users & Access | 2 | Users, company access |
| Graph Layer | 3 | Nodes, edges, edge type catalogue |
| **Total** | **16** | Plus graph sync triggers |

---

## Key Design Decisions

1. **Relational core + graph overlay**: The relational tables remain the transactional source of truth for CRUD operations. The graph layer is a synchronised overlay for relationship-intensive queries. This avoids the transactional limitations of pure graph databases while gaining their query advantages.

2. **Generic property graph tables**: Rather than using Neo4j or a dedicated graph database, the graph is implemented as two PostgreSQL tables (`graph_nodes`, `graph_edges`) with JSONB properties. This keeps the entire system in a single database, simplifies deployment, and leverages PostgreSQL's ACID guarantees.

3. **Temporal edges**: Graph edges have `effective_from` and `effective_to` dates, enabling point-in-time graph queries. "Who owned shares on January 1, 2025?" is a filtered graph traversal rather than a separate historical table.

4. **Trigger-based synchronisation**: PostgreSQL triggers keep the graph layer in sync with the relational tables. This is simpler than application-level dual-write (which risks inconsistency) and ensures the graph is always up to date.

5. **Edge type catalogue as documentation**: The `graph_edge_types` table documents all valid edge types, their source/target node types, and their properties schema. This serves as living documentation and can be used for validation.

6. **Beneficial ownership traversal**: The graph's primary value is enabling recursive ownership chain traversal for SEC Rule 12g compliance, UK PSC register requirements, and EU Anti-Money Laundering beneficial ownership reporting. These queries are natural graph operations but painful recursive CTEs on normalised relational tables.

7. **Waterfall analysis as graph traversal**: The liquidation preference stack is modeled as `senior_to` and `pari_passu_with` edges between stock classes. The waterfall calculation walks this graph from most senior to least senior, allocating exit proceeds at each level. This is more maintainable than hardcoded seniority integers when complex preference structures (pari passu between Series A and B, Series C senior to both) arise.

8. **Conflict-of-interest detection**: The graph layer enables queries that would be prohibitively expensive in pure relational form: "which investors serve on boards of companies that compete with our portfolio company?" requires traversing investor -> board_member_of -> company edges across multiple companies.

9. **Fund/SPV hierarchy modeling**: The `fund_vehicle_of`, `lp_in`, `gp_of` edges model the complex multi-layered structures common in venture capital: LP -> GP -> Fund -> SPV -> Company. This is essential for platforms that serve both companies and their institutional investors.

10. **Apache AGE upgrade path**: The generic graph tables are designed to be replaceable with Apache AGE (a PostgreSQL extension that adds native Cypher query support) when the project matures. The edge/node schema maps directly to AGE's property graph model, making migration straightforward.
