# Design Document: Bharat AI Platform

## Overview

Bharat AI is a serverless, AWS-native AI platform that provides multilingual assistance for Indian government services. The platform uses a layered architecture with clear separation between presentation, orchestration, business logic, and data layers. Core capabilities include RAG-based scheme discovery, deterministic eligibility assessment, document checklist generation, grievance formatting with authority mapping, and stateless workflow orchestration—all while maintaining zero-PII persistence.

The design prioritizes horizontal scalability, cost optimization, observability, and resilience through AWS serverless services including Lambda, API Gateway, DynamoDB, S3, Bedrock, Step Functions, and EventBridge.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Presentation Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Web UI     │  │  Mobile App  │  │  Voice IVR   │          │
│  │ (S3/CloudFront)│  │   (Native)   │  │  (Telephony) │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Amazon API Gateway (REST + WebSocket)                   │  │
│  │  - Request validation, throttling, caching               │  │
│  │  - WAF integration, CORS, API keys                       │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Orchestration Layer                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  AWS Step Functions (Workflow Orchestrator)              │  │
│  │  - Multi-step flows, branching logic, state management   │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Amazon EventBridge (Event Router)                       │  │
│  │  - Async processing, event-driven workflows              │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Business Logic Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  RAG Engine  │  │  Eligibility │  │   Document   │          │
│  │   (Lambda)   │  │  Assessor    │  │  Generator   │          │
│  │              │  │   (Lambda)   │  │   (Lambda)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  Grievance   │  │    Voice     │  │  AI Config   │          │
│  │  Formatter   │  │  Interface   │  │   Manager    │          │
│  │   (Lambda)   │  │   (Lambda)   │  │   (Lambda)   │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  DynamoDB    │  │      S3      │  │   Bedrock    │          │
│  │  (Sessions)  │  │  (Schemes,   │  │ (AI Models)  │          │
│  │              │  │   Configs)   │  │              │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  OpenSearch  │  │  Transcribe  │  │    Polly     │          │
│  │  (Embeddings)│  │    (STT)     │  │    (TTS)     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Observability Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  CloudWatch  │  │    X-Ray     │  │  CloudWatch  │          │
│  │    Logs      │  │   (Tracing)  │  │   Metrics    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### Layered Architecture

**1. Presentation Layer**
- Static web UI hosted on S3 with CloudFront CDN
- Native mobile apps (iOS/Android) communicating via REST APIs
- Voice IVR integration for telephony-based access
- All clients authenticate via API Gateway with API keys or OAuth 2.0

**2. API Gateway Layer**
- Amazon API Gateway handles all external requests
- Request validation using OpenAPI 3.0 schemas
- Rate limiting: 100 requests/minute per IP
- Caching: 1-hour TTL for scheme data
- AWS WAF integration for DDoS protection and injection prevention
- CORS configuration for web clients

**3. Orchestration Layer**
- AWS Step Functions manages multi-step workflows
- Amazon EventBridge routes events for async processing
- Workflow definitions stored in S3 as JSON (Amazon States Language)
- State management in DynamoDB with 30-minute TTL

**4. Business Logic Layer**
- AWS Lambda functions for all compute workloads
- Each capability is an independent Lambda function
- Functions communicate via EventBridge or direct invocation
- ARM64 Graviton2 processors for cost optimization

**5. Data Layer**
- DynamoDB: Session state with TTL-based expiration
- S3: Scheme corpus, embeddings, configurations, workflow definitions
- OpenSearch Serverless: Vector embeddings for RAG
- Amazon Bedrock: LLM inference (Claude or Titan models)
- Amazon Transcribe: Speech-to-text
- Amazon Polly: Text-to-speech

**6. Observability Layer**
- CloudWatch Logs: Structured JSON logs with correlation IDs
- AWS X-Ray: Distributed tracing across all services
- CloudWatch Metrics: Custom business and technical metrics
- CloudWatch Alarms: Automated alerting with SNS notifications

## Components and Interfaces

### 1. RAG Engine

**Purpose**: Retrieve relevant government schemes using semantic search

**Implementation**:
- Lambda function (Python 3.11, ARM64)
- OpenSearch Serverless for vector storage
- Amazon Bedrock for embeddings (Titan Embeddings G1)
- S3 for scheme corpus storage

**Interface**:
```json
POST /api/v1/schemes/search
Request:
{
  "query": "string",
  "language": "string (ISO 639-1)",
  "max_results": "integer (default: 10)"
}

Response:
{
  "correlation_id": "uuid",
  "results": [
    {
      "scheme_id": "string",
      "scheme_name": "string",
      "description": "string",
      "eligibility_criteria": ["string"],
      "application_process": "string",
      "last_updated": "ISO 8601 timestamp",
      "relevance_score": "float (0.0-1.0)"
    }
  ],
  "query_time_ms": "integer"
}
```

**Processing Flow**:
1. Receive query from API Gateway
2. Generate query embedding using Bedrock Titan Embeddings
3. Perform vector similarity search in OpenSearch (cosine similarity)
4. Retrieve top-k scheme documents from S3
5. Rank by relevance score
6. Return grounded results (no generative elaboration)

**Grounding Enforcement**:
- Results contain only indexed scheme content
- No LLM-generated summaries or elaborations
- Relevance scores based purely on embedding similarity

### 2. Eligibility Assessor

**Purpose**: Evaluate user eligibility using deterministic rule-based logic

**Implementation**:
- Lambda function (Python 3.11, ARM64)
- Rule engine using JSON-based decision trees
- Rules stored in S3 with semantic versioning
- No generative AI—purely deterministic evaluation

**Interface**:
```json
POST /api/v1/eligibility/assess
Request:
{
  "scheme_id": "string",
  "responses": {
    "age": "integer",
    "income": "integer",
    "state": "string",
    "category": "string",
    ...
  }
}

Response:
{
  "correlation_id": "uuid",
  "result": "eligible | not_eligible | partially_eligible",
  "explanation": {
    "met_criteria": ["string"],
    "unmet_criteria": ["string"],
    "rule_trace": ["string"]
  },
  "rule_version": "string (semver)"
}
```

**Rule Engine Design**:
- Decision trees represented as JSON
- Each node: condition + branches
- Leaf nodes: eligibility outcomes
- Explainability through rule trace
- Versioned rules with rollback support

**Example Rule Structure**:
```json
{
  "rule_id": "pm-kisan-v1.0.0",
  "root": {
    "condition": "age >= 18",
    "true_branch": {
      "condition": "land_holding <= 2_hectares",
      "true_branch": {"outcome": "eligible"},
      "false_branch": {"outcome": "not_eligible", "reason": "land_holding_exceeds_limit"}
    },
    "false_branch": {"outcome": "not_eligible", "reason": "age_below_minimum"}
  }
}
```

### 3. Document Generator

**Purpose**: Create personalized document checklists for scheme applications

**Implementation**:
- Lambda function (Python 3.11, ARM64)
- Template-based generation using Jinja2
- Templates stored in S3
- PDF generation using WeasyPrint

**Interface**:
```json
POST /api/v1/documents/checklist
Request:
{
  "scheme_id": "string",
  "format": "pdf | text"
}

Response:
{
  "correlation_id": "uuid",
  "checklist": [
    {
      "document_name": "string",
      "purpose": "string",
      "source": "string",
      "mandatory": "boolean"
    }
  ],
  "download_url": "string (presigned S3 URL, 15-minute expiry)"
}
```

### 4. Grievance Formatter

**Purpose**: Structure grievances with authority mapping

**Implementation**:
- Lambda function (Python 3.11, ARM64)
- Tone normalization using Amazon Bedrock (Claude)
- Authority mapping using rule-based classifier
- CPGRAMS format templates

**Interface**:
```json
POST /api/v1/grievance/format
Request:
{
  "description": "string",
  "category": "string",
  "timeline": "string (optional)"
}

Response:
{
  "correlation_id": "uuid",
  "formatted_grievance": {
    "issue_description": "string",
    "timeline": "string",
    "supporting_facts": ["string"],
    "desired_resolution": "string"
  },
  "suggested_authorities": [
    {
      "authority_name": "string",
      "department": "string",
      "confidence_score": "float (0.0-1.0)",
      "escalation_path": ["string"]
    }
  ],
  "cpgrams_format": "string"
}
```

**Authority Mapping Logic**:
- Rule-based classifier using keyword matching
- Category-to-department mapping table
- Confidence scoring based on keyword overlap
- Escalation paths from predefined hierarchy

### 5. Workflow Orchestrator

**Purpose**: Manage multi-step assistance flows with branching logic

**Implementation**:
- AWS Step Functions (Standard Workflows)
- Workflow definitions in Amazon States Language (JSON)
- State stored in DynamoDB with 30-minute TTL
- Versioned workflow definitions in S3

**Interface**:
```json
POST /api/v1/workflow/start
Request:
{
  "workflow_type": "eligibility_check | document_prep | grievance_filing",
  "initial_context": {}
}

Response:
{
  "correlation_id": "uuid",
  "workflow_id": "string",
  "current_step": {
    "step_number": "integer",
    "total_steps": "integer",
    "prompt": "string",
    "input_type": "text | choice | number",
    "options": ["string"] (if choice)
  }
}

POST /api/v1/workflow/continue
Request:
{
  "workflow_id": "string",
  "response": "any"
}

Response:
{
  "correlation_id": "uuid",
  "workflow_id": "string",
  "status": "in_progress | completed",
  "current_step": {...} (if in_progress),
  "summary": {...} (if completed)
}
```

