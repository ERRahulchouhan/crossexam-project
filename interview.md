# CrossExam - Interview Documentation

Ye document CrossExam project ko interview ke liye explain karne ke liye hai. Sabse pehle short answer padhen; deep explanation ke liye architecture aur workflow sections padhen.

## 1. Project ek line mein

**CrossExam ek multi-agent supply-chain document processing system hai jo suppliers ke invoices, packing lists, lorry receipts, e-way bills, quality certificates aur adjustment notes ko automatically read, cross-check aur reconcile karta hai.**

Har shipment ke papers ko ek shipment pack mein group kiya jata hai. Code purchase order aur goods receipt ke against exact quantities, prices, GST aur tolerances verify karta hai. Sirf AI reading aur investigation karta hai; final arithmetic aur ERP/export decisions plain Python code se deterministic rehte hain.

---

## 2. Interview introduction

"Mainne CrossExam naam ka end-to-end document intelligence system banaya hai. Problem supply-chain AP/finance teams ki thi - supplier invoice ke saath packing list, LR, e-way bill aur quality certificate aate hain aur team manually PO aur warehouse GRN se sab compare karti hai.

System files ko Celery aur Redis workers ke through process karta hai. PDF, image, Excel aur government GST JSON ko format-specific readers se read kiya jata hai. LangChain v1 agents documents classify, structured fields extract aur exceptions investigate karte hain. PostgreSQL/pgvector results, cache, audit trail aur similar cases store karta hai. FastAPI API aur React dashboard provide karta hai.

Importantly, money calculation, tolerances aur invoice matching agents ko nahi diye gaye. Wo deterministic Python match engine me hote hain. Exception agent propose kar sakta hai, but write actions human approval ke baad hi execute hoti hain.

Deployment Docker se local aur GKE/KEDA se Google Cloud par ho sakta hai. Observability me structured logs, Prometheus/Grafana, OpenTelemetry aur LangSmith support hai."

---

## 3. Business problem aur solution

### Problem
- Ek shipment ke documents multiple formats aur pages me aa sakte hain.
- Ek scanned bundle me invoice, packing list aur LR ek saath ho sakte hain.
- Invoice bill ki hui quantity PO se zyada ho sakti hai.
- Warehouse ne kam goods receive ki ho.
- Invoice price, GST, HSN ya e-way bill value mismatch ho sakti hai.
- Same invoice duplicate file ya alternate scan ke form me dobara aa sakti hai.
- Prompt-injection document footer me AI instruction de sakta hai.

### Solution
- Format detection aur document ingestion.
- Document classification aur bundle splitting.
- Pydantic se strict extraction.
- PO/GRN/GST master data ke against deterministic matching.
- Clean shipment auto-approve.
- Problem shipment investigation.
- Sensitive write actions ke liye human approval.
- Approved invoice ka one-time ERP export.

---

## 4. Main technology stack

### Backend
| Library/technology | Interview mein use |
|---|---|
| Python 3.12/3.13 | Main backend language |
| FastAPI | REST APIs, Swagger docs aur web/API integration |
| Pydantic 2 | Strict request/response and agent structured output schemas |
| SQLAlchemy 2.1 | PostgreSQL ORM, transactions aur atomic updates |
| psycopg 3 | PostgreSQL driver and connection pool |
| Alembic | Database migrations |
| PostgreSQL 16 | Master data, documents, packs, audit, approvals aur exports |
| pgvector | Similar-resolution embeddings |
| Redis 7 | Celery broker, priority queues, rate limit, progress, cache coordination |
| Celery 5.6 | Background task orchestration, retries, acknowledgement aur worker pools |
| Flower | Celery queue, worker aur task monitoring |

### LangChain and AI
| Library/technology | Interview mein use |
|---|---|
| LangChain 1.4 / `create_agent` | Five agent types define aur run karna |
| LangGraph 1.2 | Agent checkpointing aur resumable human-in-the-loop |
| `langgraph-checkpoint-postgres` | Exception agent state PostgreSQL me save karna |
| LangChain Google GenAI | Gemini and Vertex AI chat/embedding integration |
| LangChain OpenAI | OpenAI provider option |
| LangSmith | Optional trace/evaluation observability |
| Pydantic structured output / `ToolStrategy` | Agent response ko typed form me enforce karna |

