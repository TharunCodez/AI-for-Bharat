# Requirements Document: Bharat AI Platform

## Introduction

Bharat AI is a production-grade, AWS-native AI platform designed to democratize access to Indian government services through intelligent assistance. The platform provides multilingual voice and text interaction for scheme discovery, eligibility assessment, document preparation, and grievance formatting—while maintaining strict informational-only boundaries without handling application submissions or persisting personally identifiable information.

## Glossary

- **Platform**: The Bharat AI system as a whole
- **RAG_Engine**: Retrieval-Augmented Generation component for scheme discovery with grounding enforcement
- **Eligibility_Assessor**: Component that evaluates user eligibility using deterministic rule-based logic only
- **Document_Generator**: Component that creates document checklists
- **Grievance_Formatter**: Component that structures grievance submissions with authority mapping
- **Workflow_Orchestrator**: Stateless component managing multi-step assistance flows with branching logic
- **AI_Config_Manager**: Component managing AI model configurations, prompt versions, and A/B testing
- **Analytics_Engine**: Component tracking anonymized aggregated usage and impact metrics
- **Voice_Interface**: Speech-to-text and text-to-speech interaction layer
- **User_Session**: Temporary in-memory interaction context with zero PII persistence beyond session boundary
- **Scheme**: Government program or service
- **PII**: Personally Identifiable Information (names, addresses, phone numbers, email, Aadhaar, biometrics)
- **Rule_Engine**: Deterministic logic processor for eligibility evaluation without generative AI
- **Authority_Mapper**: Component mapping grievances to appropriate government departments
- **Cost_Monitor**: Component tracking and enforcing cost guardrails
- **Circuit_Breaker**: Failure isolation mechanism preventing cascade failures
- **Correlation_ID**: UUID for request tracing across distributed components
- **Session_Boundary**: 30-minute inactivity timeout after which all session data is purged from memory

## Functional Requirements

### Requirement 1: Government Scheme Discovery via RAG

**User Story:** As a citizen, I want to discover relevant government schemes through natural language queries, so that I can access benefits I'm eligible for.

#### Acceptance Criteria

1. WHEN a user submits a query in any supported language, THE RAG_Engine SHALL retrieve relevant schemes with p95 latency SLO of 2 seconds and p99 latency SLO of 3 seconds excluding Lambda cold starts
2. WHEN scheme results are returned, THE Platform SHALL include scheme name, description, eligibility criteria, application process, and last update timestamp in structured JSON format
3. WHEN multiple schemes match a query, THE RAG_Engine SHALL rank results by semantic relevance score between 0.0 and 1.0 using cosine similarity
4. THE RAG_Engine SHALL support queries in Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, and Assamese
5. WHEN retrieval quality falls below 0.7 average relevance score over 100 consecutive queries, THE Platform SHALL emit a quality degradation alert
6. WHEN no schemes match a query, THE RAG_Engine SHALL log the query with language and timestamp for content gap analysis and return an empty result set within 1 second
7. THE RAG_Engine SHALL enforce grounding by returning only content from the indexed scheme corpus without generative elaboration beyond the source documents

### Requirement 2: Deterministic Eligibility Assessment

**User Story:** As a citizen, I want to understand if I qualify for a scheme through rule-based evaluation without submitting personal data, so that I can make informed decisions.

#### Acceptance Criteria

1. WHEN a user requests eligibility assessment, THE Eligibility_Assessor SHALL present a structured questionnaire derived from scheme metadata using a decision-tree model
2. WHEN a user answers eligibility questions, THE Rule_Engine SHALL evaluate responses in-memory using deterministic rule logic without generative AI reasoning
3. WHEN eligibility criteria are evaluated, THE Eligibility_Assessor SHALL return a deterministic result (eligible/not_eligible/partially_eligible) with structured reasoning in JSON format
4. WHEN a user is partially eligible, THE Eligibility_Assessor SHALL identify specific missing criteria with references to scheme requirements
5. THE Eligibility_Assessor SHALL achieve p95 latency SLO of 3 seconds and p99 latency SLO of 5 seconds for standard schemes excluding Lambda cold starts
6. WHEN eligibility rules change, THE Rule_Engine SHALL support versioned rule sets with rollback capability within 60 seconds
7. WHEN an eligibility decision is made, THE Platform SHALL provide explainability output showing which criteria were met and which were not
8. THE Eligibility_Assessor SHALL NOT persist any user responses beyond the active session boundary