**Workflow Definition Example**:
```json
{
  "Comment": "Eligibility Check Workflow",
  "StartAt": "AskAge",
  "States": {
    "AskAge": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:PromptUser",
      "Parameters": {
        "prompt": "What is your age?",
        "input_type": "number"
      },
      "Next": "CheckAge"
    },
    "CheckAge": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.age",
          "NumericGreaterThanEquals": 18,
          "Next": "AskIncome"
        }
      ],
      "Default": "NotEligible"
    },
    ...
  }
}
```

### 6. Voice Interface

**Purpose**: Enable voice interaction via speech-to-text and text-to-speech

**Implementation**:
- Lambda function (Python 3.11, ARM64)
- Amazon Transcribe for STT (streaming)
- Amazon Polly for TTS (neural voices)
- WebSocket API for real-time streaming

**Interface**:
```json
WebSocket: wss://api.bharatai.gov.in/voice

Client -> Server:
{
  "action": "start_transcription",
  "language": "string (BCP-47)",
  "audio_format": "pcm | opus"
}

Server -> Client (streaming):
{
  "type": "transcription",
  "text": "string",
  "is_final": "boolean",
  "confidence": "float (0.0-1.0)"
}

Client -> Server:
{
  "action": "synthesize_speech",
  "text": "string",
  "language": "string",
  "voice_id": "string"
}

Server -> Client (streaming):
{
  "type": "audio",
  "audio_chunk": "base64 encoded audio",
  "format": "mp3 | pcm"
}
```

### 7. AI Config Manager

**Purpose**: Manage AI model configurations, prompt versions, and A/B testing

**Implementation**:
- Lambda function (Python 3.11, ARM64)
- Configuration stored in S3 with versioning
- Git-based version control for prompts
- Traffic splitting via weighted routing in API Gateway

**Interface**:
```json
POST /api/v1/admin/config/create
Request:
{
  "config_name": "string",
  "model_version": "string",
  "prompt_template": "string",
  "parameters": {
    "temperature": "float (0.0-0.7)",
    "max_tokens": "integer (max 4096 input, 2048 output)",
    "top_p": "float"
  },
  "guardrails": {
    "content_filters": ["string"],
    "injection_patterns": ["string"]
  }
}

Response:
{
  "config_id": "string",
  "version": "string (semver)",
  "created_at": "ISO 8601 timestamp"
}

POST /api/v1/admin/config/ab-test
Request:
{
  "test_name": "string",
  "config_a": "string (config_id)",
  "config_b": "string (config_id)",
  "traffic_split": {
    "config_a": "integer (percentage)",
    "config_b": "integer (percentage)"
  },
  "metrics": ["latency", "cost", "quality_score"]
}
```

### 8. Analytics Engine

**Purpose**: Track anonymized usage and public impact metrics

**Implementation**:
- Lambda function (Python 3.11, ARM64) for batch processing
- Amazon Kinesis Data Firehose for real-time streaming
- Amazon Athena for SQL queries on S3 data lake
- QuickSight for dashboards

**Data Flow**:
1. Events emitted from all Lambda functions to EventBridge
2. EventBridge routes to Kinesis Data Firehose
3. Firehose buffers and writes to S3 (Parquet format)
4. Athena queries S3 for analytics
5. QuickSight visualizes metrics

**Metrics Tracked**:
- Business: scheme_discovery_rate, eligibility_completion_rate, workflow_completion_rate
- Technical: lambda_duration, api_latency, error_rate
- AI: rag_relevance_score, prompt_tokens, response_tokens
- Cost: cost_per_request, cost_per_session

**Anonymization**:
- No PII collected or stored
- IP addresses anonymized to /24 subnet
- Geographic aggregation at state/district level only
- Differential privacy (ε=1.0) for sensitive aggregations

## Data Models

### Session State (DynamoDB)

**Table**: `bharat-ai-sessions`
**Partition Key**: `session_id` (String, UUID)
**TTL Attribute**: `expires_at` (Number, Unix timestamp)

```json
{
  "session_id": "uuid",
  "workflow_id": "string (optional)",
  "workflow_state": {
    "current_step": "integer",
    "context": {},
    "history": []
  },
  "language": "string",
  "created_at": "number (Unix timestamp)",
  "expires_at": "number (Unix timestamp, +30 minutes)",
  "last_activity": "number (Unix timestamp)"
}
```

**Note**: No PII stored. Only ephemeral workflow state.

### Scheme Corpus (S3)

**Bucket**: `bharat-ai-schemes`
**Structure**:
```
/schemes/
  /{scheme_id}/
    metadata.json
    content.md
    eligibility_rules.json
    documents.json
/embeddings/
  /{scheme_id}.npy
/versions/
  /{scheme_id}/
    v1.0.0/
    v1.1.0/
```

**metadata.json**:
```json
{
  "scheme_id": "string",
  "scheme_name": "string",
  "description": "string",
  "ministry": "string",
  "state": "string (optional)",
  "category": "string",
  "last_updated": "ISO 8601 timestamp",
  "version": "string (semver)"
}
```

### AI Configuration (S3)

**Bucket**: `bharat-ai-configs`
**Structure**:
```
/ai_configs/
  /{config_id}/
    config.json
    prompt_template.txt
    guardrails.json
/versions/
  /{config_id}/
    v1.0.0/
    v1.1.0/
```

**config.json**:
```json
{
  "config_id": "string",
  "version": "string (semver)",
  "model_id": "string (Bedrock model ARN)",
  "parameters": {
    "temperature": "float",
    "max_tokens": "integer",
    "top_p": "float"
  },
  "created_at": "ISO 8601 timestamp",
  "created_by": "string"
}
```

### Analytics Events (S3 Data Lake)

**Bucket**: `bharat-ai-analytics`
**Structure** (Partitioned by date):
```
/events/
  /year=2024/
    /month=01/
      /day=15/
        events-{timestamp}.parquet
```