### Document parsing
| Library/technology | Interview mein use |
|---|---|
| PyPDF | Digital PDF text extraction |
| pypdfium2 | PDF pages ko PNG images me render karna |
| Pillow | Image handling |
| pandas/openpyxl | Excel, CSV aur spreadsheet parsing |
| ReportLab | Demo/generated PDFs |

### Frontend
| Library/technology | Interview mein use |
|---|---|
| React 19 | Dashboard UI |
| TypeScript 5.9 | Typed frontend |
| Vite 7 | Dev server and production build |
| React Router 7 | Page routing |
| TanStack Query 5 | API fetching, caching aur polling |
| Tailwind CSS 4 | Styling |
| Motion 12 | Animations |
| Lucide React | Icons |
| Sonner | Notifications |
| pdfjs-dist | Browser-side PDF handling |

### Infra and monitoring
| Technology | Interview mein use |
|---|---|
| Docker / Docker Compose | Local complete stack |
| GKE Autopilot | Kubernetes-managed production workload |
| KEDA | Redis backlog and month-end Cron scaling |
| Terraform | GCP network, GKE, Cloud SQL, Memorystore, storage and IAM |
| Kubernetes/Kustomize | API, web, workers, Flower aur migration workloads |
| GitHub Actions | CI, Docker build, GKE deploy aur smoke test |
| Workload Identity Federation | Keyless GCP authentication |
| Prometheus/Grafana | Metrics and dashboards |
| OpenTelemetry | Traces and metrics |
| Google Cloud Trace/Monitoring/Logging | Production observability |

---

## 5. Project modules aur responsibilities

### `app/api/main.py`
- FastAPI application aur routes.
- Batch upload, duplicate list aur document queue.
- Batches, packs aur document views.
- Human approve/edit/reject endpoints.
- CSV ERP export.
- Health, readiness aur Prometheus metrics.
- Header based demo identities: `X-User` aur `X-Role`.

### `app/services/pipeline.py`
- Core pipeline orchestration.
- File ingest aur SHA-256 dedupe.
- Atomic document/pack claims.
- Read, classify, extract, group, route, investigate aur resume steps.
- AI cache aur invoice duplicate handling.
- Human decisions aur ERP export.

### `app/ingestion/readers.py`
- Format detect karta hai: digital PDF, scanned PDF, image, spreadsheet, government JSON.
- Digital PDFs se text nikalta hai.
- Scanned/image pages ko vision queue ke liye identify karta hai.
- Excel/CSV ko text/rows me convert karta hai.
- GST e-invoice/e-way bill JSON ko predefined schema me map karta hai, bina AI ke.

### `app/agents/`
- `agents.py`: classifier, extractors, reconciler, supervisor aur exception resolver.
- `llm.py`: model/provider factory aur embeddings.
- `prompts.py`: agent-specific system prompts.
- `context.py`: batch/document/pack IDs aur trace context.
- `middleware/stack.py`: guardrail order.
- `middleware/custom.py`: injection, rate limit, cost ledger aur confidence gate.
- `tools/read_tools.py`: read-only tools.
- `tools/write_tools.py`: human-gated write tools.
- `vision.py`: scanned page transcription.

### `app/rules/`
- `normalize.py`: dates, invoice numbers, GSTIN aur values normalize karta hai.
- `validation.py`: extracted fields validate karta hai.
- `match_engine.py`: exact Decimal-based quantity/price/GST/PO/GRN matching.
- `dedupe.py`: invoice duplicate detection.

### `app/services/grouping.py`
- Strong aur weak identifiers se shipments group karta hai.
- PO, supplier+invoice, e-way aur batch strong keys hain.
- Vehicle weak key hai aur sirf reconciler hint hai.
- Union-Find documents ko same pack me combine karta hai.

### `app/db/models.py`
- SQLAlchemy tables for master data and pipeline.
- `Batch`, `Document`, `Extraction`, `ShipmentPack`, `PendingAction`
- `Resolution`, `EmailOutbox`, `ExportRecord`, `LLMCall`, `LLMCache`

### `app/workers/`
- Celery app aur queue definitions.
- Reader and agent tasks.
- Priority routing.
- Redis rate limiting.
- Reaper aur nightly quality tasks.