### Requirement 3: Document Checklist Generation

**User Story:** As a citizen, I want a personalized document checklist for scheme applications, so that I can prepare required materials efficiently.

#### Acceptance Criteria

1. WHEN a user requests a document checklist, THE Document_Generator SHALL create a scheme-specific list with p95 latency SLO of 2 seconds excluding Lambda cold starts
2. WHEN generating checklists, THE Document_Generator SHALL include document names, purposes, common sources, and mandatory/optional flags in structured JSON format
3. WHEN optional documents exist, THE Document_Generator SHALL clearly mark them with an "optional" boolean field
4. THE Document_Generator SHALL support checklist export in PDF and plain text formats with UTF-8 encoding for multilingual support
5. WHEN checklists are generated, THE Platform SHALL NOT store user-specific information beyond the active session boundary
6. WHEN a checklist is exported, THE Platform SHALL include a disclaimer that the checklist is informational only and not an official application

### Requirement 4: Grievance Formatting with Authority Mapping

**User Story:** As a citizen, I want help structuring my grievance with appropriate authority mapping and escalation pathways, so that it follows proper format and increases resolution likelihood.

#### Acceptance Criteria

1. WHEN a user describes a grievance, THE Grievance_Formatter SHALL generate a structured complaint in a predefined schema with sections for issue_description, timeline, supporting_facts, and desired_resolution
2. WHEN formatting grievances, THE Grievance_Formatter SHALL normalize tone to be professional and factual while preserving key details
3. WHEN grievances are formatted, THE Authority_Mapper SHALL suggest relevant government departments or authorities based on grievance category with confidence scores between 0.0 and 1.0
4. THE Grievance_Formatter SHALL support output in CPGRAMS-compatible structured format
5. WHEN formatting is complete, THE Platform SHALL NOT retain grievance content beyond the active session boundary
6. WHEN authority mapping confidence is below 0.6, THE Grievance_Formatter SHALL suggest escalation pathways with multiple authority options
7. THE Grievance_Formatter SHALL achieve p95 latency SLO of 4 seconds and p99 latency SLO of 6 seconds excluding Lambda cold starts

### Requirement 5: Stateless Workflow Orchestration

**User Story:** As a citizen, I want guided step-by-step assistance through complex processes with branching logic, so that I receive personalized guidance without getting lost.

#### Acceptance Criteria

1. WHEN a user initiates a multi-step process, THE Workflow_Orchestrator SHALL present clear progress indicators showing current step, total steps, and completion percentage
2. WHEN a workflow step is completed, THE Workflow_Orchestrator SHALL evaluate branching conditions and advance to the appropriate next step with p95 latency SLO of 500ms
3. WHEN a user exits mid-workflow, THE Workflow_Orchestrator SHALL maintain session state in-memory for resumption within the same session boundary only
4. THE Workflow_Orchestrator SHALL support conditional branching based on user responses using declarative workflow definition format stored in S3
5. WHEN workflows complete, THE Workflow_Orchestrator SHALL provide a summary of collected information without persisting it beyond session expiration
6. WHEN a workflow encounters an error, THE Workflow_Orchestrator SHALL allow users to retry the failed step or return to a previous step
7. THE Workflow_Orchestrator SHALL support workflow definitions versioned independently from application code with semantic versioning
8. THE Workflow_Orchestrator SHALL enforce maximum workflow depth of 20 steps and maximum workflow duration of 30 minutes

### Requirement 6: Multilingual Voice and Text Interaction

**User Story:** As a citizen with limited literacy or visual impairment, I want to interact via voice in my native language with high accuracy, so that I can access services independently.

#### Acceptance Criteria

