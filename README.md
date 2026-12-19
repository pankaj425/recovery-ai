# RecoveryAI — Revenue Recovery Intelligence Platform

\<p align="center">
&#x20; \<strong>Turn Failed Payments Into Recovered Revenue.\</strong>
&#x20; \<br />
&#x20; An AI-powered payment recovery platform that predicts recovery probability, prioritizes failed transactions, and helps merchants make smarter recovery decisions.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.11%2B-blue?logo=python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python)" alt="Python" />
&#x20; \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)" alt="FastAPI" />
&#x20; \<img src="[https://img.shields.io/badge/React-18-61DAFB?logo=react](https://img.shields.io/badge/React-18-61DAFB?logo=react)" alt="React" />
&#x20; \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)" alt="PostgreSQL" />
&#x20; \<img src="[https://img.shields.io/badge/AI-Powered-purple](https://img.shields.io/badge/AI-Powered-purple)" alt="AI Powered" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" alt="License" />
\</p>

\<p align="center">
&#x20; \<a href="[https://pankaj425.github.io/recovery-ai/](https://pankaj425.github.io/recovery-ai/)">Live Demo\</a> •
&#x20; \<a href="[https://github.com/pankaj425/recovery-ai](https://github.com/pankaj425/recovery-ai)">GitHub Repository\</a> •
&#x20; \<a href="docs/demo.md">Demo Walkthrough\</a>
\</p>

---

## Overview

RecoveryAI is an AI-powered revenue recovery intelligence platform designed to help merchants recover revenue lost due to failed digital payments.

Traditional payment recovery systems often rely on fixed retry schedules and rule-based dunning strategies. These approaches do not adequately consider transaction context, customer behavior, failure reasons, or the likelihood of successful recovery.

RecoveryAI addresses this problem through intelligent failure classification, recovery probability prediction, transaction prioritization, and an AI-powered assistant.

The platform processes payment-failure events, identifies their root causes, estimates recovery probability, calculates expected recovery value, and generates an actionable recovery queue.

**Key objective:** Help merchants focus on the payment failures with the highest potential for successful revenue recovery.

## Application Screenshots

### 1. RecoveryAI Dashboard



### 2. RecoveryAI Sign In



---

## Key Features

### 1. Payment Failure Webhook Ingestion

- Accepts payment failure events through REST APIs.
- Supports HMAC-SHA256 webhook signature verification.
- Implements idempotency using event IDs.
- Supports synchronous and asynchronous processing modes.

### 2. Intelligent Root Cause Classification

Classifies payment failures into five categories:

- Payment method issues.
- Bank and network failures.
- Fraud-related risks.
- Customer behavior.
- System-related failures.

This helps determine the most suitable recovery strategy.

### 3. Recovery Probability Prediction

Uses an interpretable logistic regression model implemented in pure Python.

The prediction considers:

- Transaction amount.
- Payment attempt count.
- Customer tenure.
- Customer lifetime value.
- Historical payment behavior.
- Payment method.
- Transaction recency.

The model estimates the probability of successfully recovering a failed payment.

### 4. Intelligent Recovery Prioritization

Calculates a weighted recovery score between 0 and 100 using transaction and customer-related signals.

The platform prioritizes high-value recovery opportunities and applies business-rule escalation for cases requiring human review.

### 5. Expected Recovery Value

Estimates the potential revenue recoverable from each failed payment.

Conceptually:

`Expected Recovery Value = Recovery Probability × Transaction Amount × Root-Cause Uplift`

Transactions are ranked according to their expected recovery value.

### 6. Smart Recovery Action Workflow

- Generates recommended retry strategies.
- Selects recovery actions based on failure categories.
- Supports human approval before execution.
- Simulates recovery execution using a retry success model.

### 7. Analytics and Counterfactual Comparison

Provides insights into:

- Revenue at risk.
- Potentially recoverable revenue.
- Recovery trends.
- Payment method performance.
- Failure category distribution.
- Baseline versus AI-assisted recovery performance.

The seeded demonstration reports approximately 53% recovery versus 18% for its rule-based baseline. These are demo results, not independently validated production outcomes.

### 8. AI-Powered Assistant

Includes a tool-calling AI assistant that can answer questions using application data.

Supported capabilities include:

- Revenue summaries.
- Top recovery opportunities.
- Customer analysis.
- Payment failure breakdowns.
- Payment method analysis.

Supported providers:

- OpenAI.
- Groq.
- Offline Mock Provider.

The offline provider allows the application to demonstrate assistant functionality without an external LLM API key.

---

## Technology Stack

