# Bharat AI Platform

Public service access platform providing multilingual assistance for government scheme discovery, eligibility assessment, and grievance formatting through grounded AI—informational only, zero-PII persistence.

## Problem Statement

Structural access gaps prevent millions of citizens from discovering and accessing government schemes:

- 22 official languages create informational boundaries for non-English speakers
- 26% adult literacy rate limits text-based access to government services
- Complex eligibility logic across 1,000+ schemes creates confusion and misinformation
- Unstructured grievance submissions reduce resolution likelihood
- No centralized discovery mechanism—citizens must know schemes exist before searching

These barriers result in low scheme utilization despite availability. The platform addresses the informational boundary without handling application submission or storing personally identifiable information.

## Solution Overview

AWS-native serverless platform providing:

**RAG-Based Scheme Discovery**
- Semantic search across government scheme corpus using vector embeddings
- Grounded responses—no generative elaboration beyond indexed content
- Multilingual support: Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese

**Deterministic Eligibility Engine**
- Rule-based evaluation using decision trees—no generative AI reasoning
- Structured questionnaires derived from scheme metadata
- Explainable outcomes with criteria tracing

**Document Checklist Generation**
- Scheme-specific document lists with mandatory/optional flags
- PDF and text export with UTF-8 multilingual encoding
- Informational disclaimer included

**Structured Grievance Formatting**
- CPGRAMS-compatible output with authority mapping
- Tone normalization while preserving factual content
- Escalation pathway suggestions

**Workflow Orchestration**
- Stateless multi-step flows with branching logic
- Progress tracking and resumption within session boundary
- Maximum 20-step depth, 30-minute duration enforcement

**Multilingual Voice + Text**
- Speech-to-text and text-to-speech in 12 languages
- Seamless mode switching within session
- Graceful fallback to text on voice failure

**Strict Boundaries**
- Informational assistance only—no application submission
- Zero-PII collection or persistence
- 30-minute session expiration with automatic data purge

## Architecture Summary

Layered AWS-native serverless architecture:

```
Presentation → API Gateway → Orchestration → Business Logic → Data
```

**Core Services**
- API Gateway: Request validation, throttling, caching
- Lambda: Stateless compute (ARM64 Graviton2)
- Step Functions: Workflow orchestration
- DynamoDB: Ephemeral session state (TTL-based expiration)
- S3: Scheme corpus, embeddings, configurations
- Bedrock: LLM inference (Claude Instant, Titan Embeddings)
- OpenSearch Serverless: Vector similarity search
- Transcribe/Polly: Speech-to-text and text-to-speech
- CloudFront: Content delivery and DDoS protection

**Architectural Guarantees**

Stateless Design
- All Lambda functions stateless—enables horizontal scaling
- Session state in DynamoDB with 30-minute TTL
- No local file system dependencies

Zero-PII Persistence
- No collection of names, addresses, phone numbers, email, Aadhaar, biometrics
- Session data contains only workflow metadata—no user responses
- Step Functions context purged after 90 days
- Log redaction using pattern matching + NER before persistence

Deterministic Eligibility Logic
- Rule-based evaluation using JSON decision trees
- No generative AI in eligibility assessment
- Same inputs always produce same outputs
- Versioned rules with rollback capability

Versioned AI Configurations
- Immutable configuration versions with semantic versioning
- Git-based prompt version control
- A/B testing with percentage-based traffic splitting
- 60-second rollback capability

Circuit Breaker Resilience
- 5 consecutive failures trigger circuit open
- 30-second timeout with exponential backoff (30s, 60s, 120s)
- Graceful degradation to cached responses or simplified logic
- Per-dependency circuit state tracking in DynamoDB

Cost Guardrails
- Per-session token ceiling: 61,440 tokens (10 requests × 6,144 tokens)
- Per-IP monthly token cap: 61.44M tokens (1,000 sessions)
- Hard monthly Bedrock budget: ₹70,000 with circuit breaker
- Cost-saving mode at 100% daily budget—maintains p95 SLOs

## Key Technical Guarantees

**Service Level Objectives**