### `app/observability/`
- Structured JSON logs.
- OpenTelemetry traces.
- Prometheus/Cloud Monitoring metrics.
- AI cost ledger aur model latency.

### `web/src/`
- React dashboard: overview, upload, batches, review, export aur monitoring.
- API calls TanStack Query se.
- PDF/spreadsheet original document preview.
- Approve/edit/reject human review flow.

### `infra/`
- Terraform GCP foundation.
- Kubernetes deployments and KEDA scaling.
- Prometheus/Grafana and CI/CD.

---

## 6. Complete end-to-end workflow

### Workflow diagram: upload se export tak

```mermaid
flowchart TD
    A[User uploads files] --> B[FastAPI POST /batches]
    B --> C[Calculate SHA-256 and check duplicate]
    C -->|Already uploaded| D[Return duplicate; do not enqueue]
    C -->|New file| E[Save original in local storage or GCS]
    E --> F[Save batch and document metadata in PostgreSQL]
    F --> G[Commit, then enqueue reader task in Celery via Redis]

    G --> H{Detect file format}
    H -->|Digital PDF| I[PyPDF extracts page text]
    H -->|Scanned PDF| J[pypdfium2 renders pages]
    J --> K[Vision model transcribes pages in parallel]
    H -->|Image| K
    H -->|Excel or CSV| L[pandas reads sheets and rows]
    H -->|GST JSON| M[Python parser maps fields directly]

    I --> N[Store page text on Document]
    K --> N
    L --> N
    M --> O[Structured extraction data]
    N --> P[Classifier identifies document type and page ranges]
    P --> Q{Multiple documents in bundle?}
    Q -->|Yes| R[Create child documents for page segments]
    Q -->|No| S[Select extractor for document type]
    R --> S
    S --> T[Extract fields into Pydantic schema]
    T --> U[Validate; retry once with stronger model if needed]
    U --> O
    O --> V[Save extraction JSON in PostgreSQL]

    V --> W{All batch documents complete?}
    W -->|No| V
    W -->|Yes| X[Group by PO, supplier+invoice, e-way or batch keys]
    X --> Y[Create shipment pack and link its documents]
    Y --> Z[Load PO, GRN and product master data]
    Z --> AA[Deterministic match engine compares values]
    AA --> AB{Route}
    AB -->|No blocking issue| AC[Auto-approved]
    AB -->|Exception| AD[Agent investigates and proposes action]
    AB -->|Low confidence or suspicious content| AE[Human review]
    AD --> AF[Human approves, edits or rejects action]
    AF --> AG[Resume agent from saved checkpoint]
    AC --> AH[Export approved invoice to CSV/ERP]
    AG --> AH
```

### Step 1: Upload
1. React Upload page `POST /batches` ko files bhejti hai.
2. API har file ko memory me read karta hai.
3. SHA-256 hash calculate hota hai.
4. Duplicate top-level file milne par existing `Document` return hota hai.
5. Nayi file local/GCS storage me save hoti hai.
6. Database me batch aur document rows banenge.
7. API commit ke baad Celery reader queue me task enqueue karta hai.

Key behavior: API slow AI work nahi karta; immediately accepted/duplicate response deta hai.

### Step 2: Format detection
`read_step()` format detect karta hai:
- GST JSON -> direct structured mapping, no AI.
- Spreadsheet -> sheet text/CSV.
- Digital PDF -> page text extraction.
- Scanned PDF/image -> page-level vision tasks.
- Unknown format -> failed.

### Step 3: Page transcription
Scanned pages ke liye har page separate Celery task ban jata hai:
`transcribe_page(doc_id, page_index)`.

Redis set me completed pages track hote hain. Last page complete hone par classification task trigger hota hai. Isse 40-page document parallel process ho sakta hai.

### Step 4: Classification and bundle splitting
Small classifier agent document type identify karta hai aur pages ko segments me split karta hai.

Supported types:
- Invoice
- Packing list
- Lorry receipt
- E-way bill
- Quality certificate
- Credit/debit note
- Other

Plain code `_repair_segments()` ensure karta hai ki har page exactly once aur continuous range me covered ho. Ek bundle ke alag parts deterministic child document IDs se duplicate-safe split hote hain.