**Event Schema** (Parquet):
```json
{
  "event_id": "uuid",
  "event_type": "string",
  "correlation_id": "uuid",
  "timestamp": "ISO 8601",
  "service_name": "string",
  "duration_ms": "integer",
  "status": "string",
  "metadata": {
    "scheme_id": "string (optional)",
    "language": "string (optional)",
    "state": "string (optional, aggregated)",
    "relevance_score": "float (optional)"
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: RAG Response Completeness

*For any* scheme query that returns results, each result SHALL include all required fields: scheme_name, description, eligibility_criteria, application_process, and last_updated timestamp in the JSON response.

**Validates: Requirements 1.2**

### Property 2: RAG Result Ranking

*For any* scheme query that returns multiple results, the results SHALL be sorted in descending order by relevance_score, and all relevance scores SHALL be in the range [0.0, 1.0].

**Validates: Requirements 1.3**

### Property 3: Multilingual RAG Support

*For any* query in Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, or Assamese, the RAG_Engine SHALL return results without errors and with appropriate language-specific content.

**Validates: Requirements 1.4**

### Property 4: RAG Grounding Enforcement

*For any* scheme result returned by the RAG_Engine, all content in the response SHALL be traceable to source documents in the indexed scheme corpus without generative elaboration.

**Validates: Requirements 1.7**

### Property 5: Eligibility Questionnaire Generation

*For any* scheme, the generated eligibility questionnaire SHALL include questions that directly correspond to the eligibility criteria defined in the scheme metadata.

**Validates: Requirements 2.1**

### Property 6: Eligibility Assessment Determinism

*For any* set of user responses to eligibility questions, evaluating the same responses multiple times SHALL always produce the same eligibility result (eligible/not_eligible/partially_eligible) and the same rule evaluation trace.

**Validates: Requirements 2.2, 2.3, 2.7**

### Property 7: Partial Eligibility Explanation

*For any* eligibility assessment that returns "partially_eligible", the response SHALL include a non-empty list of missing criteria with references to specific scheme requirements.

**Validates: Requirements 2.4**

### Property 8: Document Checklist Completeness

*For any* generated document checklist, each checklist item SHALL include all required fields: document_name, purpose, source, and mandatory boolean flag.

**Validates: Requirements 3.2, 3.3**

### Property 9: Checklist Format Export

*For any* document checklist, the system SHALL successfully export the checklist in both PDF and plain text formats with UTF-8 encoding.

**Validates: Requirements 3.4**

### Property 10: Checklist Disclaimer Inclusion

*For any* exported document checklist (PDF or text), the output SHALL include a disclaimer stating that the checklist is informational only and not an official application.

**Validates: Requirements 3.6**

### Property 11: Grievance Format Completeness

*For any* formatted grievance, the structured output SHALL include all four required sections: issue_description, timeline, supporting_facts, and desired_resolution.

**Validates: Requirements 4.1**

### Property 12: Authority Confidence Score Validity

*For any* formatted grievance with authority suggestions, all confidence scores SHALL be in the range [0.0, 1.0].

**Validates: Requirements 4.3**

### Property 13: CPGRAMS Format Compliance

*For any* formatted grievance, the CPGRAMS-compatible output SHALL conform to the CPGRAMS schema specification with all required fields present.

**Validates: Requirements 4.4**

### Property 14: Low-Confidence Escalation Paths

*For any* formatted grievance where the authority mapping confidence score is below 0.6, the response SHALL include escalation pathways with multiple authority options (minimum 2).

**Validates: Requirements 4.6**

### Property 15: Workflow Progress Consistency

*For any* workflow step response, the progress indicators SHALL be mathematically consistent: completion_percentage = (current_step / total_steps) * 100, and current_step <= total_steps.

**Validates: Requirements 5.1**

### Property 16: Workflow State Preservation

*For any* workflow that is paused and resumed within the same session, the workflow state (current_step, context, history) SHALL be identical to the state at pause time.

**Validates: Requirements 5.3**

### Property 17: Workflow Branching Correctness

*For any* workflow with conditional branches, the next step taken SHALL match the branch condition evaluation based on user responses according to the workflow definition.

**Validates: Requirements 5.4**

### Property 18: Workflow Completion Summary

*For any* completed workflow, the system SHALL provide a summary containing all user responses and decisions made during the workflow execution.

**Validates: Requirements 5.5**

### Property 19: Workflow Error Recovery Options

*For any* workflow step that encounters an error, the system SHALL provide both retry and back navigation options to the user.

**Validates: Requirements 5.6**

### Property 20: Workflow Depth and Duration Limits

*For any* workflow execution, the workflow SHALL NOT exceed 20 steps in depth and SHALL terminate if duration exceeds 30 minutes.

**Validates: Requirements 5.8**

### Property 21: Voice-Text Mode Switching

*For any* session, switching between voice and text modes SHALL preserve the conversation context and session state without data loss.

**Validates: Requirements 6.3**

### Property 22: Multilingual Voice Support

*For any* of the 12 supported languages, both speech-to-text and text-to-speech SHALL function without errors for valid audio input.

**Validates: Requirements 6.7**

### Property 23: Embedding Model Versioning

*For any* embedding generation operation, the system SHALL record and track the embedding model version used, and all embeddings generated in the same batch SHALL use the same model version.

**Validates: Requirements 7.6**

## Error Handling

### Error Classification

All errors are classified into four categories with specific HTTP status codes:

**1. Client Errors (4xx)**
- Invalid input format: 400 Bad Request
- Missing required fields: 400 Bad Request
- Unsupported language: 400 Bad Request
- Rate limit exceeded: 429 Too Many Requests
- Unauthorized: 401 Unauthorized
- Forbidden: 403 Forbidden

**2. Server Errors (5xx)**
- Lambda function failure: 500 Internal Server Error
- Database timeout: 503 Service Unavailable
- AI inference failure: 503 Service Unavailable

**3. Dependency Errors**
- Bedrock unavailable: 503 Service Unavailable (with fallback)
- OpenSearch unavailable: 503 Service Unavailable (with fallback)
- S3 unavailable: 503 Service Unavailable

**4. Timeout Errors**
- Lambda timeout: 504 Gateway Timeout
- API Gateway timeout: 504 Gateway Timeout
- Database query timeout: 504 Gateway Timeout

### Error Response Format

All errors return a consistent JSON structure:

```json
{
  "error": {
    "correlation_id": "uuid",
    "type": "client_error | server_error | dependency_error | timeout_error",
    "code": "string (error code)",
    "message": "string (user-friendly message)",
    "details": "string (technical details, optional)",
    "timestamp": "ISO 8601 timestamp"
  }
}
```

### Circuit Breaker Pattern

**Configuration**:
- Failure threshold: 5 consecutive failures
- Timeout: 30 seconds
- Retry backoff: 30s, 60s, 120s (exponential)

**States**:
1. **Closed**: Normal operation, requests pass through
2. **Open**: After 5 failures, all requests fail fast for 30 seconds
3. **Half-Open**: After 30 seconds, allow 1 test request
   - Success → Close circuit
   - Failure → Open circuit for 60 seconds

**Implementation**:
- Lambda function wrapper using AWS SDK retry configuration
- DynamoDB table tracks circuit state per dependency
- CloudWatch metrics track circuit state transitions

### Retry Strategy

**Transient Failures** (network errors, timeouts):
- Retry attempts: 3
- Backoff: Exponential (1s, 2s, 4s)
- Jitter: ±20% to prevent thundering herd

**Non-Transient Failures** (validation errors, auth failures):
- No retry
- Immediate error response

**Idempotency**:
- All API operations are idempotent using correlation_id
- Duplicate requests within 5 minutes return cached response
- DynamoDB conditional writes prevent duplicate processing

### Graceful Degradation

**RAG Engine Failure**:
- Fallback to cached scheme results (if available)
- Return simplified keyword-based search results
- Display degraded service notice to users

**AI Inference Failure**:
- Grievance Formatter: Return template-based format without tone normalization
- Voice Interface: Fall back to text-only mode
- Display degraded service notice

**Voice Service Failure**:
- Automatic fallback to text input after 3 failed attempts
- Clear user notification of mode switch
- Session context preserved

**Database Timeout**:
- Return cached data if available (API Gateway cache)
- Return HTTP 503 with Retry-After header
- Log timeout for investigation

## Testing Strategy

### Dual Testing Approach

The platform employs both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**:
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions (invalid inputs, missing data, timeouts)
- Integration points between components
- Mock external dependencies (Bedrock, Transcribe, Polly)

**Property-Based Tests**:
- Universal properties that hold for all inputs
- Randomized input generation for comprehensive coverage
- Minimum 100 iterations per property test
- Each test references its design document property
- Tag format: `Feature: bharat-ai-platform, Property {number}: {property_text}`

### Property-Based Testing Configuration

**Framework**: Hypothesis (Python)

**Configuration**:
```python
from hypothesis import given, settings, strategies as st

@settings(max_examples=100, deadline=5000)
@given(
    query=st.text(min_size=1, max_size=500),
    language=st.sampled_from(['hi', 'en', 'ta', 'te', 'bn', 'mr', 'gu', 'kn', 'ml', 'pa', 'or', 'as'])
)
def test_property_3_multilingual_rag_support(query, language):
    """
    Feature: bharat-ai-platform, Property 3: Multilingual RAG Support
    For any query in supported languages, RAG_Engine returns results without errors
    """
    response = rag_engine.search(query=query, language=language)
    assert response.status_code == 200
    assert response.json()['correlation_id'] is not None