Latency Targets (excluding Lambda cold starts)
- p50: 1.0s | p95: 2.5s | p99: 4.0s (all API endpoints)
- RAG queries: p50 1.2s | p95 2.0s | p99 3.0s
- Eligibility assessment: p50 2.0s | p95 3.0s | p99 5.0s
- Voice transcription: p50 1.0s | p95 1.5s | p99 2.0s
- Workflow steps: p50 300ms | p95 500ms | p99 800ms

Cold Start Coverage
- Provisioned concurrency: 50 instances (RAG, Voice, Eligibility)
- Cold start latency: 3-10 seconds (first request in session)
- Warm requests: 90% of traffic
- Cold requests: 10% of traffic (acceptable per requirements)

Availability
- Target: 99.9% monthly uptime
- Multi-AZ deployment across 3 availability zones
- Automatic failover within 1 minute for AZ failures
- Manual failover to secondary region: 10-minute RTO

**Cost Model**

Per-Session Cost SLO: ₹2.00 or less
- Actual estimate: ₹1.13 per session
- Breakdown: 3 RAG queries + 1 eligibility check + 1 document checklist
- Bedrock: ₹0.70 (61% of cost)
- OpenSearch: ₹0.29 (26% of cost)
- Other services: ₹0.14 (13% of cost)

Monthly Cost (100,000 sessions)
- Total: ₹113,180
- Bedrock: ₹69,600 (variable)
- OpenSearch: ₹29,440 (fixed)
- Lambda: ₹935
- API Gateway: ₹1,750
- DynamoDB: ₹875
- Other: ₹10,580

**Zero-PII Enforcement**

Technical Controls
- DynamoDB session table: workflow_id, language, timestamps only—no user responses
- Step Functions: User responses in execution context (purged after 90 days)
- S3: Scheme data, embeddings, configurations—no user data
- Log redaction: Pattern matching (phone, email, Aadhaar) + NER (names, addresses)

Session Lifecycle
- Creation: Generate session_id (UUID), set expires_at (+30 minutes)
- Activity: Update last_activity timestamp on each request
- Expiration: DynamoDB TTL automatically deletes after 30 minutes
- No manual deletion required—automatic purge

**Grounding Enforcement**

RAG Pipeline
- Query → Embedding generation → Vector similarity search → Document retrieval
- Results contain only indexed scheme content from S3 corpus
- No LLM-generated summaries or elaborations
- Relevance scores based purely on cosine similarity (0.0-1.0)
- Quality degradation alert if average relevance < 0.7 over 100 queries

Deterministic Regeneration
- Embeddings generated from scheme corpus using Bedrock Titan Embeddings
- Same input + same model version = same embedding (deterministic)
- Model version tracked in S3 metadata
- Regeneration time: 1 hour for 10,000 schemes

**Idempotent API Design**

Correlation ID
- UUID generated per request, propagated across all services
- Duplicate requests within 5 minutes return cached response
- DynamoDB conditional writes prevent duplicate session creation
- Step Functions execution ARN prevents duplicate workflow starts

Retry Strategy
- Transient failures: 3 retries with exponential backoff (1s, 2s, 4s)
- Non-transient failures: No retry, immediate error response
- Jitter: ±20% to prevent thundering herd

## Security & Governance Model

**Defense-in-Depth Layers**

Layer 1: Network Security
- AWS WAF: SQL injection, XSS protection, rate limiting (100 req/5 min per IP)
- AWS Shield Standard: Automatic DDoS protection
- CloudFront: CDN with edge caching and traffic absorption
- No VPC required—Lambda accesses public AWS services directly

Layer 2: Application Security
- API Gateway: Request validation using OpenAPI 3.0 schemas
- Input sanitization: Max 500 chars (queries), 2000 chars (grievances)
- Output encoding: HTML entity encoding for web responses
- Throttling: 100 requests/minute per IP

Layer 3: Data Security
- Encryption in transit: TLS 1.3 for all API endpoints
- Encryption at rest: S3 (SSE-S3 AES-256), DynamoDB (AWS KMS), OpenSearch (AWS-managed)
- KMS key separation: Separate keys for DynamoDB, S3 sensitive data, CloudWatch Logs
- Session data: TTL-based automatic deletion after 30 minutes