### Step 5: Extraction
Har document family ka extractor agent relevant Pydantic schema fill karta hai.

Examples:
- Invoice: supplier GSTIN, invoice number, PO, line items, GST, total.
- Packing list: cartons, batches, weight.
- Lorry receipt: LR number, vehicle, packages.
- Quality certificate: batch, expiry, PASS/FAIL.

Government JSON seedha schema mapping se aata hai.

Extractor tools:
- `hsn_lookup`
- `gstin_check`
- `unit_convert`

Validation:
- Pydantic type and range checks.
- GSTIN format/checksum.
- Extraction confidence.
- Validation issues.
- Low confidence later human review trigger karta hai.

### Step 6: Grouping
Extracted documents ke strong identifiers Union-Find se shipments me group hote hain.

Strong keys:
- PO number
- Supplier GSTIN + invoice number
- E-way bill number
- Batch number

Weak key:
- Vehicle number

Vehicle number sirf reconciler ko hint deta hai; usse kisi pack ki automatic grouping allowed nahi.

Existing open/waiting pack se matching key milne par documents usi pack me attach ho sakte hain.

### Step 7: Reconciliation
Supervisor pack route decide karta hai:
- `auto_approve`
- `investigate`
- `human_review`
- `wait`

Clean pack ke case me supervisor optional hai. `supervisor_for_clean_packs=false` default deterministic path ko direct auto-approve karta hai.

Reconciler tools:
- `pack_overview`
- `find_related_docs`
- `match_engine`
- `tolerance_rules`

Orphan documents ko reconciler suggest kar sakta hai, but `link_documents()` code verify karta hai ki shared strong/weak identifier exists.

### Step 8: Deterministic match engine
`app/rules/match_engine.py` exact Decimal arithmetic karta hai.

Checks:
- Invoice vs packing quantity
- Invoice vs LR quantity
- Invoice vs warehouse GRN
- Billed quantity vs PO quantity
- Billed price vs PO price
- GST rate vs product HSN
- E-way bill value vs invoice total
- GSTIN consistency
- Vehicle consistency
- Quality COA presence
- COA PASS/FAIL
- Shelf life
- Batch match
- Duplicate invoice
- Missing PO/GRN
- Injection/low-confidence flags

Result me milte hain:
- `ok`
- route
- issue codes
- invoice total
- payable amount
- debit note amount
- line-level amounts

Money decisions AI se nahi kiye jate.

### Step 9: Human in the loop
Exception agent strong model se investigation karta hai aur tools use karta hai:
- PO/GRN lookup
- Supplier history
- Similar past cases
- Duplicate search
- Match engine
- Suggested fix
- Supplier email

Write tools:
- `propose_fix`
- `draft_supplier_email`

Human approval ke baad:
- Approve -> LangGraph checkpoint se agent resume.
- Edit -> edited args ke saath resume.
- Reject -> write action execute nahi hota.

Role limit:
- AP executive normal limits approve kar sakta hai.
- Invoice/amount ₹5 lakh se above finance manager approval required.

### Step 10: Export
ERP export agent call nahi hai.

`export_approved()` direct code:
- Sirf approved/auto-approved packs select karta hai.
- Invoice key banata hai.
- `ExportRecord.invoice_key` se uniqueness enforce karta hai.
- CSV banata hai.
- Re-run par zero duplicate rows milte hain.

---

## 7. Agent design

### Classifier
- Tier: small
- Goal: document type aur page boundaries.
- Tools: `page_text`, `page_image`, `doc_type_catalog`
- Output: `Classification`

### Extractors
- Tier: small; validation failure par stronger tier
- Goal: strict family-specific fields.
- Tools: `hsn_lookup`, `gstin_check`, `unit_convert`
- Output: family Pydantic schema

### Supervisor
- Tier: small
- Goal: shipment pack ka route decide karna.
- Tools: reconciler sub-agent, pack overview, match engine
- Output: `SupervisorDecision`

### Reconciler
- Tier: mid
- Goal: orphan/stray documents link aur reconciliation report.
- Tools: pack overview, related docs, match engine, tolerance rules
- Output: `ReconciliationReport`

### Exception resolver
- Tier: strong
- Goal: most likely root cause, finding aur resolution.
- Tools: read tools plus approval-gated write tools.
- Output: `ExceptionFinding`

