# FabricRescue AI

FabricRescue AI is a proposed software platform for Bangladesh’s ready-made garment industry. It helps factories decide how to use a fabric roll after defects are found. The platform would turn inspection images into a reviewed defect map, check which orders can use the remaining fabric, propose cutting layouts, and trace remnants through reuse, resale, or recycling.

**Project initiated:** November 28, 2026 (Bangladesh time) · **Domain:** Industry & Enterprise Automation · **Status:** Documentation only

[Scope](#approved-product-scope) · [System design](#system-architecture) · [Datasets and evaluation](#datasets-and-evaluation) · [Setup](#installation-and-setup) · [Competition](#aethermind-2026-alignment) · [SDG targets](#sdg-target-alignment)

## Bangladesh-specific problem

In a garment factory, a defect found during roll inspection can affect whether the roll meets a buyer’s requirements, where pattern pieces can be placed, and how much fabric will be left over. When inspection, order planning, and remnant records are maintained separately, deciding whether to use a roll, reassign part of it, or recover it requires staff to reconcile those records. Bangladesh also has an established trade in post-industrial textile waste, locally called *jhut*. A UNIDO-supported industry report describes uneven traceability and documentation across that supply chain. For a pilot, the project would test these operational problems with quality teams, production planners, and recovery partners using their existing workflows. [Bangladesh circular textile transition report](https://www.switchtocircular.eu/sites/default/files/publications/18-Feb-2025_Switch2CE_Policy-Report_Bangladesh-Circular-Textile-Transition.pdf) · [Global Fashion Agenda Bangladesh pilot](https://globalfashionagenda.org/news-article/transforming-post-industrial-textile-waste-in-bangladesh/)

## Proposed solution and core innovation

The **Uncertainty-Aware Multi-Order Material Recovery Engine** would carry evidence from inspection through cutting and recovery. It would combine custom-trained vision models with constrained optimization, factory-defined quality rules, and human approval. The input is imagery from devices the factory already uses, approved existing inspection exports, or manually recorded defect coordinates and measurements. The product requires no additional cameras, sensors, cutters, or other hardware.

- Build a digital fabric twin from roll measurements and reviewed defects anchored to physical coordinates. Mark unobserved areas as uninspected. Photographs without a verified scale and location can support inspection review. Metric cutting plans require those measurements or manual verification.
- Apply material, shade, dimensional, grain, order tolerance, and quality requirements before ranking any allocation. When evidence is uncertain, propose a conservative exclusion zone or request reinspection. Enforce buyer specifications and block approval while applicable quality checks remain unresolved.
- Reserve fit-for-purpose regions across compatible orders, verify cutting geometry, and carry approved leftovers into recovery. Compare feasible plans by order coverage, fabric utilization, remnant value, and risk. Record the evidence, policy versions, and human decisions behind each change.

## Existing solutions and research gap

| Existing approach | Established capability and relevance |
| --- | --- |
| Industrial fabric inspection | Uster documents automated inspection, roll mapping, and optimization for removing poor-quality sections. [Uster fabric inspection brochure](https://www.uster.com/fileadmin/user_upload/Downloads/1_Products/1.4_Fabric_Inspection/EVS_Fabriq_Shade/Uster_Fabric_Inspection_brochure_web_en_23.pdf) |
| Apparel patternmaking and nesting | Lectra documents patternmaking, marker making, and automated cutting in use at Bangladesh’s Urmi Group. [Lectra case study](https://www.lectra.com/sites/default/files/2021-12/customer-story-urmi-en_0.pdf) |
| Waste traceability and recovery networks | Reverse Resources connects manufacturers, handlers, brands, and recyclers. The Circular Fashion Partnership supports segregation, traceability, and textile-to-textile recycling. [Reverse Resources](https://www.reverseresources.net/) · [Circular Fashion Partnership](https://globalfashionagenda.org/circular-fashion-partnership/) |
| Fabric defect research | Public datasets support defect detection and segmentation experiments in Bangladeshi textile settings. The approved datasets cover image tasks. Order fit, cutting feasibility, and recovered value require operational data. [Dataset inventory](#verified-public-datasets) |

The research question is whether combining reviewed defect geometry, uncertainty checks, multi-order planning, and remnant traceability improves outcomes over a manual or single-order baseline using the same data and production constraints. This is a proposed integration and evaluation, with results pending a pilot.

## Approved product scope

### 24 intelligent features

All 24 features are planned. Feature numbers are used throughout this document to map workspaces, data needs, and SDG evidence.

| # | Feature | Proposed behavior |
| --- | --- | --- |
| **Fabric Intelligence** | | |
| 1 | AI Fabric Defect Detection | Locate and classify known defects in uploaded images and present findings for review. |
| 2 | Pixel-Level Defect Segmentation | Delineate defect boundaries and project reviewed masks into roll coordinates when measurements are available. |
| 3 | Unknown Defect Discovery | Flag unusual regions for inspector review and curate confirmed novel cases for later labeling. |
| 4 | AI Fabric Quality Grading | Suggest grades from reviewed defects, inspected extent, and factory- or buyer-approved grading rules. |
| 5 | Digital Fabric Twin | Record dimensions, inspected coverage, defects, reservations, cutting outcomes, and remnants for a roll. |
| 6 | AI Defect Root Cause Analysis | Rank plausible causes from repeated defect patterns and linked process records. Quality staff investigate and confirm causes. |
| **Production Optimization** | | |
| 7 | Defect-Aware Cutting Optimization | Propose feasible pattern placements within measured roll bounds and verified usable regions. |
| 8 | AI Alternative Order Matching | Recommend compatible substitute orders using material, shade, size, quality, and deadline constraints. |
| 9 | Multi-Order Fabric Allocation | Allocate eligible regions across orders and prevent overlapping reservations. |
| 10 | Intelligent Remnant Matching | Match measured remnants to internal orders or assemblies that can use them. |
| 11 | AI Recovery Route Selection | Rank reuse, resale, recycling, or documented disposal routes using eligibility, value, and partner constraints. |
| 12 | What-if Production Simulator | Compare alternative order mixes, tolerances, and recovery scenarios without changing live reservations. |
| **Predictive Manufacturing** | | |
| 13 | Fabric Waste Forecasting | Estimate likely waste over a planning horizon with uncertainty intervals. |
| 14 | Defect Hotspot Prediction | Flag roll zones, processes, or incoming lots with elevated risk when coverage and history support the estimate. |
| 15 | Supplier Quality Intelligence | Compare supplier lots using normalized defect rates, sample sizes, and quality trends. |
| 16 | Production Loss Forecasting | Estimate material loss, rework exposure, and likely cost using observed production outcomes. |
| 17 | AI Procurement Optimizer | Compare buying options under demand, cost, lead-time, and supplier-quality constraints. |
| 18 | Real-Time Quality Alerts | Notify authorized staff when incoming inspection events indicate a threshold breach or an unusual pattern. |
| **Circular Economy and Sustainability** | | |
| 19 | Intelligent Waste Classification | Suggest a recovery category using composition, dimensions, condition, and contamination records. |
| 20 | AI Buyer–Material Matching | Rank published lots against verified buyer or recycler intake requirements. |
| 21 | Recovered Material Price Prediction | Estimate a BDT price range from comparable transactions when enough observations exist. |
| 22 | Carbon Footprint Estimation | Estimate scenario-level emissions using documented activity data, boundaries, and versioned factors. |
| 23 | Water and Resource Impact Analytics | Report measured resource intensity where factory records exist and label estimates with their assumptions. |
| 24 | SDG Impact Intelligence | Map factory-level evidence and reporting periods to the eight approved targets. |

### Five actors and permissions

| Actor | Responsibilities and planned access | Main intelligent features |
| --- | --- | --- |
| Quality Inspector | Submit images and measurements for assigned factory rolls, correct defect maps, confirm grades, and investigate alerts. | 1–6, 14, 18 |
| Production Manager | Manage inventory and orders for the factory, compare scenarios, approve or reject allocations and cutting plans, record actual cuts, and approve remnant disposition and listings. | 5, 7–14, 16–19 |
| Factory Owner | Review factory-wide operations, compare suppliers, approve procurement or commercial policies, and view financial and resource reports. | 13, 15–17, 21–24 |
| Material Buyer / Recycler | Maintain intake requirements, view approved listings, request lots, and confirm receipt and disposition for its own transactions. | 19–21 |
| Platform Admin | Manage platform access and factory onboarding, monitor model releases and incidents, and review authorized audit records. Access to private factory data requires an explicit, audited grant. | Model monitoring for 1–4 and predictive services |

Inspectors publish reviewed roll evidence for production managers. Managers use factory policies set by owners and may return unclear cases for reinspection. Buyers or recyclers receive approved lot details and confirm handoff outcomes. Platform admins manage access and address flagged incidents. See the [use case diagram](docs/architecture.md#use-case-diagram) and [actor interaction diagram](docs/architecture.md#actor-interaction-diagram).

### 35 proposed frontend pages

| Workspace | Count | Approved pages |
| --- | ---: | --- |
| Public Website | 6 | Landing, Features, About, Pricing, Login, Registration |
| Quality Inspector | 5 | Dashboard, AI Scanner, Inspection History, Digital Fabric Twin, Quality Report |
| Production Manager | 7 | Dashboard, Inventory, Orders, Order Matching, Cutting Lab, Recovery Center, Simulation Lab |
| Factory Owner | 6 | Dashboard, Waste Forecast, Supplier Intelligence, Financial Analytics, SDG Dashboard, Reports |
| Material Buyer | 5 | Dashboard, Marketplace, AI Recommendations, Material Details, Transactions |
| Platform Admin | 6 | Dashboard, Users, Factories, AI Model Monitoring, Audit Logs, Settings |
| **Total** | **35** | |

## System architecture

The proposed application has a browser-based frontend, a modular API, and background jobs for model inference, optimization, and forecast generation. Authorized factory staff retain approval over material decisions. The data layer stores transactional records separately from image and model artifacts.

```mermaid
flowchart TB
    Staff["Factory staff"] --> Web["Next.js workspaces"]
    Buyer["Material buyer or recycler"] --> Web
    Admin["Platform admin"] --> Web
    Web --> API["FastAPI application"]
    API --> DB[("PostgreSQL operational records")]
    API --> Files[("Private image and artifact storage")]
    API --> Jobs["Background job queue"]
    Jobs --> Worker["Vision, planning and analytics workers"]
    Worker --> DB
    Worker --> Files
```

### End-to-end workflow

```mermaid
flowchart TB
    A["Register roll and submit inspection evidence"] --> B["Detect or manually mark defects"]
    B --> C{"Inspection confirmed?"}
    C -->|Needs review| A
    C -->|Yes| D["Update digital fabric twin"]
    D --> E["Evaluate original and alternative orders"]
    E --> F{"Feasible, approved cut plan?"}
    F -->|Yes| G["Reserve fabric and record actual cuts"]
    F -->|No| H["Hold for reinspection or assess recovery"]
    G --> I["Measure and classify leftovers"]
    H -->|Approved for recovery| I
    H -->|Needs more evidence| A
    I --> J["Reuse internally or confirm external disposition"]
    J --> K["Reconcile inventory, value and impact evidence"]
```

The [architecture reference](docs/architecture.md) includes the use case, actor interaction, data flow, conceptual entity relationships, training and inference pipelines, order allocation, cutting, recovery, access control, deployment, and operational sequence diagrams.

### Frontend architecture

Next.js, TypeScript, and Tailwind CSS would provide shared navigation and components across the public site and role workspaces. The inspector’s roll view would distinguish inspected, excluded, unverified, reserved, and available areas. Planning pages would present the source roll revision, constraints, and reason for each recommendation. Dashboards would distinguish measured values, estimates, and missing evidence. The Round 1 mockup would use labeled example data and simulated navigation. In the later application, the API would enforce access for every operation.

### Backend architecture

FastAPI would group operations into inspection and inventory, production planning, recovery, reporting, and administration. Background workers would run compute-heavy jobs against a specific revision of their inputs. An approval would recheck role, roll revision, and available inventory before recording reservations and their audit events together. Retried jobs would reuse the same job identity, and interrupted jobs could be retried without duplicating reservations or handoffs.

### Database design

The [conceptual entity relationship diagram](docs/architecture.md#entity-relationship-diagram) describes business relationships. Proposed records cover factory memberships, rolls and inspection evidence, orders and plan revisions, reservations, remnants, recovery transactions, model runs, and audit events. PostgreSQL would hold structured operational data and artifact references. Private storage would hold images, masks, and model files. Each roll has a stable coordinate frame and explicit units. Material totals retain whether they were measured or derived. Model, factor, and policy versions accompany the decisions that used them.

### API architecture

The planned JSON API would be versioned and described in OpenAPI when implemented. State-changing operations would validate permissions, enforce state transitions, and account for retries and stale records. Long-running requests would return a job reference for status and results. Uploads and downloads would use bounded, short-lived access to private artifacts.

| Domain | Proposed operations |
| --- | --- |
| Identity and tenancy | Establish or revoke a session, resolve factory membership and role, manage invitations. |
| Inspection and inventory | Register rolls, initiate uploads, submit inspections, review findings, retrieve the current roll evidence. |
| Planning | Manage orders, start allocation or simulation runs, review layouts, approve a revision, record cuts. |
| Material recovery | Record and classify remnants, publish approved lots, request material, confirm handoff and destination. |
| Reporting and administration | Retrieve scoped forecasts, impact evidence and reports, inspect jobs, manage model releases, review audit events. |

## AI and ML architecture

| Component | Proposed approach and evidence gate |
| --- | --- |
| Known defects and masks (1–2) | Fine-tune a YOLO detector and compare SegFormer or U-Net for segmentation. Use OpenCV for image preparation and coordinate transforms. Keep the image-space prediction when the roll mapping is unverified. |
| Novel defects, grading, and causes (3–6) | Evaluate PatchCore against verified normal fabric. Combine calibrated scores, inspector-reviewed masks, and factory grading rules. Use process and lot records to propose root-cause hypotheses and route them for confirmation. |
| Planning and recovery (7–12, 17, 19–20) | Use Google OR-Tools to select among feasible allocation or placement candidates and Shapely to check polygon containment and collisions. Compare simple rules with learned ranking when outcome labels are available. Keep material and safety requirements as hard constraints. |
| Forecasts and alerts (13–18, 21) | Compare seasonal, historical, or rule-based baselines against Scikit-learn, XGBoost, or LightGBM models where data volume supports them. Report uncertainty and withhold model-based recommendations when inputs are insufficient. |
| Impact reporting (22–24) | Apply versioned resource or emission factors to activity records, preserve their provenance, and report measured, estimated, and unavailable figures explicitly. |

### Datasets and evaluation

#### Verified public datasets

These versioned records are candidate inputs. Each publisher lists CC BY 4.0. Preserve dataset attribution, link the license, and document any changes when sharing adapted annotations. Check annotation integrity, class mappings, duplicate images, and the terms of any pretrained checkpoint before use. [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/)

| Dataset | Published contents and annotation coverage | Intended use and limits | License and source |
| --- | --- | --- | --- |
| BDFD9 v3 | 1,088 knit and woven images from four Bangladeshi factories. Nine defect classes and 1,388 annotated instances with separate YOLO bounding-box and polygon labels. | Local detection and segmentation baseline. Most classes originate in a single factory and factory, session, and device are confounded. The published split groups near-duplicates. Cross-factory generalization requires additional validation. | CC BY 4.0. [BDFD9 v3](https://data.mendeley.com/datasets/z49cc7zvfc/3) |
| FabriD v2 | Four defect categories and a defect-free category. The publisher describes boxes, polygons, masks, and image-level labels. It reports 2,407 images, while the published category counts total 2,411. | Candidate segmentation and robustness benchmark. Reconcile file counts, class labels, and the availability of each annotation type from the archive before use. | CC BY 4.0. [FabriD v2](https://data.mendeley.com/datasets/vncdwps24r/2) |
| Fabric Anomaly Recognition v1 | 2,157 Bangladeshi factory images of holes, broken ends, and oil stains. Expert-annotated bounding boxes and numeric class IDs. | Detection and external testing for compatible classes. Plan segmentation and one-class anomaly training with sources that provide mask labels or verified normal examples. | CC BY 4.0. [Fabric Anomaly Recognition v1](https://data.mendeley.com/datasets/h2ytgy2pmb/1) |

#### Additional factory and partner data needed

| Needed evidence | Planned use |
| --- | --- |
| Roll and lot IDs, capture position and physical scale, inspected extent, normal samples, defect severity, and inspector-agreed grades | Digital twin geometry, grading, novel defect discovery, and hotspot validation (2–5, 14, 18). |
| Supplier and batch records, production runs, machine or process logs, confirmed incident causes, timestamps, and quality outcomes | Root-cause hypotheses, supplier comparisons, forecasts, alerts, and procurement decisions (6, 13–18). |
| Order tolerances, approved pattern pieces, grain rules, stock balances, actual cut records, and quantities, cost, and lead times | Allocation, geometry validation, simulation, and material loss backtesting (7–12, 16–17). |
| Measured remnant mass and dimensions, fibre composition, contamination status, partner acceptance criteria, verified prices, and receipts | Recovery classification and routing, matching, price ranges, and material traceability (10–11, 19–21). |
| Production output, energy or activity records, water-withdrawal and effluent records, factor sources, and verified final destinations | Resource, carbon, and SDG reporting (22–24). |

#### Training and evaluation plan

1. Record dataset versions, usage permissions, class mappings, and capture metadata. Review annotations with factory staff, and preserve conflicting or uncertain labels for adjudication. Keep overlapping crops and near-duplicates in the same group.
2. Split image data by roll, lot, session, or factory where available. Reserve a factory holdout where label coverage permits and report unsupported class/site combinations. Keep an independent test set. Fit preprocessing and thresholds on training and validation data, and apply augmentation only to training copies.
3. Compare vision baselines and calibrate thresholds on validation data. Report per-class recall and precision, detection mAP at IoU 0.50–0.95, segmentation IoU or Dice, anomaly precision–recall, and the trade-off between review rate and missed defect rate. Break down errors by fabric, class, defect size, lighting, and site where samples permit.
4. Backtest forecasts chronologically with naïve baselines, using MAE and interval coverage. Evaluate buyer and order ranking against confirmed outcomes and rule-based ranking with top-k recall or precision where labels support it. Assess root-cause suggestions against investigated incidents, tracking unconfirmed cases explicitly.
5. Compare reviewed plans with manual and single-order baselines on identical orders and rolls. Measure feasible order fulfilment, usable fabric yield, violations, solver time, and verified reuse or recovery by mass. Audit contradictory counts and record timeouts and human overrides.
6. Version the chosen weights, data lineage, preprocessing, thresholds, and evaluation record before any pilot release. Agree on acceptance gates with factory staff and monitor false negatives, model failures, and changes in input distribution. Model benchmarks and factory outcomes are pending.

See the [training pipeline](docs/architecture.md#ai-model-training-pipeline) and [inference pipeline](docs/architecture.md#ai-inference-pipeline).

## Technology stack

| Layer | Approved proposed technologies |
| --- | --- |
| Frontend | Next.js, TypeScript, Tailwind CSS. [Next.js](https://nextjs.org/docs) · [TypeScript](https://www.typescriptlang.org/docs/) · [Tailwind CSS](https://tailwindcss.com/docs/installation/framework-guides/nextjs) |
| Backend and database | FastAPI and PostgreSQL. [FastAPI documentation](https://fastapi.tiangolo.com/) · [PostgreSQL documentation](https://www.postgresql.org/docs/) |
| Machine learning | [PyTorch](https://docs.pytorch.org/docs/stable/index.html) · [Scikit-learn](https://scikit-learn.org/stable/) · [XGBoost](https://xgboost.readthedocs.io/en/stable/) · [LightGBM](https://lightgbm.readthedocs.io/en/stable/) |
| Computer vision | Specific implementations and pretrained weights will be selected after a license review. [YOLO reference](https://docs.ultralytics.com/) · [SegFormer](https://arxiv.org/abs/2105.15203) · [U-Net](https://arxiv.org/abs/1505.04597) · [PatchCore](https://github.com/amazon-science/patchcore-inspection) · [OpenCV](https://docs.opencv.org/) |
| Optimization | Google OR-Tools, Shapely. [OR-Tools CP-SAT guide](https://developers.google.com/optimization/cp/cp_solver) · [Shapely documentation](https://shapely.readthedocs.io/en/stable/) |
| Hosting | Vercel for the frontend, Render for the API and planned worker and database services. [Next.js on Vercel](https://vercel.com/docs/frameworks/full-stack/nextjs) · [FastAPI on Render](https://render.com/docs/deploy-fastapi) |

## Repository structure

```text
FabricRescue-AI/
├── README.md
├── LICENSE
└── docs/
    └── architecture.md
```

## Installation and setup

Install Git to obtain a local copy. Open `README.md` and `docs/architecture.md` in a Markdown viewer. GitHub renders the fenced Mermaid diagrams directly. This documentation release has no application dependencies, startup commands, or environment variables. Future setup instructions will be published alongside the runnable components. [GitHub Mermaid guide](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

```sh
git clone --branch main --single-branch https://github.com/meherabmehu/FabricRescue-AI.git
cd FabricRescue-AI
```

### Environment variable configuration

Candidate settings for the later build. Deployment-specific credentials would be stored in hosting secret stores, with placeholders recorded in a future environment template.

| Proposed setting | Scope and purpose |
| --- | --- |
| `API_BASE_URL` | Server-side Next.js setting for the FastAPI origin. |
| `APP_ORIGIN` | API setting for the trusted web origin used in request validation. |
| `DATABASE_URL` | API and worker secret for the PostgreSQL connection. |
| `SESSION_SECRET` | API secret for session integrity. |
| `ARTIFACT_BUCKET` | API and worker setting for the environment’s private artifact location. Storage credentials would be separate secrets. |
| `MODEL_RELEASE_ID` | Worker setting for the evaluated model release to load. |

## Deployment strategy

The Round 1 plan is a public, static frontend preview with example data. During the authorized build, Vercel would host the web app. A Next.js server-side proxy would present a same-origin browser interface to the Render-hosted FastAPI service. Isolated workers would run longer jobs and use private artifact storage. PostgreSQL would be accessible only to authorized Render services. Preview and pilot environments would use separate secrets and data. Planned release gates include authorization checks, health checks, migration and backup rehearsal, and verification from browser through worker result. A failed model rollout would revert to the previous evaluated artifact. [Deployment diagram](docs/architecture.md#deployment-architecture)

## Security and access control

- Apply role, factory membership, and record-level checks at the API for every operation. Expose only approved listing fields to external buyers. Require an explicit, logged grant for support access to private factory records.
- Use HTTPS, short-lived revocable sessions with secure `HttpOnly` cookies, protection against cross-site request forgery, and rate limits for login, uploads, and job creation.
- Validate file type, size, dimensions, and decode limits. Store factory media privately and constrain signed artifact access by scope and expiry. Enforce retention and deletion agreements for factory images and exports.
- Log approvals, overrides, reservation conflicts, access grants, and recovery confirmations. Use separate credentials with minimal permissions for application, worker, and release operations. Redact sensitive metadata from shared diagnostics.

See the [authentication and authorization flow](docs/architecture.md#authentication-and-authorization-flow).

## Testing strategy

| Level | Planned checks |
| --- | --- |
| Unit and geometry | Coordinate conversion, tolerance and grade rules, containment, collisions, unit conversions, material balance, and impact calculations. |
| Integration and concurrency | Tenant isolation, permission revocation, upload handling, job retry and recovery, stale roll revisions, concurrent reservations, and duplicate handoffs. |
| End to end | Inspect and correct a roll, allocate to an alternate order, approve and record a cut, recover a remnant, and trace resulting reports to the source events. Include permission-denied and no-feasible-plan cases. |
| Model and optimization | Dataset split checks, calibration and drift checks, hand-calculated layout fixtures, comparisons against baselines, and measurements of latency and review rate. |
| Usability and pilot | Keyboard and screen-reader journeys, small-screen review, interrupted connectivity, and operator sign-off on defect review and cutting output. |

## Business model

The proposed customer is a Bangladeshi garment factory that already conducts roll inspection and owns its cutting decisions. A paid pilot would compare approved material utilization, remnant recovery, and staff time against a baseline using comparable production runs. The primary revenue hypothesis is a factory subscription priced by site and inspection or planning volume. Paid onboarding and reporting services, and a fee on confirmed external material transactions, are secondary hypotheses. Pricing, willingness to pay, and transaction terms remain to be validated.

Pilot economics would track BDT value from confirmed material recovery and measured purchasing or rework savings, then deduct incremental staff, sorting, transport, and software costs. The platform’s margin model would track hosting and inference costs, onboarding time, and ongoing support per factory. Track recovery to the confirmed destination before counting a lot as diverted.

## SDG target alignment

The eight approved targets are mapped to factory-level measures. Track a comparable baseline and defined measurement period. Factory measures support the assessment of a proposed contribution. The UN defines the official indicators, including national measures that need wider evidence. [UN 2030 Agenda and official targets](https://sdgs.un.org/2030agenda)

| Priority | Target | Aligned features | Project measure and evidence required |
| --- | --- | --- | --- |
| Primary | **9.4** Resource-efficient and cleaner industry | 5, 7, 9, 22 | Fabric input and estimated kg CO₂e per accepted unit. Use comparable runs, measured material and output, a documented emissions boundary, and versioned factors. |
| Primary | **12.2** Efficient use of natural resources | 7, 9, 10, 17 | Fabric input per accepted unit and usable area utilized. Use approved marker geometry, actual inputs, and accepted output records. |
| Primary | **12.5** Waste prevention, reduction, recycling, and reuse | 10, 11, 19, 20 | Kilograms prevented, reused, or recycled, recorded in distinct categories. Use a like-for-like waste baseline, measured weights, and confirmed custody or end-use records. |
| Supporting | **8.2** Productivity through technology and innovation | 1, 4, 7, 12, 18 | Inspection and planning time per accepted lot, or accepted output per labor-hour. Use timestamped tasks, comparable order complexity, and output records. |
| Supporting | **8.4** Resource efficiency in consumption and production | 9, 13, 17, 23 | Fabric and water intensity per accepted unit. Use procurement and consumption records, resource readings, and matched production periods. |
| Supporting | **13.2** Climate measures in policies and planning | 22, 24 | Factory plans or approved decisions that use the emissions estimate. Retain assumptions, sign-offs, and evidence of policy use before attributing a wider contribution. |
| Supporting | **6.4** Water-use efficiency and sustainable withdrawals | 17, 23 | Freshwater withdrawals per kilogram of comparable output where available. Use metered data or documented factory records and specify the process boundary. |
| Supporting | **6.3** Water quality, treatment, recycling, and safe reuse | 11, 23, 24 | Verified wastewater treated or reused and relevant effluent quality readings where available. Use treatment logs, lab records, and discharge or reuse evidence. |

## Aethermind 2026 alignment

The repository was created on November 28, 2026. GitHub reports `2026-11-28T17:20:55Z`, which falls on November 28 in Bangladesh. The schedule below uses Bangladesh time. [GitHub repository metadata](https://api.github.com/repos/meherabmehu/FabricRescue-AI) · [Official Aethermind 2026 rulebook](https://media.aethermind.bracucc.org/Aethermind%202026%20Official%20Rulebook.pdf)

| Rulebook reference | Project alignment |
| --- | --- |
| §2.5, p. 6 | The Industry and Enterprise Automation track identifies slow garment-factory quality checks as an example problem. FabricRescue AI addresses inspection and the production decisions that follow. |
| §3.2, p. 8 and §5.3, p. 13 | The public repository meets the November 25 creation requirement. Round 1 permits documentation and a static frontend mockup or wireframe during the November 25–December 5 exemption. The December 5 submission requires the public repository, a public frontend preview, a publicly viewable pitch deck PDF of up to seven slides, and a public or unlisted YouTube pitch of up to three minutes. |
| §3.4, p. 9 and §6.3, p. 16 | The preliminary proposal documents the Bangladesh problem, market alternatives, business model, technical feasibility, and SDG targets. The later demo would show a working inspection-to-recovery path, evaluate the project’s own vision and optimization logic, and trace reported outcomes to evidence. |
| §5.1–5.3, pp. 12–13 | Functional backend logic, database schemas, API integrations, and AI/ML implementation are reserved for the authorized build starting December 11 at noon. Core development ends December 20 at 11:59 p.m. The build requires commits on at least eight of the ten days, with each registered code author using their own GitHub account. |
| §6.1, p. 14 | December 21 final integration and UI polish runs from 10:00 a.m. to 12:30 p.m. Code freeze is 2:00 p.m. |
| §7.1–7.2, p. 17 | Competition code must be public under an open-source license. Disclose relevant AI assistance, outside APIs, and open-source tools in the README. Fully AI-generated images or videos require clear labeling. |

### AI and tool disclosures

- **ChatGPT** assisted with project planning, UI/UX prototyping, and drafting and reviewing this documentation.
- **Canva** was used for project planning and UI/UX prototyping.
- **Mermaid** is used to describe the architecture in Markdown. The technology stack lists planned open-source dependencies and hosting services. Any tools, pretrained weights, or outside APIs used in the later build will be documented when adopted.

## Development roadmap

| Phase | Proposed deliverable and exit evidence |
| --- | --- |
| Round 1, through December 5 | Publish documentation and a static walkthrough for inspection, alternate order selection, cut review, and remnant recovery using labeled examples. |
| Build foundation, December 11–13 | Start after noon on December 11 if admitted. Implement tenancy, roll and order entry, and reviewed manual defect records. Check access boundaries and roll coordinate handling. |
| Core workflow, December 14–17 | Integrate a vision baseline and human review, then connect feasible order allocation and bounded cutting plans to reservations. Confirm the flow with repeatable test inputs. |
| Recovery and release, December 18–20 | Record actual cuts and remnant outcomes, show traceable reports, compare outcomes with baselines, and verify the pilot deployment. Prioritize the end-to-end path over breadth. |
| Demo day and later pilot | Use the allowed final integration window and respect code freeze. Pilot with participating factories after approval and extend forecasting, marketplace, procurement, and reporting as evidence becomes available. |

## Current implementation status

This repository contains the initial project documentation and conceptual diagrams. All 24 features, all 35 pages, and the system design are proposed. The repository presently has no frontend implementation, live demo, operational API, database, training runs, model weights, or measured project outcomes.

## Limitations

- Public benchmarks have limited class overlap and incomplete coverage of factory conditions. They cannot establish performance on unseen rolls, cameras, fabric constructions, or factories without independent validation.
- Defect geometry depends on a reliable physical scale and inspection coverage. Candidate layouts are only usable after geometry and buyer-specific checks and require production sign-off.
- The first solver would evaluate bounded candidates under a runtime budget. It may return a feasible, suboptimal plan or refer a roll for manual planning when evidence or geometry is insufficient.
- Forecasts, supplier comparisons, price estimates, and environmental reporting depend on representative operational data and transparent assumptions. Recovery reports depend on confirmed destinations and may omit lots without proof of handoff.

## License and acknowledgements

The repository is licensed under the [MIT License](LICENSE). Third-party data, tools, and future model weights retain their own terms. The dataset records above credit the BDFD9, FabriD, and Fabric Anomaly Recognition research teams. The Bangladesh sector references draw on work from UNIDO, Global Fashion Agenda, and their industry partners. Aethermind 2026 is organized by BRAC University Computer Club.