Layer 4: Identity and Access Management
- IAM roles: Least privilege principle for all Lambda functions
- IAM permission boundaries: Prevent privilege escalation, block IAM/Organizations/Billing access
- MFA: Required for all admin access (AWS Console, CLI)
- API keys: 90-day rotation using Secrets Manager with Lambda automation

Layer 5: AI Security
- Bedrock Guardrails: Content filtering (hate, violence, sexual), PII detection, topic blocking
- Prompt injection mitigation: Input validation, context filtering, output validation
- Token limits: 4,096 input, 2,048 output (prevents abuse)
- Grounding enforcement: Responses limited to indexed scheme corpus

Layer 6: Monitoring and Response
- CloudWatch Logs: Structured JSON logs with correlation IDs
- AWS GuardDuty: Threat detection (enabled)
- AWS Inspector: Weekly vulnerability scanning
- Incident response: Automated runbooks in Systems Manager, SNS notifications

**Guardrails**

AI Inference Guardrails
- Maximum tokens per request: 6,144 (4,096 input + 2,048 output)
- Maximum requests per session: 10 (enforced by TTL and rate limiting)
- Maximum tokens per session: 61,440
- Bedrock Guardrails: Block harmful content, detect PII, enforce topic boundaries

Quality Guardrails
- RAG relevance threshold: Alert if average < 0.7 over 100 queries
- Voice transcription accuracy: 92% word accuracy SLO
- Workflow depth limit: 20 steps maximum
- Workflow duration limit: 30 minutes maximum

**Token Abuse Controls**

Per-Session Ceilings
- Maximum tokens per session: 61,440 (10 requests × 6,144 tokens)
- Cost per session (worst case): ₹0.082
- Enforcement: Session TTL (30 minutes) + rate limiting

Per-IP Monthly Caps
- Maximum sessions per IP per month: 1,000
- Maximum tokens per IP per month: 61.44M
- Cost per IP per month (worst case): ₹82
- Tracking: DynamoDB table with IP address (anonymized to /24 subnet)

Abuse Detection Thresholds
- Warning: 500 sessions/month → Log and monitor
- Throttle: 800 sessions/month → Reduce rate limit to 10 req/min
- Block: 1,000 sessions/month → Return HTTP 429 for 24 hours

AI Cost Exhaustion Circuit Breaker
- Daily Bedrock budget: ₹2,300 (₹70,000 / 30 days)
- Warning alert: 80% (₹1,840) → Email to ops team
- Critical alert: 100% (₹2,300) → PagerDuty, enable cost-saving mode
- Hard stop: 120% (₹2,760) → Disable Bedrock for non-critical features

**IAM Boundaries**

Permission Boundary Policy
- Attached to all Lambda execution roles
- Prevents privilege escalation
- Blocks access to IAM, Organizations, Billing, Account management
- Allows only required services: S3, DynamoDB, Bedrock, OpenSearch, Transcribe, Polly, CloudWatch

Least Privilege Roles
- RAG Engine: S3 read, OpenSearch query, Bedrock inference, CloudWatch logs
- Eligibility Assessor: S3 read (rules), CloudWatch logs
- Document Generator: S3 read (templates), CloudWatch logs
- Grievance Formatter: Bedrock inference, CloudWatch logs
- Workflow Orchestrator: DynamoDB read/write, Step Functions, CloudWatch logs

**Audit Logging**

CloudWatch Logs
- Structured JSON format: correlation_id, timestamp, service_name, log_level, message, duration_ms
- 90-day retention
- PII redaction before persistence
- CloudWatch Logs Insights for querying

AWS CloudTrail
- All admin actions logged: user_id, timestamp, action, resource
- 7-year retention (compliance requirement)
- Immutable audit trail using S3 Object Lock (Governance mode)
- MFA delete enabled on audit log bucket