---

## 8. LangChain middleware stack

Stack outermost se innermost aur list order me apply hota hai:

1. `PIIMiddleware` for bank account.
2. `PIIMiddleware` for IFSC.
3. Custom `InjectionGuardMiddleware`.
4. `ModelCallLimitMiddleware`.
5. `ToolCallLimitMiddleware`.
6. Exception-only `SummarizationMiddleware`.
7. `ModelFallbackMiddleware`.
8. `ModelRetryMiddleware`.
9. Custom Redis `RateLimitMiddleware`.
10. Custom `CostLedgerMiddleware`.
11. Custom `ConfidenceGateMiddleware`.
12. Exception-only `HumanInTheLoopMiddleware`.

Interview answer: "Middlewares ek reusable safety and governance layer hain. Har agent same stack use karta hai but exception agent me summarization aur HITL extra hote hain."

---

## 9. Human-in-the-loop design

LangGraph/Postgres checkpointer exception agent ka state save karta hai.

Thread ID: `pack-{pack_id}`.

Flow:
1. Exception agent write tool call par interrupt hota hai.
2. Pending action PostgreSQL me save hota hai.
3. User approve/edit/reject karta hai.
4. API role aur approval limit validate karta hai.
5. `resume_pack` task LangGraph thread ko resume karta hai.
6. Any worker saved state se continue kar sakta hai.

Role rule code me hai, sirf LLM prompt me nahi.

---

## 10. Idempotency aur crash safety - four layers

### 1. File SHA-256 dedupe
Same bytes dubara upload par existing document return hota hai.

### 2. Invoice duplicate detection
- Exact supplier + invoice number.
- Close amount + date fuzzy match.
- Fuzzy hits person ko review ke liye.

### 3. AI cache
Key content hash + model + prompt version + schema context.
Retry par paid model call repeat nahi hota.

### 4. Write idempotency
- Email outbox `idempotency_key`.
- Resolution unique per pack.
- Export `invoice_key`.
- Atomic database state updates.

Other crash protections:
- Celery task acknowledgement late hoti hai.
- Worker lost par task redelivery.
- Document/pack lease claims atomic hain.
- Stale work reaper every 5 minutes.
- Redis queue visibility timeout.

---

## 11. Celery queue architecture

### Reader pool
Tasks:
- Read file
- Render PDF
- OCR/vision transcription
- Page fan-out

Queues:
- `reader.urgent`
- `reader.normal`
- `reader.bulk`

### Agent pool
Tasks:
- Classify
- Extract
- Group
- Reconcile
- Investigate
- Resume
- Nightly quality check

Queues:
- `agent.urgent`
- `agent.normal`
- `agent.bulk`

Priority order worker me urgent > normal > bulk.

`worker_prefetch_multiplier=1` ek time par ek task lega, isse unbalanced worker load kam hota hai.

---

## 12. Shared rate limiting

All agent workers ek Redis token bucket share karte hain.

Environment setting:
- `LLM_REQUESTS_PER_MINUTE`

Workers scale hone par bhi provider RPM respected rehta hai. Auto-scaling ko queue backlog aur month-end both signals trigger karte hain.

---

## 13. Observability

### Logs
Structlog se JSON logs.

Every log carry kar sakta hai:
- `batch_id`
- `document_id`
- `pack_id`
- `trace_id`
- `task`

GCP me log severity aur trace fields map hote hain.

### Metrics
- Documents processed
- Task duration/failure
- Packs routed
- LLM tokens/cost
- LLM latency
- Queue length
- Documents/packs by status
- Automation rate

### Traces
OpenTelemetry:
- API se Celery task trace continue hoti hai.
- LangSmith optional traces.
- Document_id aur pack_id tags.

---

## 14. Security and governance

- PII middleware bank account aur IFSC mask karta hai.
- Injection guard document/tool text se instruction lines remove/flag karta hai.
- Confidence gate low-confidence results human review par bhejta hai.
- Human write tools approval ke bina execute nahi hote.
- ERP export agent tool nahi hai.
- Role-based approve limit code me enforce hota hai.
- API key Secret Manager me store hoti hai.
- GKE pods Workload Identity use karte hain.
- Read tools database SELECT-only role ke saath production me chal sakte hain.
- API public expose nahi hoti; web/API internal network/GKE ke behind.

