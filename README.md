
# TicketSense — AI-Powered Customer Support Agent

**IIT Delhi | AI Forward Deployed Engineering Scholar Program | Mini-Capstone 1**

**Author:** Chinmay Mathur

## Project Overview

TicketSense is an AI-powered customer support system developed for Kartly, a fictional e-commerce company. It automatically classifies customer support tickets, retrieves order information, recommends resolution actions, verifies generated responses and escalates uncertain cases to human agents.

The project demonstrates the development of a reliable, cost-conscious and safety-aware LLM application.

## Key Features

- Automated customer support ticket classification
- Structured outputs using Pydantic
- Zero-shot, few-shot and chain-of-thought prompt evaluation
- Tool-based customer support resolution agent
- Order tracking, cancellation and refund eligibility checks
- Fact verification and policy enforcement
- Human escalation for uncertain or unsafe responses
- Asynchronous batch classification
- Retry mechanisms with exponential backoff
- Model performance and cost comparison
- FastAPI REST API
- Structured logging and automated API testing

## System Architecture

```mermaid
flowchart TD
    A[Customer Support Ticket] --> B[FastAPI Service]
    B --> C[LLM Intent Classifier]
    C --> D{Eligible for Automation?}
    D -->|No| H[Human Escalation]
    D -->|Yes| E[Resolution Agent]
    E <--> F[Order and Policy Tools]
    E --> G[Fact and Policy Verifier]
    G -->|Passed| I[Customer Response]
    G -->|Failed| H
    H --> J[Holding Response]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Groq API | LLM inference |
| GPT-OSS-20B | Small model evaluation |
| GPT-OSS-120B | Large model and resolution agent |
| Pydantic | Structured output and input validation |
| FastAPI | REST API service |
| Pandas | Data processing and evaluation |
| Asyncio | Concurrent ticket classification |
| HTTPX / TestClient | API testing |
| Google Colab | Development environment |
| GitHub | Version control and submission |

## Implementation

| Task | Description | Status |
|---|---|---|
| 1 | Baseline ticket classification | Complete |
| 2 | Dataset preparation and splitting | Complete |
| 3 | Structured classification contract | Complete |
| 4 | Prompt variants | Complete |
| 5 | Prompt evaluation and selection | Complete |
| 6 | Customer support tools | Complete |
| 7 | Tool-based resolution agent | Complete |
| 8 | Fact verification and safety guardrails | Complete |
| 9 | Asynchronous processing and reliability | Complete |
| 10 | Model evaluation and cost comparison | Complete |
| 11 | FastAPI service | Complete |
| 12 | Automated API testing | Complete |

## Evaluation Results

### Prompt Evaluation

The zero-shot prompt was selected after evaluating three prompt variants on the development dataset.

- Winning prompt: v1-zero
- Development accuracy: 93.33%
- Average tokens per ticket: 465.6
- Invalid response rate: 0%

### Model Comparison

| Metric | GPT-OSS-20B | GPT-OSS-120B |
|---|---:|---:|
| TEST accuracy | 83.33% | 90.00% |
| Invalid response rate | 0% | 0% |
| Human escalation rate | 26.67% | 26.67% |
| Average tokens per ticket | 468.40 | 476.02 |
| Estimated cost per 1,000 tickets | $0.089 | $0.179 |

GPT-OSS-120B was selected because it was the only evaluated model that achieved the required 85% classification accuracy.

### Official Success Criteria

| Metric | Target | Achieved | Status |
|---|---:|---:|---|
| TEST classification accuracy | >= 85% | 90% | PASS |
| Agent action accuracy | >= 80% | 84.375% | PASS |
| Unverified facts sent | 0 | 0 | PASS |
| Policy violations | 0 | 0 | PASS |
| Model cost comparison | Completed | Completed | PASS |
| Official API tests | 5/5 | 5/5 | PASS |

**Overall result: All six official success criteria passed.**

## Safety and Reliability

- Structured model output validation
- Order and refund policy enforcement
- Fact verification against tool observations
- Human escalation for invalid or uncertain responses
- Retry handling for temporary API failures
- Request timeouts and concurrency limits
- Unique request IDs and structured logging
- No customer ticket text in application logs

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /healthz | Service health check |
| POST | /tickets | Process a customer support ticket |
| GET | /docs | Swagger API documentation |
| GET | /redoc | Alternative API documentation |
| GET | /openapi.json | OpenAPI schema |

The API is implemented and tested within the notebook. A publicly hosted deployment is not included.

## How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Add your Groq API key to Colab Secrets as `GROQ_API_KEY`.
4. Grant notebook access to the secret.
5. Run the notebook cells sequentially.

Never hardcode API keys or commit credentials to GitHub.

## Repository Structure

```text
ticketsense-capstone1/
├── ChinmayMathur_TicketSense_Capstone1.ipynb
├── README.md
└── .gitignore
```

## Limitations and Future Improvements

- Improve classification accuracy for ambiguous intents.
- Strengthen semantic fact verification beyond literal value matching.
- Evaluate model latency using uncached requests.
- Validate model selection on an independent dataset.
- Add persistent database integration.
- Deploy the FastAPI service to a production environment.
- Implement authorization and monitoring for state-changing tools.

The reported results are based on the capstone evaluation datasets. Cached execution affects latency and live token usage measurements.

## Author

**Chinmay Mathur**

AI Forward Deployed Engineering Scholar — IIT Delhi

B.Tech in Computer Science and Engineering (AI & ML)

GitHub: https://github.com/chinmay270876

## Acknowledgements

Developed as part of Mini-Capstone 1 of the AI Forward Deployed Engineering Scholar Program at IIT Delhi.