1. WHEN a user speaks a query, THE Voice_Interface SHALL transcribe it with word accuracy SLO of 92% or higher for supported languages
2. WHEN responses are generated, THE Voice_Interface SHALL synthesize natural-sounding speech in the user's language with p95 latency SLO of 2 seconds excluding Lambda cold starts
3. THE Voice_Interface SHALL support seamless switching between voice and text modes within the same session without data loss
4. WHEN voice input fails after 3 retry attempts, THE Voice_Interface SHALL gracefully fall back to text input with a clear user notification
5. THE Voice_Interface SHALL achieve p95 latency SLO of 1.5 seconds from speech completion to transcription availability excluding Lambda cold starts
6. WHEN background noise exceeds 60dB, THE Voice_Interface SHALL prompt users to retry in a quieter environment
7. THE Voice_Interface SHALL support all 12 languages specified in Requirement 1 for both speech-to-text and text-to-speech
8. THE Voice_Interface SHALL acknowledge cold start latency for first request in a session may exceed targets by up to 5 seconds

### Requirement 7: RAG Pipeline Quality and Maintenance

**User Story:** As a content administrator, I want to update scheme information with automated quality monitoring, so that citizens receive accurate and current information.

#### Acceptance Criteria

1. WHEN scheme data is updated, THE RAG_Engine SHALL re-index content and update embeddings within 1 hour with zero downtime
2. WHEN retrieval quality degrades below 0.7 average relevance score, THE Platform SHALL alert administrators with specific metrics including affected queries and relevance scores
3. THE RAG_Engine SHALL support manual curation of scheme embeddings with version control for quality improvement
4. WHEN queries return no results, THE RAG_Engine SHALL log them with query text, language, and timestamp for content gap analysis
5. THE Platform SHALL provide a content management interface for scheme data updates with role-based access control
6. WHEN embeddings are generated, THE RAG_Engine SHALL use consistent embedding models with version tracking
7. THE RAG_Engine SHALL maintain embedding quality metrics including average cosine similarity and retrieval precision at k=5

## Non-Functional Requirements

### Requirement 8: Performance and Latency Targets

**User Story:** As a citizen, I want fast and consistent response times, so that I can efficiently access information without frustration.

#### Acceptance Criteria

1. THE Platform SHALL achieve p50 latency SLO of 1 second, p95 latency SLO of 2.5 seconds, and p99 latency SLO of 4 seconds for all API endpoints under normal load excluding Lambda cold starts
2. WHEN RAG queries are processed, THE RAG_Engine SHALL achieve p50 latency SLO of 1.2 seconds, p95 latency SLO of 2 seconds, and p99 latency SLO of 3 seconds excluding Lambda cold starts
3. WHEN eligibility assessments are performed, THE Eligibility_Assessor SHALL achieve p50 latency SLO of 2 seconds, p95 latency SLO of 3 seconds, and p99 latency SLO of 5 seconds excluding Lambda cold starts
4. WHEN voice transcription is processed, THE Voice_Interface SHALL achieve p50 latency SLO of 1 second, p95 latency SLO of 1.5 seconds, and p99 latency SLO of 2 seconds excluding Lambda cold starts
5. WHEN workflow steps are evaluated, THE Workflow_Orchestrator SHALL achieve p50 latency SLO of 300ms, p95 latency SLO of 500ms, and p99 latency SLO of 800ms
6. THE Platform SHALL be load tested to support 10,000 concurrent users while maintaining latency SLOs
7. WHEN latency exceeds p99 SLOs for more than 5 consecutive minutes, THE Platform SHALL trigger performance degradation alerts

### Requirement 9: Scalability and Horizontal Scaling

**User Story:** As a platform operator, I want automatic scaling through stateless architecture, so that performance remains consistent during peak times.

#### Acceptance Criteria

1. THE Platform SHALL be architected as stateless to enable horizontal scaling through AWS Lambda auto-scaling
2. WHEN request volume increases, THE Platform SHALL automatically scale compute resources through AWS Lambda concurrency scaling
3. WHEN request volume decreases, THE Platform SHALL scale down compute resources automatically to minimize costs
4. THE Platform SHALL be load tested to support 10,000 concurrent users and architected to scale beyond through AWS account limit increases
5. WHEN scaling events occur, THE Platform SHALL log scaling triggers, resource changes, and duration
6. THE Platform SHALL maintain stateless architecture with session state stored only in DynamoDB with TTL-based expiration
7. THE Platform SHALL handle traffic spikes of 3x baseline load within 5 minutes through auto-scaling