Security Events
- Logged with correlation_id, timestamp, event_type, source_ip (anonymized to /24 subnet)
- No PII in security logs
- GuardDuty findings logged to CloudWatch
- Inspector scan results logged to CloudWatch

**Manual DR with RTO/RPO**

Disaster Recovery Strategy
- Architecture: Single-region MVP (Mumbai ap-south-1)
- Secondary region: Hyderabad (ap-south-2) for passive standby
- Failover: Manual process (not automated)
- Target RTO: 10 minutes
- Target RPO: 5 minutes

Manual Failover Process
1. Confirm outage: AWS Health Dashboard, verify primary region unavailable
2. Update Route 53: Change DNS A record to secondary region API Gateway (60s TTL)
3. Deploy Lambda functions: Deploy pre-built packages to secondary region (2 min)
4. Restore data: S3 already replicated, DynamoDB accept data loss, OpenSearch restore from snapshot (30 min)
5. Warm up Lambda: Invoke functions to trigger cold starts (1 min)
6. Verify health: Run smoke tests (2 min)
7. Monitor: Watch CloudWatch metrics

Data Loss (RPO)
- Configuration data: 0 (synchronous S3 replication if configured)
- Scheme data: 0 (synchronous S3 replication if configured)
- Session data: Up to 30 minutes (acceptable—sessions expire anyway)
- Analytics data: Up to 5 minutes (acceptable loss)
- Embeddings: Up to 24 hours (regenerable in 1 hour)

Backup Strategy
- S3: Versioning enabled, cross-region replication to ap-south-2 (manual setup)
- DynamoDB: Point-in-time recovery (35-day retention)
- OpenSearch: Daily snapshots to S3 (7-day retention)
- AI configurations: Versioning enabled, cross-region replication

Quarterly DR Drills
- Simulate primary region failure in staging environment
- Execute manual failover step-by-step
- Measure actual RTO and RPO
- Document lessons learned, update runbook

## Scalability & Cost Model

**Horizontal Serverless Scaling**

Stateless Architecture
- All Lambda functions stateless—no local state
- Session state in DynamoDB with TTL
- Enables horizontal scaling within AWS account limits

Auto-Scaling Configuration
- Lambda: Provisioned concurrency (50 instances), reserved concurrency (1,000 max)
- DynamoDB: On-demand capacity mode (automatic scaling)
- API Gateway: 10,000 RPS account limit (automatic scaling)
- OpenSearch: Auto-scaling from 2 to 10 OCUs
- Bedrock: 1,000 TPS with quota increase

AWS Account Quotas (Mumbai Region)
- Lambda concurrent executions: 1,000 (default) → 10,000 (request increase)
- API Gateway requests/second: 10,000 (default)
- DynamoDB throughput: Unlimited (on-demand mode)
- Bedrock transactions/second: 100 (default) → 1,000 (request increase)
- OpenSearch OCUs: 10 (default) → 20 (request increase)

**10K Concurrent Users Design Target**

Traffic Assumptions
- 10,000 concurrent users
- Average 1 request per second per user
- Total: 10,000 RPS
- Peak: 30,000 RPS (3x baseline)

Capacity Validation
- API Gateway: 10,000 RPS account limit (sufficient for baseline, request increase for peak)
- Lambda: 1,000 concurrent executions (sufficient with 100ms avg duration)
- DynamoDB: Unlimited on-demand capacity
- Bedrock: 1,000 TPS (sufficient for 10K users with 10% AI inference rate)
- OpenSearch: 1,000 QPS at 10 OCUs (sufficient with 60% cache hit rate)

Scaling Plan
- Phase 1 (0-10K users): Default quotas sufficient
- Phase 2 (10K-50K users): Request Lambda limit increase to 5,000
- Phase 3 (50K-100K users): Request Bedrock TPS increase to 500, OpenSearch OCU increase to 20

**Cold Start Coverage Model**

Traffic Distribution
- Warm requests: 90% (served by provisioned concurrency or recently invoked functions)
- Cold requests: 10% (first request in session or after 15-minute idle)