```

### Test Coverage Requirements

**Unit Test Coverage**:
- Minimum 80% code coverage for business logic
- 100% coverage for error handling paths
- All edge cases documented and tested

**Property Test Coverage**:
- All 23 correctness properties implemented as property tests
- Each property test runs minimum 100 iterations
- Property tests cover all major features

**Integration Test Coverage**:
- End-to-end workflows (scheme discovery → eligibility → checklist)
- Multi-step workflow execution
- Voice-to-text-to-voice round trips
- Error recovery scenarios

### Load Testing

**Tools**: Locust (Python-based load testing)

**Scenarios**:
1. **Baseline Load**: 1,000 concurrent users, 10 minutes
2. **Peak Load**: 10,000 concurrent users, 10 minutes
3. **Spike Test**: 0 → 5,000 users in 1 minute
4. **Endurance Test**: 5,000 concurrent users, 2 hours

**Success Criteria**:
- p95 latency SLOs maintained under baseline and peak load
- Error rate < 0.1% under baseline load
- Error rate < 1% under peak load
- No memory leaks during endurance test
- Auto-scaling completes within 2 minutes

## Scalability Strategy

### Horizontal Scaling

**Stateless Architecture**:
- All Lambda functions are stateless
- Session state stored in DynamoDB with TTL
- No local file system dependencies
- Enables horizontal scaling within AWS account limits

**AWS Account Quotas** (Mumbai region):
- Lambda concurrent executions: 1,000 (default), can request increase to 10,000
- API Gateway requests/second: 10,000 (default), can request increase
- DynamoDB throughput: Unlimited (on-demand mode)
- Bedrock transactions/second: 100 (default), can request increase to 1,000
- OpenSearch OCUs: 10 (default), can request increase

**Scaling Plan**:
- **Phase 1** (0-10K concurrent users): Default quotas sufficient
- **Phase 2** (10K-50K concurrent users): Request Lambda limit increase to 5,000
- **Phase 3** (50K-100K concurrent users): Request Bedrock TPS increase to 500, OpenSearch OCU increase to 20

**Auto-Scaling Configuration**:

**Lambda**:
- Provisioned concurrency: 50 (warm instances for critical functions)
- Reserved concurrency: 1,000 (max concurrent executions, prevents runaway costs)
- Auto-scaling: Automatic based on invocation rate
- Cold start mitigation: 
  - Container image caching in ECR
  - Provisioned concurrency for RAG and Voice functions
  - Lambda SnapStart for Java functions (if used)
  - Estimated cold start: 3-10 seconds (within acceptable range per requirements)

**DynamoDB**:
- Capacity mode: On-demand (automatic scaling)
- No manual configuration needed
- Scales to handle any request rate

**API Gateway**:
- Throttling: 10,000 requests/second (account limit)
- Burst: 5,000 requests
- Auto-scaling: Automatic (managed service)
- Request queue: SQS for overflow handling

**OpenSearch Serverless**:
- OCU (OpenSearch Compute Units): Auto-scaling from 2 to 10 OCUs
- Throughput: ~1,000 queries/second at 10 OCUs
- Bottleneck mitigation: 
  - Query queue with SQS if throughput exceeded
  - Fallback to cached results
  - Fallback to DynamoDB keyword search
- Storage: Automatic scaling

**Bedrock**:
- Transactions per second: 100 (default), request increase to 1,000 for production
- Throttling: Exponential backoff with 3 retries
- Fallback: Return cached responses if Bedrock unavailable
- Token limits: 4096 input, 2048 output (enforced per request)

### Vertical Scaling

**Lambda Memory Configuration**:
- RAG Engine: 3008 MB (for embedding generation, 2 vCPUs)
- Eligibility Assessor: 512 MB (rule evaluation, 0.5 vCPUs)
- Document Generator: 1024 MB (PDF generation, 1 vCPU)
- Grievance Formatter: 1024 MB (AI inference, 1 vCPU)
- Workflow Orchestrator: 512 MB (state management, 0.5 vCPUs)
- Voice Interface: 2048 MB (audio processing, 1.5 vCPUs)

**Rationale**: Memory allocation directly impacts CPU allocation in Lambda. Higher memory = faster execution = lower latency.

### Caching Strategy

**API Gateway Cache**:
- TTL: 3600 seconds (1 hour)
- Cache key: Query + language
- Cache size: 10 GB
- Invalidation: EventBridge event on scheme data update
- Hit rate target: 60% (reduces DynamoDB and Bedrock calls)

**Application-Level Cache**:
- Scheme metadata: In-memory cache in Lambda (5-minute TTL)
- Eligibility rules: In-memory cache in Lambda (10-minute TTL, invalidated on S3 change event)
- Workflow definitions: In-memory cache in Lambda (15-minute TTL)

**CDN Cache (CloudFront)**:
- Static assets: 24-hour TTL
- API responses: No caching (dynamic content)

### Database Optimization

**DynamoDB**:
- Partition key design: session_id (high cardinality, UUID)
- TTL: Automatic deletion after 30 minutes
- Point-in-time recovery: Enabled
- Encryption: AWS-managed KMS keys
- Global tables: Not used (single-region for MVP)

**OpenSearch**:
- Index sharding: 3 shards per index
- Replica count: 1 (for availability)
- Refresh interval: 30 seconds
- Query optimization: Filter before aggregation
- Index alias strategy: Blue-green for zero-downtime updates

**S3**:
- Storage class: S3 Standard for active data
- Lifecycle policy: Transition to S3 IA after 90 days
- Versioning: Enabled for scheme data and configs
- Intelligent-Tiering: Enabled for analytics data

## Cost Optimization Strategy

### Cost Breakdown (Estimated Monthly)

**Assumptions**:
- 100,000 sessions/month
- Average session: 3 RAG queries + 1 eligibility check + 1 document checklist
- RAG query: 500 input tokens (query + context), 200 output tokens
- Eligibility: No AI inference (rule-based only)
- Document checklist: 300 input tokens, 500 output tokens (template generation)
- 20% voice usage: 20,000 sessions with voice
- Average voice session: 2 minutes transcription, 1 minute synthesis

**Detailed Cost Calculation**:

| Service | Usage | Unit Cost | Monthly Cost |
|---------|-------|-----------|--------------|
| **Lambda** | | | |
| - Compute | 500,000 invocations × 1GB-sec avg | ₹0.0000167/GB-sec | ₹835 |
| - Requests | 500,000 requests | ₹0.002/10K requests | ₹100 |
| **API Gateway** | 500,000 requests | ₹0.035/10K requests | ₹1,750 |
| **DynamoDB** | | | |
| - Writes | 500,000 writes | ₹0.125/100K writes | ₹625 |
| - Reads | 1,000,000 reads | ₹0.025/100K reads | ₹250 |
| **S3** | | | |
| - Storage | 100 GB | ₹0.023/GB | ₹230 |
| - Requests | 1,000,000 GET | ₹0.004/10K | ₹400 |
| **Bedrock (Claude Instant)** | | | |
| - Input tokens | 300K sessions × 800 tokens | ₹0.0008/1K tokens | ₹19,200 |
| - Output tokens | 300K sessions × 700 tokens | ₹0.0024/1K tokens | ₹50,400 |
| **OpenSearch Serverless** | | | |
| - OCU hours | 4 OCUs × 730 hours | ₹10/OCU-hour | ₹29,200 |
| - Storage | 100 GB | ₹0.024/GB | ₹240 |
| **Transcribe** | 40,000 minutes (20K sessions × 2 min) | ₹0.06/minute | ₹2,400 |
| **Polly** | 20M characters (20K sessions × 1K chars) | ₹0.004/1K chars | ₹800 |
| **CloudWatch** | Logs (50 GB), metrics, alarms | Estimated | ₹2,000 |
| **Step Functions** | 100,000 workflows × 10 transitions | ₹0.025/1K transitions | ₹250 |
| **Data Transfer** | 500 GB out | ₹0.09/GB | ₹4,500 |
| **Total** | | | **₹113,180** |

**Per-Session Cost**: ₹1.13

**Cost Sensitivity Analysis**:

| Sessions/Month | Total Cost | Per-Session Cost | Notes |
|----------------|------------|------------------|-------|
| 10,000 | ₹21,000 | ₹2.10 | High fixed costs (OpenSearch) |
| 100,000 | ₹113,000 | ₹1.13 | Current estimate |
| 1,000,000 | ₹950,000 | ₹0.95 | Economies of scale |
| 10,000,000 | ₹8,500,000 | ₹0.85 | Bedrock volume discounts |

**Cost Drivers**:
1. **Bedrock (61%)**: ₹69,600 - Largest cost component
2. **OpenSearch (26%)**: ₹29,440 - Fixed cost regardless of usage
3. **API Gateway (2%)**: ₹1,750
4. **Other (11%)**: ₹12,390

**Bedrock Token Worst-Case Bounding**:
- Maximum tokens per request: 4096 input + 2048 output = 6144 tokens
- Worst-case cost per request: ₹0.0008 × 4.096 + ₹0.0024 × 2.048 = ₹0.0082
- Monthly budget for Bedrock: ₹70,000
- Maximum Bedrock requests per month: ₹70,000 / ₹0.0082 = 8.5M requests
- Circuit breaker: Stop Bedrock inference if monthly spend exceeds ₹70,000

### Cost Optimization Techniques

**1. Compute Optimization**:
- ARM64 Graviton2 processors (20% cost reduction)
- Right-sized Lambda memory allocation
- Provisioned concurrency only for critical functions (50 instances, not 1000)
- Batch processing for analytics

**2. Storage Optimization**:
- S3 Intelligent-Tiering for analytics data
- DynamoDB on-demand capacity (pay per request)
- Lifecycle policies for old data (transition to Glacier after 90 days)
- Compression for logs and analytics (gzip)

**3. AI Inference Optimization**:
- Token limit enforcement (4096 input, 2048 output)
- Prompt optimization to reduce token usage (concise prompts)
- Caching for repeated queries (60% cache hit rate target)
- Use Claude Instant (cheaper) instead of Claude 2 where acceptable
- Batch inference where possible (not applicable for real-time)

**4. Network Optimization**:
- CloudFront CDN for static assets
- API Gateway caching (60% query reduction target)
- VPC endpoints for AWS service communication (no data transfer costs)
- Compress API responses (gzip)

**5. Monitoring Optimization**:
- Log retention: 90 days (balance cost vs compliance)
- Metric resolution: 1-minute (standard resolution, not high-resolution)
- Alarm evaluation: 5-minute periods
- X-Ray sampling: 10% of requests (not 100%)

**6. OpenSearch Optimization**:
- Start with 2 OCUs, scale to 4 OCUs only when needed
- Consider DynamoDB with vector search for MVP (eliminates ₹29K/month fixed cost)
- Evaluate pgvector on Aurora Serverless as alternative

### Cost Guardrails

**Real-Time Monitoring**:
- CloudWatch dashboard with cost metrics updated hourly
- Daily budget: ₹3,800 (₹113,000 / 30 days)
- Warning alert at 80% of daily budget (₹3,040)
- Critical alert at 100% of daily budget (₹3,800)

**Cost-Saving Mode** (triggered at 100% daily budget):
- Reduce API Gateway cache TTL from 3600s to 1800s
- Reduce rate limits from 100 to 50 requests/minute per IP
- Disable non-critical analytics processing (batch jobs)
- Increase batch sizes for async processing
- Maintain p95 latency SLOs (p99 may degrade to 6 seconds)
- Do NOT disable core features (RAG, eligibility, voice)

**Hard Monthly Cap** (triggered at 120% monthly budget = ₹135,000):
- Stop Bedrock inference for non-critical features (grievance tone normalization)
- Return cached responses only for RAG queries
- Disable voice synthesis (transcription continues)
- Display "high load" notice to users
- Alert operations team for immediate action
- Resume normal operation when monthly spend drops below 100%

**Cost Allocation Tags**:
- Environment: production | staging | development
- Feature: rag | eligibility | document | grievance | workflow | voice
- Cost Center: platform | ai | storage | network

**Monthly Cost Review**:
- Automated report generated on 1st of each month
- Variance analysis vs budget
- Cost optimization recommendations
- Forecast for next month based on growth trends

## Security Architecture

### Defense-in-Depth Model

**Layer 1: Network Security**
- **VPC Strategy**: Lambda functions do NOT run in VPC (Bedrock, DynamoDB, S3 are public AWS services)
- **VPC Endpoints**: Not required for serverless services
- **Security Groups**: Not applicable (no VPC)
- **AWS WAF**: Attached to API Gateway for protection
- **AWS Shield Standard**: Automatic DDoS protection (free tier)

**Layer 2: Application Security**
- **AWS WAF Rules**:
  - SQL injection protection (AWS Managed Rule: SQLiRuleSet)
  - XSS protection (AWS Managed Rule: XSSRuleSet)
  - Rate limiting: 100 requests/5 minutes per IP
  - Geographic blocking: Optional (can restrict to India only)
- **API Gateway**: 
  - Request validation using OpenAPI 3.0 schemas
  - Throttling: 100 requests/minute per IP
  - API keys for third-party integrations
- **Input Sanitization**: 
  - Max input length: 500 characters for queries, 2000 for grievances
  - Allowed characters: Alphanumeric + basic punctuation (.,!?-')
  - Remove special tokens: <|endoftext|>, [INST], etc.
- **Output Encoding**: HTML entity encoding for web responses

**Layer 3: Data Security**
- **Encryption in Transit**: TLS 1.3 for all API endpoints
- **Encryption at Rest**: 
  - S3: SSE-S3 (AES-256)
  - DynamoDB: AWS-managed KMS keys
  - OpenSearch: AWS-managed encryption
- **KMS Key Separation**:
  - Key 1: DynamoDB encryption
  - Key 2: S3 sensitive data (configs, rules)
  - Key 3: CloudWatch Logs encryption
  - Rationale: Separate keys for different data classifications
- **No PII Persistence**: Zero-trust data model
- **Session Data**: TTL-based automatic deletion after 30 minutes

**Layer 4: Identity and Access Management**
- **IAM Roles**: Least privilege principle
  - Lambda execution role: Access only to required services
  - Step Functions role: Invoke Lambda, write logs
  - Glue role: Read S3, write OpenSearch
- **IAM Permission Boundaries**:
  - Boundary policy attached to all Lambda roles
  - Prevents privilege escalation
  - Blocks access to IAM, Organizations, Billing
- **MFA**: Required for all admin access (AWS Console, CLI)
- **API Keys**: 
  - Rotated every 90 days
  - Stored in Secrets Manager
  - Automatic rotation using Lambda function
- **OAuth 2.0**: Third-party integrations use OAuth 2.0 with JWT tokens

**Layer 5: AI Security**
- **Bedrock Guardrails**:
  - Content filtering: Block harmful content (hate, violence, sexual)
  - PII detection: Redact PII in inputs and outputs
  - Topic blocking: Block off-topic queries (politics, religion)
  - Word filtering: Block profanity and sensitive terms
- **Prompt Injection Mitigation**:
  - Input validation: Remove system prompts, special tokens
  - Context filtering: Limit context to indexed scheme corpus only
  - Output validation: Verify outputs are grounded in source documents
- **Token Limits**: 4096 input, 2048 output (prevents abuse)

**Layer 6: Monitoring and Response**
- **CloudWatch Logs**: All security events logged
- **AWS GuardDuty**: Threat detection (enabled)
- **AWS Inspector**: Vulnerability scanning (weekly)
- **Incident Response**: 
  - Automated runbooks in Systems Manager
  - SNS notifications to security team
  - Automatic IP blocking for repeated violations

### Zero-PII Architecture

**Design Principles**:
1. **No PII Collection**: System never asks for names, addresses, phone numbers, email, Aadhaar
2. **Ephemeral Sessions**: All session data deleted after 30 minutes
3. **In-Memory Processing**: User responses processed in-memory only (Lambda execution context)
4. **Anonymized Analytics**: All analytics aggregated and anonymized
5. **Redaction**: Accidental PII redacted from logs using pattern matching

**PII Redaction Patterns** (applied to all logs before persistence):
- Phone numbers: `\d{10}` → `[PHONE_REDACTED]`
- Email: `[\w\.-]+@[\w\.-]+\.\w+` → `[EMAIL_REDACTED]`
- Aadhaar: `\d{4}\s\d{4}\s\d{4}` → `[AADHAAR_REDACTED]`
- Names: NER-based detection using spaCy → `[NAME_REDACTED]`
- Addresses: Pattern matching for common address formats → `[ADDRESS_REDACTED]`

**Session Data Model** (DynamoDB):
```json
{
  "session_id": "uuid",
  "workflow_id": "string (optional)",
  "language": "string",
  "created_at": "number (Unix timestamp)",
  "expires_at": "number (Unix timestamp, +30 minutes)",
  "last_activity": "number (Unix timestamp)"
}
```
**Note**: No user responses, no PII, only workflow metadata.

**Step Functions State** (execution context, not persisted):
- User responses stored temporarily in Step Functions execution context
- Execution context purged after 90 days (AWS default)
- PII redaction applied before logging to CloudWatch

### Secrets Management

**AWS Secrets Manager**:
- API keys for third-party integrations
- Database credentials (if any)
- Encryption keys for application-level encryption

**Automatic Rotation**:
- Rotation schedule: Every 90 days
- Lambda function performs rotation
- Zero-downtime rotation using versioning
- Notification to security team on rotation

**Access Control**:
- IAM policies restrict access to specific secrets
- Secrets tagged by environment and feature
- Audit logging for all secret access

### Compliance

**Data Residency**:
- All data stored in AWS India regions (Mumbai ap-south-1, Hyderabad ap-south-2)
- No cross-border data transfer
- Bedrock models hosted in India region

**Audit Logging**:
- All admin actions logged with user ID, timestamp, action, resource
- Logs retained for 7 years (compliance requirement)
- Immutable audit trail using S3 Object Lock (Governance mode)
- Audit log bucket: Versioning enabled, MFA delete enabled

**Security Scanning**:
- Weekly vulnerability scans using AWS Inspector
- Critical vulnerabilities: 72-hour SLA for remediation
- High vulnerabilities: 7-day SLA for remediation
- Medium/Low vulnerabilities: 30-day SLA for remediation

**Penetration Testing**:
- Annual penetration testing by third-party security firm
- Scope: API endpoints, authentication, authorization, data protection
- Remediation plan for identified vulnerabilities

## Monitoring and Analytics

### Observability Stack

**Logs**: CloudWatch Logs
- Structured JSON format
- Correlation ID propagation
- 90-day retention
- CloudWatch Logs Insights for querying

**Metrics**: CloudWatch Metrics
- Custom metrics: Business, technical, AI, cost
- 1-minute resolution
- 15-month retention
- CloudWatch dashboards for visualization

**Traces**: AWS X-Ray
- Distributed tracing across all services
- Service map visualization
- Latency analysis
- Error analysis
- **Sampling Strategy**: 
  - Sample rate: 10% of requests (reduces cost)
  - Always sample: Errors, latency > 5 seconds
  - Reservoir: 1 request/second (ensures minimum sampling)
  - Cost: ~₹200/month (vs ₹2,000/month for 100% sampling)

### Key Metrics

**Business Metrics**:
- `scheme_discovery_rate`: Schemes discovered per session
- `eligibility_completion_rate`: Eligibility checks completed / started
- `workflow_completion_rate`: Workflows completed / started
- `grievance_usage_rate`: Grievances formatted per session
- `voice_usage_rate`: Voice interactions / total interactions

**Technical Metrics**:
- `api_latency_p50`, `api_latency_p95`, `api_latency_p99`: API response times
- `lambda_duration`: Function execution time
- `lambda_cold_start_duration`: Cold start time
- `error_rate`: Errors / total requests
- `throttle_rate`: Throttled requests / total requests

**AI Metrics**:
- `rag_relevance_score`: Average relevance score
- `rag_retrieval_precision_k5`: Precision at k=5
- `prompt_tokens`: Input tokens per request
- `response_tokens`: Output tokens per request
- `ai_inference_latency`: AI model inference time

**Cost Metrics**:
- `cost_per_request`: Total cost / requests
- `cost_per_session`: Total cost / sessions
- `cost_by_service`: Cost breakdown by AWS service
- `cost_by_feature`: Cost breakdown by feature

### Alerting

**SLO-to-Alert Mapping**:

| SLO | Metric | Threshold | Evaluation Period | Datapoints | Severity | Action |
|-----|--------|-----------|-------------------|------------|----------|--------|
| 99.9% uptime | Error rate | > 0.1% | 5 minutes | 1 of 1 | Critical | PagerDuty |
| p95 latency < 2.5s | API latency p95 | > 2.5s | 10 minutes | 2 of 2 | Warning | Email |
| p99 latency < 4s | API latency p99 | > 4s | 5 minutes | 1 of 1 | Critical | PagerDuty |
| RAG p95 < 2s | RAG latency p95 | > 2s | 10 minutes | 2 of 2 | Warning | Email |
| Cost < ₹3,800/day | Daily cost | > ₹3,040 (80%) | 1 hour | 1 of 1 | Warning | Email |
| Cost < ₹3,800/day | Daily cost | > ₹3,800 (100%) | 1 hour | 1 of 1 | Critical | PagerDuty |
| Bedrock TPS | Throttle rate | > 5% | 5 minutes | 1 of 1 | Warning | Email |
| OpenSearch health | Cluster status | Red | 1 minute | 1 of 1 | Critical | PagerDuty |

**CloudWatch Alarm Configuration**:

**Critical Alerts** (PagerDuty, immediate response):
```json
{
  "AlarmName": "BharatAI-HighErrorRate",
  "MetricName": "ErrorRate",
  "Namespace": "BharatAI/API",
  "Statistic": "Average",
  "Period": 300,
  "EvaluationPeriods": 1,
  "Threshold": 0.1,
  "ComparisonOperator": "GreaterThanThreshold",
  "TreatMissingData": "notBreaching",
  "ActionsEnabled": true,
  "AlarmActions": ["arn:aws:sns:ap-south-1:ACCOUNT:pagerduty-critical"]
}
```

**Warning Alerts** (Email, 30-minute response):
```json
{
  "AlarmName": "BharatAI-HighLatencyP95",
  "MetricName": "LatencyP95",
  "Namespace": "BharatAI/API",
  "Statistic": "Average",
  "Period": 600,
  "EvaluationPeriods": 2,
  "Threshold": 2.5,
  "ComparisonOperator": "GreaterThanThreshold",
  "TreatMissingData": "notBreaching",
  "ActionsEnabled": true,
  "AlarmActions": ["arn:aws:sns:ap-south-1:ACCOUNT:ops-team-email"]
}
```

**Info Alerts** (Slack, no SLA):
- New deployment completed
- Configuration change applied
- Scheduled maintenance starting
- Daily cost report

### Dashboards

**Executive Dashboard**:
- Total sessions today/week/month
- Schemes discovered
- Citizens assisted
- Cost per session
- Availability %

**Operations Dashboard**:
- Request rate (requests/second)
- Error rate (%)
- Latency percentiles (p50, p95, p99)
- Lambda concurrency
- DynamoDB consumed capacity

**AI Dashboard**:
- RAG relevance score
- Token usage (input/output)
- AI inference latency
- Model version distribution (A/B tests)
- Grounding violations (if any)

**Cost Dashboard**:
- Cost per hour/day/month
- Cost by service
- Cost by feature
- Budget utilization %
- Cost forecast

## Disaster Recovery

### Backup Strategy

**Configuration Data** (S3):
- Versioning: Enabled
- Replication: Cross-region replication to ap-south-2 (Hyderabad) - **Manual setup required**
- Backup frequency: Continuous (versioning)
- Retention: 30 days for versions, indefinite for current
- Recovery: Restore from version ID or replicated bucket

**Scheme Data** (S3):
- Versioning: Enabled
- Replication: Cross-region replication to ap-south-2 (Hyderabad) - **Manual setup required**
- Backup frequency: Continuous (versioning)
- Retention: Indefinite (compliance requirement)
- Recovery: Restore from version ID or replicated bucket

**Session Data** (DynamoDB):
- Point-in-time recovery: Enabled (restores to any point in last 35 days)
- Backup frequency: Continuous
- Retention: 35 days
- **Note**: Sessions expire after 30 minutes, so recovery rarely needed
- **No cross-region replication for MVP** (DynamoDB global tables add complexity and cost)

**Embeddings** (OpenSearch Serverless):
- Snapshot frequency: Daily (automated)
- Retention: 7 days
- Storage: S3 in same region
- **No cross-region replication** (OpenSearch Serverless doesn't support cross-region snapshots natively)
- Recovery: Restore from snapshot or regenerate from scheme data (1-hour process)

**AI Configurations** (S3):
- Versioning: Enabled
- Replication: Cross-region replication to ap-south-2 - **Manual setup required**
- Backup frequency: Continuous
- Retention: Indefinite
- Recovery: Restore from version ID or replicated bucket

### Failover Strategy

**Architecture**: **Single-Region for MVP** (Multi-region adds significant complexity)

**Primary Region**: ap-south-1 (Mumbai)
**Secondary Region**: ap-south-2 (Hyderabad) - **Passive standby, manual failover only**

**Rationale for Single-Region MVP**:
- 99.9% uptime SLO achievable with single region (3 AZs)
- Multi-region adds complexity: Cross-region replication, data consistency, cost
- Manual failover acceptable for MVP (10-minute RTO target)
- Can upgrade to active-passive or active-active post-MVP

**Failover Triggers** (Manual decision):
- Regional outage confirmed by AWS Health Dashboard
- Availability < 95% for 10 minutes
- Manual failover decision by operations team

**Manual Failover Process** (Target RTO: 10 minutes):
1. **Confirm outage**: Check AWS Health Dashboard, verify primary region unavailable
2. **Update Route 53**: Change DNS A record to point to secondary region API Gateway (TTL: 60 seconds)
3. **Deploy Lambda functions**: Deploy pre-built Lambda deployment packages to secondary region (2 minutes)
4. **Restore data**: 
   - S3: Data already replicated (if cross-region replication configured)
   - DynamoDB: Accept data loss (sessions expire in 30 minutes anyway)
   - OpenSearch: Restore from snapshot or regenerate embeddings (1 hour)
5. **Warm up Lambda**: Invoke Lambda functions to trigger cold starts (1 minute)
6. **Verify health**: Run smoke tests on secondary region (2 minutes)
7. **Monitor**: Watch CloudWatch metrics for errors and latency

**Data Loss (RPO)**:
- Configuration data: 0 (synchronous replication if configured)
- Scheme data: 0 (synchronous replication if configured)
- Session data: Up to 30 minutes (acceptable - sessions expire anyway)
- Analytics data: Up to 5 minutes (acceptable loss)
- Embeddings: Up to 24 hours (can regenerate in 1 hour)

**Data Consistency Tradeoffs**:
- S3 cross-region replication: Eventually consistent (typically < 15 minutes)
- DynamoDB global tables: Eventually consistent (typically < 1 second) - **Not used for MVP**
- Acceptable tradeoff: Slight staleness in secondary region vs complexity

**Bedrock Region Fallback**:
- Bedrock is regional service (no automatic failover)
- **Fallback strategy**: 
  - If Mumbai Bedrock unavailable, use Hyderabad Bedrock endpoint
  - Requires code change to switch endpoint
  - Manual process (not automated)
- **Alternative**: Return cached responses or simplified rule-based responses

**OpenSearch Cross-Region Strategy**:
- OpenSearch Serverless doesn't support cross-region replication natively
- **Strategy**: 
  - Daily snapshots to S3
  - S3 cross-region replication to secondary region
  - Restore from snapshot in secondary region (manual, 30-minute process)
- **Alternative**: Regenerate embeddings from scheme data (1-hour process)

### Disaster Recovery Testing

**Quarterly DR Drills**:
1. **Simulate primary region failure**: Disable primary region resources (staging environment only)
2. **Execute manual failover**: Follow runbook step-by-step
3. **Verify all services operational**: Run smoke tests, check dashboards
4. **Measure actual RTO and RPO**: Document time taken for each step
5. **Document lessons learned**: Update runbook with improvements
6. **Restore primary region**: Fail back to primary region

**Runbook Structure**:
- **Title**: Disaster Recovery Runbook - Regional Failover
- **Purpose**: Restore service in secondary region after primary region outage
- **Prerequisites**: Access to AWS Console, Route 53, deployment packages
- **Steps**: Detailed step-by-step instructions with screenshots
- **Rollback**: Steps to fail back to primary region
- **Contacts**: Operations team, AWS support, management
- **Last Updated**: Date of last DR drill

**Runbook Maintenance**:
- Stored in Confluence (version-controlled)
- Updated after each DR drill
- Reviewed quarterly
- Accessible to all operations team members

### High Availability (Single-Region)

**Multi-AZ Deployment**:
- Lambda: Automatically deployed across 3 AZs in Mumbai region
- DynamoDB: Automatically replicated across 3 AZs
- S3: Automatically replicated across 3 AZs
- OpenSearch Serverless: Automatically deployed across 3 AZs
- API Gateway: Automatically deployed across 3 AZs

**Availability Calculation**:
- Single AZ availability: 99.5%
- Multi-AZ availability: 99.99% (3 AZs)
- Target: 99.9% monthly uptime (achievable with multi-AZ)

**Failure Scenarios**:
- **Single AZ failure**: Automatic failover to other AZs (< 1 minute)
- **Service degradation**: Circuit breaker isolates failures, graceful degradation
- **Regional outage**: Manual failover to secondary region (10-minute RTO)

### Backup Verification

**Monthly Backup Tests**:
- Restore random S3 object from backup
- Restore DynamoDB table from point-in-time recovery
- Restore OpenSearch snapshot
- Verify data integrity
- Document results

**Backup Monitoring**:
- CloudWatch alarms for failed backups
- SNS notifications to operations team
- Weekly backup status report

## Deployment Strategy

### CI/CD Pipeline

**Tools**: AWS CodePipeline, CodeBuild, CodeDeploy

**Stages**:
1. **Source**: GitHub repository (main branch)
2. **Build**: CodeBuild compiles Lambda functions, runs unit tests
3. **Test**: Deploy to staging, run integration tests and property tests
4. **Approval**: Manual approval for production deployment
5. **Deploy**: Blue-green deployment to production
6. **Monitor**: Automated rollback if error rate > 1%

**Deployment Frequency**: Daily (for non-breaking changes)

### Blue-Green Deployment

**Process**:
1. Deploy new version to "green" environment
2. Run smoke tests on green environment
3. Shift 10% traffic to green (canary)
4. Monitor for 10 minutes
5. If healthy, shift 50% traffic
6. Monitor for 10 minutes
7. If healthy, shift 100% traffic
8. Keep blue environment for 1 hour (rollback window)
9. Decommission blue environment

**Rollback**:
- Automated: If error rate > 1% or latency > 2x baseline
- Manual: Admin decision
- Rollback time: < 5 minutes (shift traffic back to blue)

### Infrastructure as Code

**Tool**: AWS CDK (Python)

**Structure**:
```
infrastructure/
  stacks/
    api_gateway_stack.py
    lambda_stack.py
    database_stack.py
    ai_stack.py
    monitoring_stack.py
  app.py
  cdk.json