### Requirement 10: Availability and Resilience Targets

**User Story:** As a platform operator, I want high availability with automated failover capabilities, so that citizens can access services reliably.

#### Acceptance Criteria

1. THE Platform SHALL target 99.9% monthly uptime measured as successful requests divided by total requests
2. THE Platform SHALL be architected to support active-passive multi-region failover with target RTO of 10 minutes and target RPO of 5 minutes for disaster recovery scenarios
3. THE Platform SHALL replicate critical configuration data across minimum 3 AWS availability zones within the same region
4. THE Platform SHALL maintain automated backups of configuration data, scheme data, and AI model references with 30-day retention
5. WHEN component failures occur, THE Circuit_Breaker SHALL isolate failures within 10 seconds to prevent cascade failures
6. THE Platform SHALL conduct quarterly disaster recovery drills with documented results and recovery time measurements
7. WHEN availability drops below 99.5% in any 1-hour window, THE Platform SHALL trigger critical availability alerts

### Requirement 11: Zero-PII Security Architecture

**User Story:** As a citizen, I want my interactions to be secure with zero personal data storage, so that I can trust the platform with sensitive queries.

#### Acceptance Criteria

1. THE Platform SHALL encrypt all data in transit using TLS 1.3 with minimum 256-bit encryption
2. THE Platform SHALL implement defense-in-depth security with VPC isolation, AWS WAF rules, and AWS Shield for DDoS protection
3. THE Platform SHALL NOT persist any PII including names, addresses, phone numbers, email addresses, Aadhaar numbers, or biometric data at any time
4. WHEN user sessions are created, THE Platform SHALL store ephemeral workflow state only in DynamoDB with TTL set to 30 minutes and automatic deletion after expiration without persisting any PII
5. WHEN authentication is required for admin functions, THE Platform SHALL enforce multi-factor authentication with minimum 6-digit TOTP
6. WHEN security events occur, THE Platform SHALL log them with Correlation_ID, timestamp, event type, and source IP anonymized to /24 subnet without including PII
7. THE Platform SHALL implement role-based access control with minimum privilege principle for all administrative functions using AWS IAM
8. WHEN API requests are received, THE Platform SHALL validate and sanitize all inputs to prevent injection attacks
9. THE Platform SHALL conduct automated security scanning weekly using AWS Inspector and address critical vulnerabilities within 72 hours
10. WHEN logs are written, THE Platform SHALL redact any accidental PII using pattern matching before persistence

### Requirement 12: Observability and Structured Logging

**User Story:** As a platform operator, I want comprehensive monitoring with structured logs, so that I can diagnose issues rapidly and maintain service quality.

#### Acceptance Criteria

1. WHEN any request is processed, THE Platform SHALL emit structured logs in JSON format with fields: correlation_id, timestamp, service_name, log_level, message, and duration_ms
2. WHEN errors occur, THE Platform SHALL classify them into categories (client_error, server_error, dependency_error, timeout_error) with HTTP status codes
3. THE Platform SHALL track and visualize metrics in CloudWatch dashboards: request_rate, error_rate, latency_p50, latency_p95, latency_p99, concurrent_users, and cost_per_hour
4. WHEN performance degrades, THE Platform SHALL trigger CloudWatch alarms with severity levels (info, warning, critical) and include diagnostic context
5. THE Platform SHALL maintain distributed tracing with Correlation_ID propagation across all Lambda functions and AWS services using AWS X-Ray
6. WHEN alerts are triggered, THE Platform SHALL include runbook links, affected components, and suggested remediation steps in SNS notifications
7. THE Platform SHALL retain logs in CloudWatch Logs for 90 days with queryable search interface using CloudWatch Logs Insights
8. THE Platform SHALL track business metrics (scheme_discovery_rate, eligibility_check_completion_rate), technical metrics (lambda_duration, api_latency), AI metrics (rag_relevance_score, prompt_tokens), and cost metrics (cost_per_request) separately

### Requirement 13: Resilience and Graceful Degradation

**User Story:** As a platform operator, I want the system to handle failures gracefully, so that partial outages don't cause complete service disruption.

#### Acceptance Criteria