Provisioned Concurrency Allocation
- RAG Engine: 20 instances (handles 200 RPS warm)
- Voice Interface: 15 instances (handles 150 RPS warm)
- Eligibility Assessor: 5 instances (handles 50 RPS warm)
- Document Generator: 5 instances (handles 50 RPS warm)
- Grievance Formatter: 5 instances (handles 50 RPS warm)
- Total: 50 instances, ₹500/month cost

Cold Start Impact
- Cold start latency: 3-10 seconds (container image loading)
- Affected requests: 10% of traffic
- User experience: First interaction may be slow, subsequent interactions fast
- Acceptable per requirements: SLOs exclude cold starts

Cost-Benefit Tradeoff
- 50 instances: ₹500/month, 10% cold starts
- 500 instances: ₹5,000/month, 1% cold starts
- Decision: Accept 10% cold starts to reduce cost by 90%

**Cost Breakdown (₹1.13/session estimate)**

Detailed Calculation (100,000 sessions/month)

| Service | Usage | Unit Cost | Monthly Cost | % of Total |
|---------|-------|-----------|--------------|------------|
| Bedrock | 300K inferences × 1,500 tokens avg | ₹0.0016/1K tokens | ₹69,600 | 61% |
| OpenSearch | 4 OCUs × 730 hours | ₹10/OCU-hour | ₹29,200 | 26% |
| Lambda | 500K invocations × 1GB-sec avg | ₹0.0000167/GB-sec | ₹935 | 1% |
| API Gateway | 500K requests | ₹0.035/10K requests | ₹1,750 | 2% |
| DynamoDB | 500K writes + 1M reads | Variable | ₹875 | 1% |
| Transcribe | 40K minutes (20% voice usage) | ₹0.06/minute | ₹2,400 | 2% |
| Polly | 20M characters | ₹0.004/1K chars | ₹800 | 1% |
| Other | S3, CloudWatch, Step Functions | Estimated | ₹7,620 | 6% |
| **Total** | | | **₹113,180** | **100%** |

Cost Sensitivity Analysis

| Sessions/Month | Total Cost | Per-Session Cost | Notes |
|----------------|------------|------------------|-------|
| 10,000 | ₹21,000 | ₹2.10 | High fixed costs (OpenSearch) |
| 100,000 | ₹113,000 | ₹1.13 | Current estimate |
| 1,000,000 | ₹950,000 | ₹0.95 | Economies of scale |
| 10,000,000 | ₹8,500,000 | ₹0.85 | Bedrock volume discounts |

Cost Drivers
1. Bedrock (61%): ₹69,600—largest cost component, variable with usage
2. OpenSearch (26%): ₹29,200—fixed cost regardless of usage
3. Other (13%): ₹13,380—API Gateway, Lambda, DynamoDB, voice services

**Cost-Saving Mode**

Trigger: 100% of daily budget (₹3,800)

Actions
- Reduce API Gateway cache TTL from 3,600s to 1,800s
- Reduce rate limits from 100 to 50 requests/minute per IP
- Disable non-critical analytics batch jobs
- Increase batch sizes for async processing
- Maintain p95 latency SLOs (p99 may degrade to 6 seconds)
- Do NOT disable core features (RAG, eligibility, voice)

**Hard Monthly Cap Controls**

Trigger: 120% of monthly budget (₹135,000)

Actions
- Stop Bedrock inference for non-critical features (grievance tone normalization)
- Return cached responses only for RAG queries
- Disable voice synthesis (transcription continues)
- Display "high load" notice to users
- Alert operations team for immediate action
- Resume normal operation when monthly spend drops below 100%

Monitoring
- CloudWatch dashboard with cost metrics updated hourly
- Daily budget: ₹3,800 (₹113,000 / 30 days)
- Warning alert at 80% of daily budget (₹3,040)
- Critical alert at 100% of daily budget (₹3,800)

## Public Impact Positioning

**Reducing Friction in Scheme Discovery**

Current State
- Citizens must know scheme names before searching
- No centralized discovery mechanism across 1,000+ schemes
- Language barriers prevent non-English speakers from accessing information
- Complex eligibility criteria create confusion