---

## 15. Frontend pages

| Page | Purpose |
|---|---|
| Overview | Project flow, agents aur guardrails |
| Upload | Drag-drop files aur batch priority |
| Batches | Progress, document stages, pack status, worker queues |
| Review | Pack issues, evidence, original/read document aur actions |
| Export | Approved CSV preview/export aur outbox |
| Monitoring | Automation, routing, cost aur token metrics |

Frontend production me `app/ui/server.py` se built files serve karta hai aur `/api/*` ko internal FastAPI ke paas forward karta hai.

---

## 16. Local setup

Prerequisites:
- Docker Desktop
- Gemini API key

Common commands:

```cmd
scripts\setup.cmd
scripts\up.cmd
scripts\demo-data.cmd 60
scripts\test.cmd
scripts\eval.cmd
scripts\down.cmd
```

URLs:
- Web: `http://localhost:8080`
- API docs: `http://localhost:8000/docs`
- Flower: `http://localhost:5555`
- Grafana: `http://localhost:3000`

Docker stack starts:
- PostgreSQL + pgvector
- Redis
- Migration
- API
- Web
- Reader worker
- Agent worker
- Beat scheduler
- Flower

---

## 17. Testing strategy

### Unit tests
- Rules and normalization.
- Match engine.
- Guards.
- UI server.

### Integration/end-to-end test
Tests use:
- Real FastAPI TestClient
- Real Celery eager tasks
- Real PostgreSQL
- Real Redis
- Real LangChain middleware
- Scripted fake model

No API key/cost required.

Test coverage:
- Upload/dedupe
- Bundle splitting
- Extraction
- Grouping
- Planted problems
- Injection
- Human role approvals
- Resume
- Idempotent export
- Cost ledger
- Dashboard consistency

Important interview answer: "Scripted tests plumbing verify karte hain, AI accuracy nahi."

---

## 18. Evaluation

`scripts\eval.cmd` latest batch ko generated ground truth ke against score karta hai:
- Classification accuracy
- Field accuracy per document type
- Field accuracy per format
- Recall per planted problem
- False alarm rate
- Automation rate
- AI cost/document
- Batch time

---

## 19. Cloud architecture

### GCP components
- GKE Autopilot cluster
- Cloud SQL PostgreSQL
- Memorystore Redis
- Cloud Storage document bucket
- Artifact Registry Docker images
- Secret Manager Gemini/LangSmith keys
- Workload Identity Federation
- Cloud NAT/private cluster
- KEDA
- Cloud Monitoring and alerts

### Terraform
Terraform owns:
- Network
- Cluster
- Databases
- Redis
- Storage
- IAM
- Platform namespace/config/KEDA

### Kubernetes
Manifests own:
- API deployment
- Web deployment
- Reader/agent deployments
- Flower
- Migration job
- CronJobs

GitHub Actions image build/push aur Kustomize apply karta hai.

---

## 20. Scaling design

Reader scaling:
- Redis queue length: about 1 pod per 40 waiting tasks.
- Month-end floor: 4 pods in configured window.
- Max: 6 pods.

Agent scaling:
- Redis queue length: about 1 pod per 20 tasks.
- Month-end floor: 3 pods.
- Max: 4 pods.

API:
- CPU-based 1-3 pods.

Month-end window:
- 24th 06:00 se 1st 22:00, Asia/Kolkata.

---

## 21. Interview Q&A

### Q: Project main AI kya karta hai aur code kya karta hai?
AI:
- Classify document
- Extract fields
- Reconcile ambiguous issues
- Investigate and propose resolution

Code:
- Format detection
- Page coverage
- GSTIN checks
- PO/GRN matching
- Quantities/prices/taxes
- Tolerances
- Human role authorization
- Idempotent export

### Q: Why two orchestration layers?
Celery volume handle karta hai: thousands of files aur parallel page fan-out. LangChain agents judgement handle karte hain: document-level aur shipment-level decisions.

### Q: Why not put match engine inside LLM?
LLM probabilistic hai aur arithmetic/cross-document exact comparisons unreliable ho sakti hain. Plain Python Decimal deterministic, testable aur auditable hai.