1. WHEN downstream dependencies fail, THE Circuit_Breaker SHALL open after 5 consecutive failures and retry after 30 seconds with exponential backoff (30s, 60s, 120s)
2. WHEN AI inference services are unavailable, THE Platform SHALL fall back to cached responses or simplified rule-based responses with degraded functionality notice to users
3. WHEN voice services fail, THE Platform SHALL automatically fall back to text-only mode with clear user notification
4. THE Platform SHALL implement retry logic with exponential backoff (1s, 2s, 4s) and maximum 3 retry attempts for transient failures
5. WHEN database queries timeout after 5 seconds, THE Platform SHALL return cached data if available or graceful error message with HTTP 503
6. WHEN rate limits are exceeded, THE Platform SHALL return HTTP 429 with Retry-After header and queue requests for processing if possible
7. THE Platform SHALL implement health checks for all critical dependencies with 30-second intervals and automatic alerting on failure

## Governance and AI Safety

### Requirement 14: AI Configuration Versioning and A/B Testing

**User Story:** As a platform administrator, I want to version AI configurations with prompt tracking and run isolated A/B tests, so that I can continuously improve response quality with rollback safety.

#### Acceptance Criteria

1. WHEN an AI configuration changes, THE AI_Config_Manager SHALL create a new immutable version with timestamp, author, semantic version number, and change description
2. WHEN prompt templates are modified, THE AI_Config_Manager SHALL track prompt versions independently from model versions with Git-based version control
3. WHEN multiple configurations exist, THE AI_Config_Manager SHALL support percentage-based traffic splitting for A/B testing with minimum 5% granularity
4. WHEN A/B tests run, THE Analytics_Engine SHALL track response quality metrics, latency, token usage, and cost per configuration version with statistical significance testing
5. THE AI_Config_Manager SHALL allow rollback to any previous configuration version within 60 seconds through configuration file replacement
6. WHEN configurations are deployed, THE Platform SHALL apply changes without service interruption using blue-green deployment pattern
7. WHEN inference requests are processed, THE Platform SHALL log model_version, prompt_version, and config_version with each Correlation_ID
8. THE AI_Config_Manager SHALL enforce guardrails including maximum token limits (4096 input, 2048 output), temperature bounds (0.0-0.7), and content filtering rules per configuration
9. THE Platform SHALL implement prompt injection mitigation by validating user inputs against known attack patterns before AI processing

### Requirement 15: Analytics and Public Impact Tracking

**User Story:** As a policy maker, I want to measure platform usage and public impact through anonymized aggregated metrics, so that I can assess effectiveness and allocate resources.

#### Acceptance Criteria

1. WHEN users interact with the Platform, THE Analytics_Engine SHALL track query types, feature usage, completion rates, and session duration in anonymized aggregated form only
2. WHEN schemes are discovered, THE Analytics_Engine SHALL record scheme query frequency, discovery-to-eligibility-check conversion rate, and geographic distribution at state/district level with minimum 100 queries per geographic unit
3. THE Analytics_Engine SHALL generate real-time CloudWatch dashboards and batch reports (daily, weekly, monthly) with KPIs: scheme_discovery_rate, eligibility_clarity_rate, workflow_completion_rate, and grievance_structuring_usage_rate
4. WHEN tracking analytics, THE Platform SHALL NOT collect, store, or transmit any PII including names, phone numbers, email addresses, or Aadhaar numbers
5. THE Analytics_Engine SHALL provide geographic distribution of queries aggregated at state and district levels only
6. WHEN analytics data is exported, THE Platform SHALL apply differential privacy techniques with epsilon value of 1.0 or lower for sensitive aggregations
7. THE Analytics_Engine SHALL track public impact metrics including total_citizens_assisted, schemes_discovered_per_session, and average_time_saved_per_interaction
8. WHEN real-time metrics are displayed, THE Analytics_Engine SHALL update dashboards with maximum 5-minute lag from event occurrence

## Cost and Operational Controls

### Requirement 16: Cost Optimization and Guardrails

**User Story:** As a platform operator, I want to minimize operational costs while maintaining performance, so that the platform remains financially sustainable.

#### Acceptance Criteria

