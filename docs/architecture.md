# FabricRescue AI architecture and workflows

This reference describes the proposed application. The diagrams describe responsibilities, business relationships, and expected behavior for the authorized build. See the [README](../README.md) for the approved scope, status, and competition schedule.

[Operations](#use-case-diagram) · [Data](#data-flow-diagram) · [AI pipelines](#ai-model-training-pipeline) · [Planning and recovery](#fabric-defect-to-order-allocation-workflow) · [Access and deployment](#authentication-and-authorization-flow) · [Operation sequences](#operation-sequences)

## Use case diagram

Each use case is grouped by the actor with primary responsibility. The [actor interaction diagram](#actor-interaction-diagram) shows how work crosses those boundaries.

```mermaid
flowchart LR
    Q["Quality Inspector"] --> U1
    P["Production Manager"] --> U2
    O["Factory Owner"] --> U3
    B["Material Buyer / Recycler"] --> U4
    A["Platform Admin"] --> U5

    subgraph Platform["FabricRescue AI"]
        U1(["Inspect rolls and confirm defect maps"])
        U2(["Allocate fabric, approve cuts and route remnants"])
        U3(["Set factory policies and review performance"])
        U4(["Find recovery lots and confirm handoffs"])
        U5(["Manage access and monitor models"])
    end
```

## Actor interaction diagram

```mermaid
flowchart TB
    O["Factory Owner"] -->|Approves policies and procurement| P["Production Manager"]
    P -->|Reports plans, losses and recovery outcomes| O
    Q["Quality Inspector"] -->|Publishes reviewed defects and grades| P
    P -->|Requests verification or reinspection| Q
    P -->|Offers approved lots with permitted details| B["Material Buyer / Recycler"]
    B -->|Requests material and confirms handoff| P
    A["Platform Admin"] -->|Manages onboarding and authorized access| O
    Q -->|Escalates suspected model or access incidents| A
    A -->|Communicates incident and model release status| P
```

## Data flow diagram

Inspectors submit images and measurements. Managers maintain orders and record actual cuts. Owners provide factory policy and activity data. Buyer-facing responses are limited to approved listing fields and the buyer’s own transactions.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 25
    rankSpacing: 35
---
flowchart TB
    Factory["Factory staff"] -->|Operational input and approvals| I["Inspection and planning"]
    I <-->|Images and masks| Media[("Private artifacts")]
    I <-->|Rolls, orders and cuts| Records[("Operational records")]
    I -->|Measured remnants| R["Recovery"]
    R <-->|Listings, requests and receipts| B["Material Buyer / Recycler"]
    R -->|Confirmed outcomes| Records
    Records -->|Scoped events| Report["Forecasts and reporting"]
    Report -->|Factory analytics| O["Factory Owner"]
    Report -->|Scoped audit history| A["Platform Admin"]
```

## Entity relationship diagram

These are conceptual domain relationships. A plan revision belongs to one roll and can reserve multiple regions for multiple orders. A recovery lot groups remnants or measured portions. Any portion can belong to only one active offer or reservation at a time. An open lot can receive multiple requests. Completion is recorded against the accepted quantity and verified destination.

```mermaid
---
config:
  er:
    nodeSpacing: 20
    rankSpacing: 35
    minEntityWidth: 70
---
erDiagram
    USER ||--o{ MEMBERSHIP : holds
    FACTORY ||--o{ MEMBERSHIP : grants
    FACTORY ||--o{ ROLL : owns
    FACTORY ||--o{ ORDER : plans
    ROLL ||--o{ INSPECTION : undergoes
    INSPECTION ||--o{ FINDING : records
    INSPECTION ||--o{ MODEL_RUN : may_use
    ROLL ||--o{ PLAN_REVISION : has
    PLAN_REVISION ||--o{ RESERVATION : proposes
    ORDER ||--o{ RESERVATION : receives
    ROLL ||--o{ REMNANT : yields
    PLAN_REVISION |o--o{ REMNANT : may_produce
    FACTORY ||--o{ RECOVERY_LOT : publishes
    RECOVERY_LOT |o--|{ REMNANT : groups
    RECOVERY_LOT ||--o{ TRANSACTION : receives
    USER ||--o{ TRANSACTION : requests
    FACTORY ||--o{ AUDIT_EVENT : records
    USER |o--o{ AUDIT_EVENT : may_trigger
```

## AI model training pipeline

Train and select models only in the authorized period. Factory data, dataset versions, and test groups would be tracked across experiments. Operational forecasting uses chronological splits and proceeds only when suitable history exists.

```mermaid
flowchart TB
    A["Versioned public datasets and permitted factory inputs"] --> B["Review licenses, labels and capture metadata"]
    B --> C["Normalize classes and group related samples"]
    C --> D["Freeze training, validation and held-out test sets"]
    D --> E["Fit baselines and candidate models"]
    E --> F["Calibrate and select on validation data"]
    F --> G["Evaluate once on held-out groups"]
    G --> H{"Pilot acceptance gates met?"}
    H -->|Yes| I["Record provenance and approve artifact"]
    H -->|No| J["Report gaps and revise data or approach"]
```

## AI inference pipeline

The roll twin records the model release, review status, and verified coverage. Low-confidence findings, unfamiliar appearances, and inputs with inadequate quality would be routed to manual review.

```mermaid
flowchart TB
    A["Authorized inspection upload"] --> B{"Valid and usable image?"}
    B -->|No| C["Request a new image or manual inspection"]
    B -->|Yes| D["Prepare image and run versioned vision models"]
    D --> E["Produce known-defect scores, masks and anomaly flags"]
    E --> F{"Physical scale and roll location verified?"}
    F -->|Yes| G["Project results to the roll coordinate frame"]
    F -->|No| H["Keep image-space findings and flag missing geometry"]
    G --> I["Inspector reviews findings and proposed grade"]
    H --> I
    I --> J["Publish confirmed evidence and record uncertainty"]
```

## Fabric defect-to-order allocation workflow

Order tolerance is a hard constraint. Unknown or uninspected areas stay on hold unless an authorized reviewer establishes that the proposed use is compatible with policy.

```mermaid
flowchart TB
    A["Load a reviewed roll revision and eligible orders"] --> B["Apply exclusions and subtract active reservations"]
    B --> C["Filter orders by specifications and available dimensions"]
    C --> D{"Compatible order and region pairs?"}
    D -->|No| H["Refer for recovery or further inspection"]
    D -->|Yes| E["Compare combinations by fulfilment, yield and risk"]
    E --> F["Check candidate cutting feasibility"]
    F --> G{"Manager approves a feasible revision?"}
    G -->|No| J["Revise inputs, hold or route for recovery"]
    G -->|Yes| I["Recheck current availability and reserve atomically"]
    I --> K{"Inputs still current?"}
    K -->|No| A
    K -->|Yes| L["Publish allocation and its evidence"]
```

## Cutting optimization workflow

The planner would evaluate a bounded set of placements under a time limit. It would check discrete candidates against measured polygons before presenting a layout to production staff.

```mermaid
flowchart TB
    A["Load measured roll, reviewed masks and pattern pieces"] --> B["Apply grain, rotation, clearance and order rules"]
    B --> C["Generate candidate placements in eligible regions"]
    C --> D["Select a feasible set under a solver time budget"]
    D --> E{"Layout passes geometry validation?"}
    E -->|No| F["Try another candidate or refer for manual planning"]
    E -->|Yes| G["Show utilization, risk and unassigned regions"]
    G --> H{"Manager approves the layout?"}
    H -->|No| I["Keep the plan as a draft for revision"]
    H -->|Yes| J["Confirm or revalidate the associated reservations"]
    J --> K["Operator executes cut and manager records actuals"]
    K --> L["Reconcile consumed fabric and measured remnants"]
```

## Material recovery workflow

Recovered value and diversion are based on confirmed outcomes. An expired request releases reserved stock. An unverified destination remains pending in impact reports.

```mermaid
flowchart TB
    A["Measure remaining fabric and link it to the roll"] --> B["Classify condition, composition and contamination"]
    B --> C{"Eligible and usable internally?"}
    C -->|Yes| D["Manager approves internal reuse and records actual use"]
    C -->|No| E{"Eligible for external recovery?"}
    E -->|Yes| F["Approve listing and rank matching buyers or recyclers"]
    F --> G["Review request, reserve quantity and confirm handoff"]
    G --> H{"Destination verified?"}
    H -->|Yes| K["Record final route, weight, value and evidence"]
    H -->|Pending| J["Keep open until confirmed, cancelled or expired"]
    J -->|Released| E
    D --> K
    E -->|No| I["Hold or document approved disposal"]
    I -->|Disposition confirmed| K
```

## Authentication and authorization flow

The API is the authorization boundary. Next.js provides the web session interface and forwards requests through the same-origin proxy. Tenant membership, role, and access to the specific record would be evaluated again for each request.

```mermaid
flowchart TB
    A["User signs in through the web app"] --> B{"Identity verified?"}
    B -->|No| C["Reject sign-in with a generic response"]
    B -->|Yes| D["Issue secure, short-lived session cookie"]
    D --> E["Browser sends scoped application request"]
    E --> F{"Session valid and request checks pass?"}
    F -->|No| G["Reject request or require sign-in"]
    F -->|Yes| H{"Role, tenant and record access allowed?"}
    H -->|No| I["Deny and log security-relevant decision"]
    H -->|Yes| J["Execute scoped action"]
    J --> K["Return allowed data and audit sensitive changes"]
```

## Deployment architecture

Round 1 would host a static Next.js preview with sample data on Vercel. The diagram shows the later deployment. The queue and private artifact storage are proposed components. Their specific services will be selected during the authorized build.

```mermaid
flowchart TB
    Browser["Browser"] -->|HTTPS| Web

    subgraph Vercel["Vercel"]
        Web["Next.js web app and same-origin proxy"]
    end

    subgraph Render["Render application environment"]
        API["FastAPI web service"]
        Jobs["Job queue"]
        Worker["Background worker"]
        DB[("Managed PostgreSQL")]
        API --> Jobs
        Jobs --> Worker
        API --> DB
        Worker --> DB
    end

    Web -->|HTTPS upstream| API
    API --> Files[("Private artifact storage")]
    Worker --> Files
```

## Operation sequences

The following sequences show the proposed success path and the main review or consistency check for each operation.

### Inspect and confirm a fabric roll

```mermaid
---
config:
  sequence:
    wrap: true
    actorMargin: 32
---
sequenceDiagram
    actor Inspector as Quality Inspector
    participant API as Application API
    participant Worker as Inspection job
    participant Twin as Roll evidence

    Inspector->>API: Submit an authorized image and roll position
    API->>Worker: Queue inspection against the roll revision
    API-->>Inspector: Return job reference
    Worker->>Twin: Save draft findings with model and input versions
    Inspector->>API: Open draft and review flagged regions
    alt Evidence is insufficient
        API-->>Inspector: Keep draft pending for manual verification
    else Inspector confirms evidence
        Inspector->>API: Submit corrections and confirmed grade
        API->>Twin: Publish reviewed evidence and update coverage
        API-->>Inspector: Return the updated roll revision
    end
```

### Allocate regions to production orders

```mermaid
---
config:
  sequence:
    wrap: true
    actorMargin: 32
---
sequenceDiagram
    actor Manager as Production Manager
    participant API as Application API
    participant Planner as Planning job
    participant Stock as Roll inventory

    Manager->>API: Request candidates for a reviewed roll
    API->>Planner: Submit order constraints and input revisions
    Planner->>Stock: Read eligible regions and current reservations
    Stock-->>Planner: Return the inventory snapshot
    Planner-->>API: Return feasible choices with explanations
    API-->>Manager: Show options or why no plan is feasible
    Manager->>API: Approve selected plan revision
    API->>Stock: Validate and reserve in one transaction
    alt Inputs changed or regions overlap
        Stock-->>API: Report conflict
        API-->>Manager: Request a new plan from current data
    else Reservation succeeds
        Stock-->>API: Confirm reservations and audit entry
        API-->>Manager: Show approved allocation
    end
```

### Approve a cut and reconcile actuals

```mermaid
---
config:
  sequence:
    wrap: true
    actorMargin: 32
---
sequenceDiagram
    actor Manager as Production Manager
    participant API as Application API
    participant Cutter as Cutting planner
    participant Stock as Roll inventory

    Manager->>API: Request a layout for candidate or reserved regions
    API->>Cutter: Supply current geometry and order constraints
    Cutter-->>API: Return a validated layout or infeasibility reason
    API-->>Manager: Show layout, exceptions and utilization
    Manager->>API: Approve the layout for execution
    API->>Stock: Revalidate and record the authorized layout
    Note over Manager: Fabric cutting follows factory procedures outside the application
    Manager->>API: Submit actual cuts and measured remnants
    API->>Stock: Reconcile consumed fabric, reservations and remnants
    API-->>Manager: Return reconciled inventory and recovery candidates
```

### Recover material through a buyer or recycler

```mermaid
---
config:
  sequence:
    wrap: true
    actorMargin: 32
---
sequenceDiagram
    actor Manager as Production Manager
    participant API as Application API
    actor Buyer as Material Buyer or Recycler
    participant Ledger as Recovery records

    Manager->>API: Publish approved lot and terms
    API->>Ledger: Record listing with traceable origin
    Buyer->>API: Request a listed quantity
    API-->>Manager: Present scoped request for approval
    Manager->>API: Accept request
    API->>Ledger: Reserve quantity if still available
    API-->>Buyer: Confirm accepted quantity
    Buyer->>API: Submit receipt and intended or actual destination
    Manager->>API: Verify handoff evidence
    alt Evidence verified
        API->>Ledger: Record final quantity, value and verified route
    else Evidence pending
        API->>Ledger: Keep outcome pending for follow-up
    end
```
