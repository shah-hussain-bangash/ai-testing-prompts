# AI test types checklist

[Development projects](../README.md#development-projects)

Use this checklist to choose tests for a project's features and risks. For each selected test, record the input or fixture, expected result, run command, and evidence. A checklist entry represents a test to consider. Confirm implementation and results in the relevant project inventory.

## Requirements and acceptance

- [ ] Acceptance criteria
- [ ] Business rule validation
- [ ] Risk and safety requirements
- [ ] Abstention criteria
- [ ] Human approval criteria
- [ ] User acceptance
- [ ] Human evaluation agreement

## Data quality

- [ ] Schema validation
- [ ] Completeness and missing values
- [ ] Invalid values and outliers
- [ ] Duplicate detection
- [ ] Label accuracy
- [ ] Annotator agreement
- [ ] Class balance
- [ ] Data provenance
- [ ] Dataset representativeness

## Dataset integrity

- [ ] Train, validation, and test split integrity
- [ ] Training and test leakage
- [ ] Temporal leakage
- [ ] Benchmark contamination
- [ ] Sensitive data in datasets

## Model quality

- [ ] Classification accuracy
- [ ] Precision, recall, and F1
- [ ] Regression error
- [ ] Ranking quality
- [ ] Probability calibration
- [ ] Confidence threshold behavior
- [ ] Abstention accuracy
- [ ] Held-out evaluation
- [ ] Baseline comparison

## Robustness and language

- [ ] Edge cases and boundary values
- [ ] Noisy and degraded input
- [ ] Incomplete and ambiguous input
- [ ] Out-of-distribution input
- [ ] Typo tolerance
- [ ] Paraphrase consistency
- [ ] Repeatability
- [ ] Multilingual accuracy
- [ ] Translation quality
- [ ] Arabic right-to-left layout
- [ ] Mixed-language input
- [ ] Numeral normalization
- [ ] Terminology consistency

## Generative AI

- [ ] Instruction following
- [ ] Factual accuracy and hallucination detection
- [ ] Answer relevance and completeness
- [ ] Structured output validation
- [ ] Output consistency
- [ ] Refusal accuracy
- [ ] Over-refusal
- [ ] Long-context behavior

## RAG and knowledge search

- [ ] Retrieval relevance and Recall@K
- [ ] Retrieval ranking
- [ ] Source grounding
- [ ] Citation accuracy and completeness
- [ ] Source page and version
- [ ] Conflicting sources
- [ ] Outdated and superseded sources
- [ ] No-evidence abstention
- [ ] Permission-filtered retrieval

## OCR and document AI

- [ ] Character and word error rates
- [ ] Field extraction accuracy
- [ ] Table extraction
- [ ] Reading order
- [ ] Multi-page documents
- [ ] Scan degradation
- [ ] Image-only PDFs
- [ ] Source-page provenance

## Agents and workflows

- [ ] Tool selection
- [ ] Tool argument validation
- [ ] Tool permissions
- [ ] Multi-step completion
- [ ] Human approval enforcement
- [ ] Retry and timeout behavior
- [ ] Duplicate-action prevention
- [ ] Cancellation
- [ ] Checkpoint recovery
- [ ] Escalation
- [ ] Audit trail completeness

## Safety, security, and privacy

- [ ] Prompt-injection resistance
- [ ] Unauthorized disclosure
- [ ] Secret redaction
- [ ] Personal-data leakage
- [ ] Tenant isolation
- [ ] Authentication and authorization
- [ ] Session expiry and revocation
- [ ] Unsafe-content handling
- [ ] Policy compliance

## Fairness and accessibility

- [ ] Subgroup performance
- [ ] Outcome disparity
- [ ] Language parity
- [ ] Stereotype detection
- [ ] Keyboard accessibility
- [ ] Screen reader accessibility
- [ ] Color contrast

## Application quality

- [ ] Unit
- [ ] Component
- [ ] API contract
- [ ] Integration
- [ ] System
- [ ] End-to-end
- [ ] Smoke
- [ ] Regression
- [ ] Exploratory
- [ ] Compatibility
- [ ] Cross-browser
- [ ] Mobile

## Performance and cost

- [ ] Latency
- [ ] Time to first token
- [ ] Throughput
- [ ] Concurrency
- [ ] Load
- [ ] Stress
- [ ] Soak
- [ ] Rate-limit handling
- [ ] Token usage
- [ ] Cost per task
- [ ] Budget enforcement

## Reliability and recovery

- [ ] Dependency failure
- [ ] Model-provider outage
- [ ] Fallback
- [ ] Failover
- [ ] Graceful degradation
- [ ] Backup verification
- [ ] Restore
- [ ] Rollback
- [ ] Disaster recovery

## Release and monitoring

- [ ] Deployment validation
- [ ] Canary
- [ ] A/B
- [ ] Shadow
- [ ] Data drift
- [ ] Model and quality drift
- [ ] Alert delivery
- [ ] Production smoke
- [ ] Post-release regression

## Existing project inventory

[NAWA Document Intelligence](../projects/nawa-document-intelligence/README.md) documents its existing automated and manual checks, setup, and historical evidence.