1. THE Platform SHALL achieve per-session cost SLO of ₹2 or less measured over a typical session with 3 RAG queries, 1 eligibility assessment, and 1 document checklist generation including compute, storage, and AI inference costs
2. WHEN processing requests, THE Platform SHALL use AWS Lambda with ARM64 Graviton2 processors for 20% cost reduction where compatible
3. WHEN caching opportunities exist, THE Platform SHALL cache frequently accessed scheme data in API Gateway cache with TTL of 3600 seconds to reduce DynamoDB queries by 60% or more
4. THE Platform SHALL implement API Gateway throttling at 100 requests per minute per IP address to prevent cost overruns from abuse
5. WHEN AI models are invoked, THE Platform SHALL enforce maximum token limits of 4096 input tokens and 2048 output tokens per request
6. THE Cost_Monitor SHALL provide real-time cost tracking in CloudWatch with daily budget alerts when spending exceeds 80% of daily budget
7. THE Platform SHALL provide monthly cost breakdowns by AWS service (Lambda, Bedrock, DynamoDB, S3, API Gateway), feature, and cost center with variance analysis
8. WHEN monthly costs exceed budget by 20%, THE Cost_Monitor SHALL trigger critical cost alerts and enable cost-saving mode with reduced cache TTL to 1800 seconds and stricter rate limits to 50 requests per minute per IP without violating p95 latency SLOs
9. THE Platform SHALL use DynamoDB on-demand capacity mode to align costs with actual usage

### Requirement 17: Modularity and Extensibility

**User Story:** As a platform developer, I want a modular architecture with versioned APIs, so that new features can be added without disrupting existing functionality.

#### Acceptance Criteria

1. WHEN new assistance types are added, THE Platform SHALL integrate them through standardized plugin interfaces without modifying core RAG or workflow components
2. WHEN new languages are added, THE Platform SHALL support them through configuration-only changes in language mapping JSON files stored in S3
3. THE Platform SHALL expose RESTful APIs for each major component with OpenAPI 3.0 specifications and semantic versioning (v1, v2)
4. WHEN API versions change, THE Platform SHALL maintain backward compatibility for minimum 12 months with deprecation notices in API responses
5. WHEN third-party integrations are needed, THE Platform SHALL provide secure API access with OAuth 2.0 authentication and API Gateway rate limiting at 1000 requests per hour per client
6. THE Platform SHALL support feature flags stored in AWS AppConfig for gradual rollout of new capabilities with percentage-based traffic routing
7. WHEN new scheme data sources are added, THE Platform SHALL ingest them through standardized ETL pipelines using AWS Glue without architectural changes
8. THE Platform SHALL maintain clear separation of concerns with independent deployment of frontend (S3/CloudFront), API gateway (API Gateway), business logic (Lambda), and data layers (DynamoDB/S3)

### Requirement 18: Serverless-First AWS Architecture

**User Story:** As a platform operator, I want a serverless architecture using AWS-native services, so that infrastructure management is minimized and costs scale with usage.

#### Acceptance Criteria

1. THE Platform SHALL use AWS Lambda for all compute workloads with automatic scaling from zero to thousands of concurrent executions
2. THE Platform SHALL use Amazon API Gateway for API management with built-in throttling, caching, and request validation
3. THE Platform SHALL use Amazon DynamoDB for session state storage with on-demand capacity mode and TTL-based automatic expiration
4. THE Platform SHALL use Amazon S3 for scheme data storage with versioning enabled and lifecycle policies for cost optimization
5. THE Platform SHALL use Amazon Bedrock for AI inference with on-demand pricing or Amazon SageMaker Serverless Inference
6. THE Platform SHALL use Amazon EventBridge for event-driven workflows and asynchronous processing
7. THE Platform SHALL use AWS Step Functions for workflow orchestration with visual workflow definitions in Amazon States Language
8. WHEN Lambda functions are deployed, THE Platform SHALL use container images or Lambda layers for dependency management with cold start time SLO of 10 seconds or less
9. THE Platform SHALL use Amazon CloudFront for content delivery and DDoS protection
10. THE Platform SHALL use Amazon Transcribe for speech-to-text and Amazon Polly for text-to-speech
11. THE Platform SHALL use AWS Secrets Manager for credential management and AWS KMS for encryption key management