```

**Benefits**:
- Version-controlled infrastructure
- Reproducible deployments
- Automated testing of infrastructure changes
- Drift detection

## Extensibility

### Plugin Architecture

**New Assistance Types**:
- Implement `AssistancePlugin` interface
- Register plugin in plugin registry (S3)
- Deploy as independent Lambda function
- No changes to core RAG or workflow components

**Plugin Interface**:
```python
class AssistancePlugin:
    def get_name(self) -> str:
        """Return plugin name"""
        pass
    
    def get_version(self) -> str:
        """Return plugin version (semver)"""
        pass
    
    def process(self, input_data: dict) -> dict:
        """Process assistance request"""
        pass
    
    def get_schema(self) -> dict:
        """Return OpenAPI schema for plugin"""
        pass
```

### Language Addition

**Process**:
1. Add language code to `supported_languages.json` in S3
2. Add language-specific voice models to configuration
3. Add language-specific embeddings (if needed)
4. No code changes required
5. Deploy configuration update

### New Data Sources

**ETL Pipeline** (AWS Glue):
1. Extract: Fetch data from new source (API, database, file)
2. Transform: Convert to standard scheme format (JSON)
3. Load: Upload to S3 schemes bucket
4. Trigger: EventBridge event triggers re-indexing
5. RAG Engine automatically picks up new schemes

### API Versioning

**Strategy**: URL-based versioning (`/api/v1/`, `/api/v2/`)

**Backward Compatibility**:
- v1 maintained for 12 months after v2 release
- Deprecation warnings in v1 responses
- Migration guide provided
- Breaking changes only in major versions

**Version Lifecycle**:
- v1.0.0: Initial release
- v1.1.0: Backward-compatible additions
- v1.2.0: Backward-compatible changes
- v2.0.0: Breaking changes (new major version)


## Architectural Guarantees

### State Ownership Boundaries

**Step Functions Execution Context** (temporary, in-memory during execution):
- User responses to workflow questions
- Workflow progress state (current_step, context, history)
- Branching decisions
- **Lifetime**: Active workflow only (max 30 minutes)
- **Persistence**: Execution history for 90 days, then purged
- **Zero-PII enforcement**: PII redaction before CloudWatch logging

**DynamoDB** (ephemeral, TTL-based):
- session_id → workflow_execution_arn mapping only
- Session metadata: language, created_at, expires_at
- **NO user responses, NO PII**
- **Lifetime**: 30 minutes (TTL-based automatic deletion)
- **Purpose**: Enable workflow resumption within session boundary

**S3** (persistent):
- Scheme corpus (source of truth)
- Embeddings (derived, regenerable from scheme corpus)
- AI configurations (versioned)
- Workflow definitions (versioned)
- **NO user data, NO PII**

**Idempotency Guarantee**:
- All API operations use correlation_id for idempotency
- Duplicate requests within 5 minutes return cached response (API Gateway cache)
- DynamoDB conditional writes prevent duplicate session creation
- Step Functions execution ARN prevents duplicate workflow starts

**Divergence Prevention**:
- Embeddings regenerated from scheme corpus (deterministic with same model version)
- Workflow definitions versioned in S3 (immutable versions)
- AI configurations versioned in S3 (immutable versions)
- No manual data entry - all data derived from source of truth

### Degraded Mode Matrix

| Dependency Failure | Affected Features | Fallback Behavior | User-Visible Impact | SLO Impact |
|-------------------|-------------------|-------------------|---------------------|------------|
| **Bedrock unavailable** | RAG, Grievance formatting | Return cached responses (API Gateway cache) | Stale results, no tone normalization | p95 latency maintained, p99 may degrade to 6s |
| **OpenSearch unavailable** | RAG | Fallback to DynamoDB keyword search | Lower relevance, no semantic search | p95 latency maintained at 2.5s, relevance score drops |
| **DynamoDB unavailable** | Sessions, Eligibility rules | Return HTTP 503, retry after 30s | Service unavailable | SLO violated, availability drops |
| **S3 unavailable** | Scheme data, Configs | Return cached data (Lambda in-memory cache) | Stale data (up to 10 min old) | p95 latency maintained |
| **Transcribe unavailable** | Voice input | Automatic fallback to text input | Voice disabled, text-only mode | p95 latency maintained for text |
| **Polly unavailable** | Voice output | Return text response only | No voice synthesis | p95 latency maintained |
| **Step Functions unavailable** | Workflows | Return HTTP 503, retry after 30s | Workflows unavailable | SLO violated for workflows only |
| **API Gateway throttled** | All features | Return HTTP 429 with Retry-After header | Rate limited | SLO maintained for non-throttled requests |
| **Lambda throttled** | All features | Exponential backoff, SQS queue for async | Increased latency or queued | p99 latency may degrade to 8s |

### Latency Budget Breakdown (p95 Target: 2.5s)

**RAG Query Latency Budget**:
```
API Gateway:           50ms  (request validation, routing)
Lambda cold start:     0ms   (excluded from SLO, provisioned concurrency)
Lambda warm start:     10ms  (initialization)
Embedding generation:  800ms (Bedrock Titan Embeddings, 500 tokens)
OpenSearch query:      600ms (vector similarity search, k=10)
S3 scheme retrieval:   200ms (fetch top-5 scheme documents)
Lambda processing:     100ms (ranking, formatting)
API Gateway response:  50ms  (caching, compression)
Network overhead:      190ms (buffer for variability)
---
Total p95:            2000ms (2.0s, within 2.5s SLO)
```

**Eligibility Assessment Latency Budget**:
```
API Gateway:           50ms
Lambda warm start:     10ms
Rule retrieval (S3):   100ms (cached in-memory after first call)
Rule evaluation:       200ms (decision tree traversal, max 10 levels)
Response formatting:   50ms
API Gateway response:  50ms
Network overhead:      40ms
---
Total p95:            500ms (0.5s, within 3s SLO)
```

**p99 Latency Calculation**:
- p99 = p95 × 1.5 (empirical multiplier for tail latency)
- RAG p99: 2.0s × 1.5 = 3.0s (within 3s SLO)
- Eligibility p99: 0.5s × 1.5 = 0.75s (within 5s SLO)
- **SLO achievability**: Mathematically proven

### Cold Start Coverage Model

**Traffic Distribution**:
- Warm requests: 90% (served by provisioned concurrency or recently invoked functions)
- Cold requests: 10% (first request in session or after 15-minute idle)

**Provisioned Concurrency Allocation**:
- RAG Engine: 20 instances (handles 200 RPS warm)
- Voice Interface: 15 instances (handles 150 RPS warm)
- Eligibility Assessor: 5 instances (handles 50 RPS warm)
- Document Generator: 5 instances (handles 50 RPS warm)
- Grievance Formatter: 5 instances (handles 50 RPS warm)
- **Total**: 50 instances, ₹500/month cost

**Cold Start Impact**:
- Cold start latency: 3-10 seconds (container image loading)
- Affected requests: 10% of traffic
- User experience: First interaction may be slow, subsequent interactions fast
- **Acceptable per requirements**: SLOs exclude cold starts

**Provisioned Concurrency Strategy**:
- Provision for 10% of peak concurrent users (10K users → 1K provisioned)
- Cost-benefit: ₹500/month for 50 instances vs ₹5K/month for 500 instances
- Tradeoff: Accept 10% cold starts to reduce cost by 90%

### Vector Storage Strategy

**MVP Decision: OpenSearch Serverless**

**Decision Matrix**:

| Criterion | OpenSearch Serverless | DynamoDB Vector Search | Aurora pgvector |
|-----------|----------------------|------------------------|-----------------|
| Query latency | 600ms (p95) | 1200ms (p95) | 800ms (p95) |
| Cost (100K sessions) | ₹29K/month (fixed) | ₹8K/month (variable) | ₹15K/month (fixed) |
| Scalability | Auto-scaling (2-10 OCUs) | Unlimited (on-demand) | Manual scaling |
| Operational complexity | Low (managed) | Low (managed) | Medium (RDS management) |
| Vector dimensions | 1536 (Titan Embeddings) | 1536 | 1536 |
| **Decision** | **MVP choice** | Post-MVP evaluation | Not considered |

**Rationale**:
- OpenSearch provides lowest latency (600ms vs 1200ms)
- Fixed cost acceptable for MVP (₹29K/month)
- DynamoDB vector search evaluated post-MVP if cost becomes issue
- Break-even: ~300K sessions/month (DynamoDB becomes cheaper)

**Migration Strategy** (post-MVP):
- Embeddings source of truth: S3 (scheme_id → embedding.npy)
- Migration: Bulk load embeddings from S3 to DynamoDB
- Blue-green cutover: Update Lambda environment variable to switch backend
- Rollback: Revert environment variable to OpenSearch
- Zero downtime: Both backends can coexist during migration

**Deterministic Regeneration Guarantee**:
- Embeddings generated from scheme corpus using Bedrock Titan Embeddings
- Same input + same model version = same embedding (deterministic)
- Model version tracked in S3 metadata
- Regeneration process: Fetch scheme from S3 → Generate embedding → Store in vector backend
- Regeneration time: 1 hour for 10,000 schemes (100 schemes/minute)

### Circuit Breaker Design

**DynamoDB Table**: `circuit-breaker-state`

**Partition Key Design**:
- Partition key: `dependency_name` (e.g., "bedrock", "opensearch", "s3")
- Sort key: None (single item per dependency)
- **Avoids hot partitions**: Each dependency is separate partition

**Schema**:
```json
{
  "dependency_name": "bedrock",
  "state": "closed | open | half_open",
  "failure_count": 0,
  "last_failure_time": "ISO 8601 timestamp",
  "last_success_time": "ISO 8601 timestamp",
  "circuit_opened_at": "ISO 8601 timestamp (if open)",
  "ttl": "Unix timestamp (+1 hour)"
}
```

**Consistency Model**: **Eventual consistency** (acceptable)
- Circuit breaker state changes are not time-critical
- Eventual consistency reduces cost and latency
- Worst case: 1-2 seconds delay in circuit state propagation
- Impact: A few extra failed requests before circuit opens (acceptable)

**TTL and Reset Strategy**:
- TTL: 1 hour (automatic cleanup of old circuit state)
- Reset: Circuit automatically transitions to half-open after 30 seconds
- Half-open: Allow 1 test request, if success → closed, if failure → open for 60 seconds

**Hot Partition Mitigation**:
- Not applicable: Each dependency is separate partition
- Low write volume: Circuit state changes are infrequent (only on failures)
- DynamoDB on-demand capacity handles bursts automatically

### Threat Model

**Threat Actors**:
1. **Malicious users**: Attempt to abuse system for free AI inference
2. **Bots**: Automated scraping or DDoS attacks
3. **Insider threats**: Compromised admin credentials
4. **Nation-state actors**: Advanced persistent threats (APT)

**Abuse Scenarios**:

**1. AI Inference Abuse**:
- **Threat**: User sends maximum token requests repeatedly to exhaust budget
- **Mitigation**: 
  - Per-session token ceiling: 50,000 tokens (10 requests × 5,000 tokens)
  - Per-IP monthly token cap: 500,000 tokens
  - Hard monthly Bedrock budget: ₹70,000 (circuit breaker at limit)
- **Detection**: CloudWatch alarm if token usage > 80% of daily budget
- **Response**: Throttle IP to 10 requests/minute, require CAPTCHA
- **Residual risk**: Distributed attack from multiple IPs

**2. Rate Limit Bypass**:
- **Threat**: Attacker rotates IPs to bypass rate limits
- **Mitigation**:
  - AWS WAF rate limiting: 100 requests/5 minutes per IP
  - API Gateway throttling: 100 requests/minute per IP
  - Bedrock Guardrails: Block malicious prompts
- **Detection**: CloudWatch alarm if error rate > 5%
- **Response**: Enable AWS WAF geographic blocking (India only)
- **Residual risk**: VPN/proxy-based attacks

**3. Prompt Injection**:
- **Threat**: User injects malicious prompts to extract system prompts or bypass guardrails
- **Mitigation**:
  - Input validation: Max 500 characters, alphanumeric + basic punctuation
  - Bedrock Guardrails: Content filtering, PII detection, topic blocking
  - Context filtering: Remove system prompts, special tokens
- **Detection**: Bedrock Guardrails logs blocked prompts
- **Response**: Block IP after 3 guardrail violations
- **Residual risk**: Novel injection techniques

**4. PII Exfiltration**:
- **Threat**: Attacker attempts to extract PII from logs or analytics
- **Mitigation**:
  - Zero-PII architecture: No PII collected or stored
  - Log redaction: Pattern matching + NER before persistence
  - Analytics anonymization: Aggregated only, differential privacy
- **Detection**: Manual log audits quarterly
- **Response**: Incident response, log purge if PII found
- **Residual risk**: Redaction failure (pattern matching not 100%)

**5. Credential Compromise**:
- **Threat**: Admin credentials stolen, attacker gains AWS Console access
- **Mitigation**:
  - MFA required for all admin access
  - IAM permission boundaries prevent privilege escalation
  - CloudTrail logs all API calls
  - AWS GuardDuty detects anomalous behavior
- **Detection**: GuardDuty alerts on unusual API calls
- **Response**: Revoke credentials, rotate API keys, forensic investigation
- **Residual risk**: Sophisticated attacker with MFA bypass

**6. DDoS Attack**:
- **Threat**: Distributed denial of service overwhelms system
- **Mitigation**:
  - AWS Shield Standard (automatic DDoS protection)
  - CloudFront CDN (absorbs traffic spikes)
  - API Gateway throttling (10,000 RPS account limit)
  - Auto-scaling (Lambda, DynamoDB, OpenSearch)
- **Detection**: CloudWatch alarm if request rate > 10,000 RPS
- **Response**: Enable AWS Shield Advanced, contact AWS support
- **Residual risk**: Sophisticated Layer 7 DDoS

### Token Abuse & AI Cost Exhaustion Controls

**Per-Session Token Ceilings**:
- Maximum tokens per request: 4,096 input + 2,048 output = 6,144 tokens
- Maximum requests per session: 10 (enforced by session TTL and rate limiting)
- Maximum tokens per session: 10 × 6,144 = 61,440 tokens
- Cost per session (worst case): ₹0.0082 × 10 = ₹0.082

**Per-IP Monthly Token Caps**:
- Maximum sessions per IP per month: 1,000 (enforced by DynamoDB tracking)
- Maximum tokens per IP per month: 1,000 × 61,440 = 61.44M tokens
- Cost per IP per month (worst case): ₹0.082 × 1,000 = ₹82

**Abuse Detection Thresholds**:
- **Warning**: IP exceeds 500 sessions/month → Log and monitor
- **Throttle**: IP exceeds 800 sessions/month → Reduce rate limit to 10 requests/minute
- **Block**: IP exceeds 1,000 sessions/month → Return HTTP 429 for 24 hours

**AI Cost Exhaustion Circuit Breaker**:
- **Daily Bedrock budget**: ₹2,300 (₹70,000 / 30 days)
- **Warning alert**: 80% of daily budget (₹1,840) → Email to ops team
- **Critical alert**: 100% of daily budget (₹2,300) → PagerDuty, enable cost-saving mode
- **Hard stop**: 120% of daily budget (₹2,760) → Disable Bedrock inference for non-critical features
- **Cost-saving mode**:
  - Disable grievance tone normalization (rule-based formatting only)
  - Increase cache TTL to 7200 seconds (reduce Bedrock calls)
  - Return cached responses only for RAG queries
  - Display "high load" notice to users
- **Resume**: Next day at 00:00 UTC, reset budget and resume normal operation

**Token Usage Tracking**:
- DynamoDB table: `token-usage-tracking`
- Partition key: `ip_address` (anonymized to /24 subnet for privacy)
- Attributes: `session_count`, `total_tokens`, `last_updated`, `ttl` (30 days)
- Update: Increment on each Bedrock inference request
- Query: Check before processing request, enforce caps

**Monitoring**:
- CloudWatch metric: `TokenUsagePerIP` (custom metric)
- CloudWatch alarm: Alert if any IP exceeds 800 sessions/month
- Daily report: Top 10 IPs by token usage
- Weekly review: Identify abuse patterns, adjust thresholds

## Known Limitations (MVP)

1. **Single-region deployment**: No automatic multi-region failover (manual failover only, 10-minute RTO)
2. **Cold start latency**: First request in session may take 3-10 seconds (excluded from SLOs)
3. **OpenSearch fixed cost**: ₹29K/month regardless of usage (acceptable for MVP, evaluate alternatives post-MVP)
4. **Manual disaster recovery**: Failover requires manual intervention (automated failover post-MVP)
5. **Log redaction not 100%**: Pattern matching + NER may miss novel PII formats (residual risk accepted)
6. **Bedrock TPS limit**: 1,000 TPS with quota increase (sufficient for 10K concurrent users, request increase for growth)
7. **No active-active multi-region**: Single-region MVP for simplicity (multi-region post-MVP if needed)

## Future Scaling Roadmap (Post-MVP)

**Phase 1: 10K-50K concurrent users**
- Request Lambda concurrency increase to 5,000
- Request Bedrock TPS increase to 500
- Evaluate DynamoDB vector search to reduce OpenSearch cost
- Implement automated failover to secondary region

**Phase 2: 50K-100K concurrent users**
- Request Bedrock TPS increase to 1,000
- Request OpenSearch OCU increase to 20
- Implement active-passive multi-region with automated failover
- Add Redis cache layer for hot data

**Phase 3: 100K+ concurrent users**
- Evaluate active-active multi-region architecture
- Implement CDN caching for API responses
- Optimize Bedrock token usage with prompt compression
- Consider dedicated Bedrock provisioned throughput

## Technical Debt

1. **OpenSearch cost optimization**: Evaluate DynamoDB vector search or Aurora pgvector to reduce ₹29K/month fixed cost
2. **Manual failover**: Automate disaster recovery failover process
3. **Log redaction**: Improve PII detection with custom NER models
4. **Cold start optimization**: Implement Lambda SnapStart or reduce container image size
5. **Cost forecasting**: Implement ML-based cost forecasting for better budget planning
6. **A/B testing automation**: Automate statistical significance testing and configuration promotion
7. **Chaos engineering**: Implement automated chaos testing for resilience validation

## Risk Register (Top 10 Risks)

| Rank | Risk | Impact | Probability | Mitigation | Residual Risk |
|------|------|--------|-------------|------------|---------------|
| 1 | Bedrock TPS saturation | High | Medium | Throttling, fallback, SQS queue | Degraded UX during spikes |
| 2 | OpenSearch fixed cost | Medium | High | Evaluate alternatives post-MVP | High cost for low usage |
| 3 | Cold start latency | Medium | Medium | Provisioned concurrency (50 instances) | 10% of requests slow |
| 4 | Log redaction failure | High | Low | Pattern matching + NER | PII leak risk |
| 5 | Regional outage | High | Low | Manual failover (10 min RTO) | 10-min service disruption |
| 6 | AI inference abuse | Medium | Medium | Token caps, rate limiting | Distributed attacks |
| 7 | Prompt injection | Medium | Low | Bedrock Guardrails, input validation | Novel techniques |
| 8 | Cost overrun | Medium | Medium | Hard monthly cap, cost-saving mode | Feature degradation |
| 9 | DDoS attack | Medium | Low | AWS Shield, CloudFront, throttling | Sophisticated Layer 7 DDoS |
| 10 | Credential compromise | High | Low | MFA, IAM boundaries, GuardDuty | Sophisticated attacker |

**Risk Scoring**: Impact × Probability (High=3, Medium=2, Low=1)