| Layer            | Technologies                    |
| ---------------- | ------------------------------- |
| Frontend         | React 18, Vite, Tailwind CSS    |
| Charts           | Recharts                        |
| Backend          | Python, FastAPI                 |
| API Validation   | Pydantic v2                     |
| ORM              | SQLAlchemy 2                    |
| Database         | SQLite, PostgreSQL              |
| Machine Learning | Pure-Python Logistic Regression |
| AI Integration   | OpenAI, Groq, Mock Provider     |
| Authentication   | JWT                             |
| Security         | HMAC-SHA256                     |
| Deployment       | GitHub Pages, Render            |
| Containerization | Docker, Docker Compose          |
| Version Control  | Git, GitHub                     |

---

## System Architecture

```mermaid
flowchart TD
    A[Merchant / Payment Gateway] --> B[Payment Failure Webhook]
    B --> C[FastAPI Backend]
    C --> D[Signature Verification]
    D --> E[Idempotency and Validation]
    E --> F[Root Cause Classification]
    F --> G[Recovery Probability Model]
    G --> H[Recovery Scoring Engine]
    H --> I[Expected Recovery Value]
    I --> J[Prioritized Recovery Queue]
    J --> K[Human Approval]
    K --> L[Simulated Recovery Execution]
    C --> M[(SQLite / PostgreSQL)]
    M --> N[Analytics and Reporting]
    M --> O[AI Tool-Calling Assistant]
    N --> P[React Dashboard]
    O --> P
    L --> P
```

### Application Flow

1. A payment gateway generates a failed-payment event.
2. The backend receives the webhook.
3. The webhook signature and event ID are validated.
4. The failure is classified into a root-cause category.
5. The ML model estimates recovery probability.
6. The scoring engine calculates recovery priority.
7. Expected recovery value is calculated.
8. Recovery opportunities are displayed in the dashboard.
9. A merchant reviews and approves recommended actions.
10. Recovery execution is simulated and results are reflected in analytics.

---

## Project Structure

```text
recovery-ai/
│
├── .github/
│   └── workflows/
│       └── deploy-pages.yml
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── ...
│   │
│   ├── scripts/
│   │   ├── seed_database.py
│   │   ├── run_demo.py
│   │   └── simulate_webhooks.py
│   │
│   ├── tests/
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   ├── demo.md
│   └── ...
│
├── recover-ai.png
├── recover-ai_sign-in.png
├── docker-compose.yml
├── render.yaml
└── README.md
```

Note: This is a representative project structure. Refer to the repository for the complete current file structure.

---

## Getting Started

Follow these instructions to run RecoveryAI locally.

### Prerequisites

Install the following:

- Python 3.11 or later.
- Node.js and npm.
- Git.
- VS Code (recommended).

Docker is optional.

### 1. Clone the Repository

```bash
git clone https://github.com/pankaj425/recovery-ai.git
```

Navigate into the project:

```bash
cd recovery-ai
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

**Windows PowerShell:**

```powershell
python -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create the environment file:

**Windows:**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Initialize the demo database:

```bash
python scripts/seed_database.py
```

Start the FastAPI server:

```bash
python -m uvicorn app.main:app --reload --port 8000
```

Backend API:

`http://localhost:8000`

Interactive API documentation:

`http://localhost:8000/docs`

### 3. Frontend Setup

Open a new terminal.

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Frontend:

`http://localhost:5173`

### 4. Demo Login

Use the seeded demo credentials:

| Field    | Value                                                |
| -------- | ---------------------------------------------------- |
| Email    | [merchant@recovery.ai](mailto\:merchant@recovery.ai) |
| Password | demo1234                                             |

---

## Run with Docker

Docker Compose provides an alternative setup using PostgreSQL, the backend API, and the frontend.

From the project root:

```bash
docker compose up --build
```

Application endpoints:

| Service           | URL                          |
| ----------------- | ---------------------------- |
| Frontend          | `http://localhost:8080`      |
| Backend API       | `http://localhost:8000`      |
| API Documentation | `http://localhost:8000/docs` |

Seed the database:

```bash
docker compose exec api python scripts/seed_database.py
```

---

## API Capabilities

The backend provides API functionality for:

| Feature        | Description                                  |
| -------------- | -------------------------------------------- |
| Authentication | Merchant authentication and JWT-based access |
| Webhooks       | Payment failure event ingestion              |
| Customers      | Customer information and history             |
| Transactions   | Payment and failure information              |
| Recovery       | Recovery opportunities and prioritization    |
| Analytics      | Revenue and recovery metrics                 |
| AI Assistant   | Tool-based natural-language interaction      |
| Health         | Backend health monitoring                    |

The interactive Swagger documentation provides the actual available endpoints and request schemas:

`http://localhost:8000/docs`

---

## Machine Learning Approach

RecoveryAI uses an interpretable logistic regression model to estimate the probability of recovering failed payments.