### Q: How do you prevent duplicate AI calls?
Content/model/prompt/schema key se LLM cache, content SHA-256 dedupe, atomic claims aur Postgres cache.

### Q: How do you prevent duplicate exports/emails?
Unique `invoice_key` export record aur unique email `idempotency_key` use hota hai.

### Q: How do you handle a worker crash?
Late acknowledgements, task redelivery, 15-minute lease, stale-work reaper aur PostgreSQL persisted state.

### Q: How do bundles split?
Classifier page ranges return karta hai. `_repair_segments()` code page coverage fix karta hai aur deterministic child documents banata hai.

### Q: How does e-invoice JSON work?
Government JSON ko direct parser maps it to Pydantic-compatible dict. No AI call.

### Q: How are shipment packs formed?
Strong keys Union-Find se documents combine karte hain. Vehicle weak hai aur reconciler hint ke alava grouping key nahi.

### Q: What happens for clean shipments?
Match engine no blocking issue deta hai -> auto-approved.

### Q: What happens for suspicious prompt injection?
Injection guard instruction-like text remove/flag karta hai -> code route human review par force karta hai.

### Q: Why PostgresSaver?
Human approval ke baad agent existing LangGraph thread se resume karta hai; restart ke baad bhi state milta hai.

### Q: What if agent proposes wrong payable amount?
Code match engine amount se compare karta hai. Warning pending action me add hoti hai and person edit kar sakta hai.

### Q: Why strong model for exception only?
Cost optimize karne ke liye small/mid models routine tasks, strong model complex investigations ke liye.

### Q: How do you control model cost?
- Tiered models
- Caches
- Shared RPM
- Call/tool limits
- Summarization
- Cost ledger per API call
- Clean packs deterministic

### Q: What is Pydantic ToolStrategy?
It enforces that agent structured output a matching Pydantic model follow kare.

### Q: Difference between Celery retries and lease reaper?
Retry transient task failures handle karta hai. Lease reaper crashed worker ke claimed but stale work ko requeue karta hai.

### Q: How is read-only vs write tool separation enforced?
Read tools DB lookups hi karte hain. Write tools sirf exception agent ke list me hain aur HumanInTheLoopMiddleware hold karta hai. ERP export tool list me nahi.

### Q: How is RAG used?
Project RAG ke traditional retriever ki jagah pgvector semantically similar past resolutions use karta hai. Embeddings resolution summary/findings se bana sakte hain.

### Q: What happens if embeddings fail?
`similar_cases` supplier/issue-code fallback deta hai. Similar past cases optional enhancement hain, core matching blocker nahi.

### Q: Why JSON in PostgreSQL?
Extracted schemas aur match snapshots flexible hain, structured JSONB indexes/filters use karne ko milte hain.

### Q: How do you test AI without a key?
Conftest fake LLM factory scripted ground-truth-based responses return karti hai. CI cost-free plumbing test karti hai.

### Q: What would you improve next?
- Real OCR provider and document layout models
- Fine-tuned/tuned extraction
- Full OpenID/IAP auth
- ERP sandbox integration
- Additional document types
- Better supplier master checksum
- Distributed tracing dashboards
- Accuracy canary evaluations

---

## 22. Main file references

- [README.md](README.md)
- [app/services/pipeline.py](app/services/pipeline.py)
- [app/agents/agents.py](app/agents/agents.py)
- [app/agents/middleware/stack.py](app/agents/middleware/stack.py)
- [app/rules/match_engine.py](app/rules/match_engine.py)
- [app/ingestion/readers.py](app/ingestion/readers.py)
- [app/services/grouping.py](app/services/grouping.py)
- [app/workers/tasks.py](app/workers/tasks.py)
- [app/workers/celery_app.py](app/workers/celery_app.py)
- [app/api/main.py](app/api/main.py)
- [app/db/models.py](app/db/models.py)
- [app/config.py](app/config.py)
- [docker-compose.yml](docker-compose.yml)
- [infra/k8s/app/workers.yaml](infra/k8s/app/workers.yaml)
- [.github/workflows/ci.yml](.github/workflows/ci.yml)
- [.github/workflows/deploy.yml](.github/workflows/deploy.yml)
- [tests/test_end_to_end.py](tests/test_end_to_end.py)