Platform Impact
- Semantic search enables natural language queries: "help for farmers" instead of "PM-KISAN"
- Multilingual support in 12 languages expands access to 1.2B+ citizens
- Grounded responses ensure accuracy—no hallucinated schemes
- Relevance scoring surfaces most applicable schemes first

**Expanding Accessibility Through Multilingual Voice**

Current State
- 26% adult literacy rate limits text-based access
- Visual impairments create additional barriers
- Mobile-first population requires voice-friendly interfaces

Platform Impact
- Voice interaction in 12 languages enables access for low-literacy populations
- Speech-to-text accuracy SLO: 92% word accuracy
- Seamless voice-text switching accommodates user preferences
- Telephony integration (IVR) enables feature phone access

**Reducing Misinformation Through Deterministic Eligibility**

Current State
- Citizens rely on word-of-mouth for eligibility information
- Misinformation spreads through informal channels
- No structured way to assess eligibility before applying

Platform Impact
- Rule-based evaluation provides consistent, accurate eligibility assessments
- Explainable outcomes show which criteria are met/unmet
- No generative AI in eligibility logic—eliminates hallucination risk
- Versioned rules ensure consistency across all users

**Improving Structured Submissions Through Grievance Formatting**

Current State
- Unstructured grievances reduce resolution likelihood
- Citizens unfamiliar with proper grievance format
- Unclear authority mapping leads to misdirected complaints

Platform Impact
- CPGRAMS-compatible formatting increases acceptance rate
- Authority mapping with confidence scores directs grievances appropriately
- Escalation pathways provide clear next steps
- Tone normalization maintains professionalism while preserving facts

## Known MVP Constraints

**Single-Region Deployment**
- Primary region: Mumbai (ap-south-1)
- Secondary region: Hyderabad (ap-south-2) for passive standby
- No automatic multi-region failover
- Manual failover required: 10-minute RTO target
- Rationale: 99.9% uptime achievable with single region (3 AZs), multi-region adds complexity

**Manual Failover**
- Disaster recovery requires manual intervention
- Runbook-based process with quarterly drills
- Automated failover planned for post-MVP
- Acceptable tradeoff: Simplicity vs automation

**OpenSearch Fixed Cost**
- ₹29,200/month regardless of usage
- 26% of total monthly cost
- Evaluation of alternatives post-MVP: DynamoDB vector search, Aurora pgvector
- Break-even: ~300K sessions/month (DynamoDB becomes cheaper)

**Cold Start Tradeoffs**
- First request in session: 3-10 seconds latency
- 10% of requests affected (cold starts)
- Provisioned concurrency: 50 instances (cost-benefit tradeoff)
- Acceptable per requirements: SLOs exclude cold starts

**Log Redaction Not 100%**
- Pattern matching + NER may miss novel PII formats
- Residual risk: PII may accidentally persist in logs
- Mitigation: Quarterly manual log audits
- Acceptable tradeoff: Cost vs perfect redaction

**Bedrock TPS Limit**
- 1,000 TPS with quota increase
- Sufficient for 10K concurrent users
- Request increase for growth beyond 50K users
- Fallback: Cached responses, SQS queue for overflow

## Future Roadmap

**Multi-Region (Phase 1)**
- Active-passive multi-region with automated failover
- Cross-region replication for S3, DynamoDB
- Route 53 health checks with automatic DNS failover
- Target RTO: 2 minutes (automated)

**Vector Backend Optimization (Phase 2)**
- Evaluate DynamoDB vector search to reduce fixed costs
- Break-even analysis: ~300K sessions/month
- Blue-green migration strategy with zero downtime
- Maintain OpenSearch as fallback option

**Automated DR (Phase 3)**
- Automated disaster recovery failover process
- Infrastructure as Code (AWS CDK) for secondary region
- Automated smoke tests and health checks
- Continuous DR testing in staging environment

**Advanced Analytics (Phase 4)**
- ML-based cost forecasting for budget planning
- Anomaly detection for abuse patterns
- Predictive scaling based on historical traffic
- Real-time impact dashboards for policy makers