### Input Features

- Transaction amount.
- Number of previous payment attempts.
- Customer tenure.
- Customer lifetime value.
- Historical success behavior.
- Payment method.
- Time since the failure.

### Prediction Process

```text
Payment Failure
      |
      v
Feature Extraction
      |
      v
Feature Processing
      |
      v
Logistic Regression
      |
      v
Recovery Probability
      |
      v
Recovery Prioritization
```

The implementation uses pure Python and avoids dependencies on NumPy and scikit-learn for the logistic regression model.

---

## AI Assistant Architecture

The AI assistant uses a tool-calling architecture to retrieve information from application services.

Instead of relying entirely on generated text, the assistant can invoke application tools to obtain relevant business data.

Example questions:

- How much revenue can we potentially recover?
- Show me the top recovery opportunities.
- What are the most common payment failure reasons?
- Show failed transactions for a specific customer.
- Which payment method has the highest failure rate?

The assistant supports configurable AI providers and an offline Mock Provider.

---

## Testing

Run backend tests from the backend directory:

```bash
python -m pytest tests -q
```

The project includes tests covering:

- Webhook validation and idempotency.
- Signature verification.
- Recovery scoring.
- Root-cause classification.
- Retry policies.
- ML model determinism and prediction bounds.
- AI assistant tools and chat.
- Analytics aggregation.
- Authentication and authorization.
- Error handling.

The existing project test suite contains 33 tests.

---

## Live Deployment

RecoveryAI supports a deployment architecture using GitHub Pages for the React frontend and Render for the FastAPI backend.

### Frontend — GitHub Pages

1. Open the repository Settings.
2. Navigate to Secrets and variables → Actions → Variables.
3. Add the following repository variable:

```text
VITE_API_URL=https://<your-render-service>.onrender.com/api/v1
```

4. Navigate to Settings → Pages.
5. Select GitHub Actions as the deployment source.
6. Push changes to the main branch or manually rerun the deployment workflow.

Live frontend:

[https://pankaj425.github.io/recovery-ai/](https://pankaj425.github.io/recovery-ai/)

### Backend — Render

1. Open Render.
2. Create a new Blueprint.
3. Connect the RecoveryAI GitHub repository.
4. Allow Render to configure services using `render.yaml`.
5. Verify that the backend health endpoint returns:

```json
{
  "status": "ok"
}
```

Configure the required environment variables and production secrets through Render.

**Important:** Keep API keys, database credentials, JWT secrets, and webhook signing secrets out of GitHub.

Free-tier services may sleep when idle, so the first request can take additional time while the backend starts.

---

## Demo Walkthrough

A suggested five-minute demonstration:

| Step | Demonstration                                       |
| ---- | --------------------------------------------------- |
| 1    | Login and explore the dashboard                     |
| 2    | Review revenue at risk and recoverable value        |
| 3    | Open the highest-priority recovery opportunity      |
| 4    | Examine the recovery score breakdown                |
| 5    | Approve and execute a simulated recovery action     |
| 6    | Simulate new payment failures through webhooks      |
| 7    | Ask the AI assistant questions about revenue        |
| 8    | Compare baseline and AI-assisted recovery analytics |

Detailed walkthrough: [docs/demo.md](docs/demo.md)

---

## Security and Reliability

The project includes:

- JWT-based authentication.
- HMAC-SHA256 webhook signature verification.
- Idempotent webhook processing.
- Environment-driven configuration.
- Input validation using Pydantic.
- Human approval before recovery execution.
- Database-backed application functionality.

All recovery actions in the demonstration are simulated. The project does not initiate real payment gateway transactions, emails, or SMS messages.

---

## Future Enhancements

Potential future development directions:

- Integration with real payment gateways.
- Advanced ML model evaluation and retraining.
- Real-time recovery notifications.
- Automated retry optimization.
- Multi-merchant analytics.
- Advanced fraud detection.
- Improved explainability and model monitoring.
- Role-based access control.
- Production-grade observability.
- Event-driven processing at scale.

---

## Author

**Pankaj Maddheshiya**

B.Tech Computer Science and Engineering

Galgotias University

\<p>   \<a href="[https://github.com/pankaj425](https://github.com/pankaj425)">GitHub\</a> •   \<a href="[https://www.linkedin.com/in/pankaj-maddheshiya/](https://www.linkedin.com/in/pankaj-maddheshiya/)">LinkedIn\</a> \</p>

---

## Acknowledgements

Built as an AI-powered revenue recovery intelligence project to explore the intersection of backend engineering, machine learning, financial technology, and intelligent automation.

---

\<p align="center">
&#x20; \<strong>RecoveryAI — Recover More. Decide Smarter.\</strong>
\</p>