**Active-Active Multi-Region (Phase 5)**
- Global load balancing across multiple regions
- Eventual consistency model for session state
- Conflict resolution strategies
- Sub-second latency for international users

## Repository Structure

```
.kiro/specs/bharat-ai-platform/
├── requirements.md          # Functional and non-functional requirements
├── design.md               # Detailed technical design and architecture
├── ARCHITECTURAL_HARDENING.md  # Risk analysis and architectural validation
└── README.md               # This file

infrastructure/             # AWS CDK infrastructure code (planned)
├── stacks/
│   ├── api_gateway_stack.py
│   ├── lambda_stack.py
│   ├── database_stack.py
│   ├── ai_stack.py
│   └── monitoring_stack.py
├── app.py
└── cdk.json

src/                        # Application code (planned)
├── lambda/
│   ├── rag_engine/
│   ├── eligibility_assessor/
│   ├── document_generator/
│   ├── grievance_formatter/
│   ├── workflow_orchestrator/
│   └── voice_interface/
└── shared/
    ├── models/
    ├── utils/
    └── config/

tests/                      # Test suites (planned)
├── unit/
├── integration/
└── property/

docs/                       # Additional documentation (planned)
├── runbooks/
├── api/
└── deployment/
```

**File Descriptions**

`requirements.md`
- 18 functional and non-functional requirements
- User stories with acceptance criteria
- Glossary of technical terms
- Requirement traceability to design

`design.md`
- Layered architecture with component diagrams
- API interfaces with request/response schemas
- Data models for DynamoDB, S3, OpenSearch
- 23 correctness properties for property-based testing
- Error handling and resilience patterns
- Security architecture with defense-in-depth
- Cost optimization strategies
- Disaster recovery procedures
- Deployment and extensibility strategies

`ARCHITECTURAL_HARDENING.md`
- Latency realism validation
- Scalability bottleneck identification
- Cost risk analysis with corrected calculations
- Security precision and zero-PII enforcement
- Disaster recovery honesty (manual failover)
- Observability maturity with SLO-to-alarm mapping
- Over-engineering removal
- Risk register with mitigation strategies

## How to Read This Specification

**Start with requirements.md**
- Understand the problem space and user needs
- Review functional requirements (scheme discovery, eligibility, documents, grievance, workflow, voice)
- Review non-functional requirements (performance, scalability, availability, security, observability, cost)
- Note acceptance criteria—these define success

**Move to design.md**
- Understand the layered architecture (Presentation → API Gateway → Orchestration → Business Logic → Data)
- Review component interfaces and data models
- Study the 23 correctness properties—these are the formal specifications
- Understand error handling, security, and resilience patterns
- Review cost breakdown and optimization strategies

**Review ARCHITECTURAL_HARDENING.md**
- Understand architectural tradeoffs and constraints
- Review risk analysis and mitigation strategies
- Validate that design meets requirements with realistic assumptions
- Understand known limitations and future roadmap

**Architectural Guarantees Connect to Acceptance Criteria**

Example: Requirement 1.1 (RAG latency SLO)
- Acceptance Criteria: p95 latency SLO of 2 seconds excluding cold starts
- Design Guarantee: Latency budget breakdown shows 2.0s p95 achievable
- Architectural Validation: Bedrock (800ms) + OpenSearch (600ms) + Lambda (100ms) + overhead (500ms) = 2.0s

Example: Requirement 11.3 (Zero-PII)
- Acceptance Criteria: Platform SHALL NOT persist any PII at any time
- Design Guarantee: DynamoDB session table contains only workflow_id, language, timestamps
- Architectural Validation: TTL-based automatic deletion after 30 minutes, log redaction before persistence

Example: Requirement 16.1 (Cost SLO)
- Acceptance Criteria: Per-session cost SLO of ₹2 or less
- Design Guarantee: Detailed cost calculation shows ₹1.13 per session
- Architectural Validation: Bedrock (₹0.70) + OpenSearch (₹0.29) + Other (₹0.14) = ₹1.13

This traceability ensures every requirement has a corresponding design decision and architectural guarantee.
