
# BankAssist AI Chatbot

### Intelligent Banking Customer Support Assistant

![Python](https://img.shields.io/badge/Python-Backend-blue)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688)
![LangChain](https://img.shields.io/badge/LangChain-GenAI-green)
![GraphQL](https://img.shields.io/badge/GraphQL-API-E10098)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4)
![Domain](https://img.shields.io/badge/Domain-BFSI-orange)
![Status](https://img.shields.io/badge/Status-Proof_of_Concept-blue)

## Project Overview

BankAssist AI chatbot is an end-to-end Generative AI-powered
banking customer support assistant designed to simplify
customer complaint analysis in the BFSI domain.

The application uses a Large Language Model to analyze
customer complaints, identify their urgency, classify
customer sentiment, recommend the appropriate department
and generate professional suggested responses.

It is designed as a decision-support system for banking
customer support executives, with human review required
before taking any action.

## Business Problem

Banking customer support teams receive various complaints
related to:

- Unauthorized transactions
- Credit and debit card issues
- ATM transaction failures
- Account-related queries
- Loan enquiries
- Banking service disruptions

Manual complaint analysis can be time-consuming and may
result in inconsistent classification and prioritization.

BankAssist AI demonstrates how Generative AI can assist
support teams with these activities.

## Key Features

- AI-powered complaint classification
- Complaint priority identification
- Customer sentiment analysis
- Department recommendation
- Automated complaint summarization
- Professional suggested response generation
- Pydantic-based structured output validation
- GraphQL API integration
- Responsive React dashboard
- Input validation and frontend error handling
- Environment-based API credential management
- Prompt-based safety constraints
- Human review requirement

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, JavaScript, CSS, Vite |
| Backend | Python, FastAPI |
| API | GraphQL, Strawberry |
| API Testing | GraphiQL, Swagger UI |
| LLM | Google Gemini |
| AI Orchestration | LangChain |
| Prompt Engineering | ChatPromptTemplate |
| Chain Composition | LCEL |
| Output Validation | Pydantic |
| Configuration | Python-dotenv |
| Version Control | Git, GitHub |

## System Architecture

```mermaid
flowchart TD
    A[Banking Support Executive] --> B[React Dashboard]
    B --> C[GraphQL API Service]
    C --> D[FastAPI Backend]
    D --> E[Strawberry GraphQL Resolver]
    E --> F[LangChain AI Service]
    F --> G[ChatPromptTemplate]
    G --> H[Google Gemini LLM]
    H --> I[Pydantic Structured Output]
    I --> J[GraphQL Response]
    J --> K[React Analysis Dashboard]
    K --> L[Human Review]
```

## Application Workflow

1. The support executive enters a customer complaint.
2. React validates the input.
3. A GraphQL mutation sends the complaint to FastAPI.
4. The GraphQL resolver invokes the LangChain AI service.
5. ChatPromptTemplate constructs the model input.
6. Gemini generates structured complaint analysis.
7. Pydantic validates the generated response.
8. The result is returned through GraphQL.
9. React displays the analysis.
10. The support executive reviews the recommendation.

## GenAI Processing Pipeline

```mermaid
flowchart LR
    A[Customer Complaint] --> B[Prompt Template]
    B --> C[System and Human Messages]
    C --> D[Gemini LLM]
    D --> E[Structured Output]
    E --> F[Pydantic Validation]
    F --> G[Complaint Analysis]
```

The core LangChain pipeline uses LCEL:

```python
structured_llm = llm.with_structured_output(
    ComplaintAnalysis
)

chain = prompt_template | structured_llm
```

## Project Structure

```text
bankassist-ai/
├── backend/
│   ├── main.py
│   ├── ai_service.py
│   ├── models.py
│   ├── schema.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── graphql.js
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── screenshots/
├── .gitignore
└── README.md
```

## Prerequisites

- Python 3.10 or above, compatible with installed packages
- Node.js version compatible with the installed Vite version
- npm
- Git
- Google Gemini API key

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/bankassist-ai.git
cd bankassist-ai
```

### 2. Backend setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

For Linux or macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file inside the backend directory.

```env
GOOGLE_API_KEY=your_google_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

Obtain a Gemini API key from:

https://aistudio.google.com/apikey

Use a model supported by your API account and integration.
If the model is hardcoded in ai_service.py, update it there.

Never commit your actual API key to GitHub.

### 4. Start the backend

```bash
python -m uvicorn main:app --reload
```

Backend URL:

http://127.0.0.1:8000

### 5. Frontend setup

Open a separate terminal from the project root.

```bash
cd frontend
npm install
npm run dev
```

Frontend URL:

http://localhost:5173

## API Endpoints

| Endpoint | Purpose |
|---|---|
| / | Application welcome message |
| /health | Backend health check |
| /docs | FastAPI Swagger documentation |
| /graphql | GraphQL API and GraphiQL interface |

## GraphQL API Example

```graphql
mutation AnalyzeComplaint($message: String!) {
  analyzeComplaint(message: $message) {
    category
    priority
    sentiment
    department
    summary
    response
  }
}
```

GraphQL variables:

```json
{
  "message": "Someone made an unauthorized transaction using my credit card."
}
```

## Sample AI Response

The following is an illustrative response:

```json
{
  "data": {
    "analyzeComplaint": {
      "category": "Unauthorized Transaction",
      "priority": "High",
      "sentiment": "Negative",
      "department": "Fraud Management",
      "summary": "Customer reports an unauthorized credit card transaction.",
      "response": "Please contact your bank's official fraud support channel immediately."
    }
  }
}
```

## Structured Output Schema

The application uses Pydantic to validate the LLM output.

| Field | Data Type |
|---|---|
| category | String |
| priority | Low, Medium or High |
| sentiment | Positive, Neutral or Negative |
| department | String |
| summary | String |
| response | String |

Structured output makes AI-generated responses easier
to integrate with traditional enterprise applications.

## Example Banking Use Cases

| Complaint | Expected Priority |
|---|---|
| Unauthorized credit card transaction | High |
| ATM cash withdrawal failure | High |
| Blocked debit card | Medium |
| Home loan enquiry | Low |
| Savings account enquiry | Low |

These priorities follow demonstration rules and are
not official banking policies.

## Application Screenshots

### Customer Support Dashboard

![Dashboard](screenshots/dashboard.png)

### AI Complaint Analysis

![Complaint Analysis](screenshots/complaint-analysis.png)

### GraphQL API Testing

![GraphiQL](screenshots/graphiql.png)

## Security and Responsible AI

- API credentials are stored on the backend.
- Sensitive credentials are excluded from version control.
- Customer complaints are treated as untrusted input.
- Prompt instructions discourage unsupported banking claims.
- The model is instructed not to request passwords,
  PINs or OTPs.
- AI-generated recommendations require human review.
- The application does not execute financial transactions.

Prompt-based controls are not sufficient for production
banking security. Use synthetic data for demonstrations.

## Testing Strategy

The application can be evaluated using:

- Functional complaint analysis tests
- Invalid input validation tests
- GraphQL API testing through GraphiQL
- Frontend error-handling tests
- Structured output validation tests
- Prompt injection resistance tests
- Backend availability tests

Potential LLM evaluation metrics include:

- Classification accuracy
- Priority accuracy
- Fraud detection recall
- Structured output validity
- Response relevance
- Hallucination rate
- Response latency
- Token consumption

## Future Enhancements

- Retrieval-Augmented Generation (RAG)
- Banking policy document retrieval
- Embeddings and vector database integration
- LangGraph conditional workflows
- Human-in-the-loop approval workflows
- Authentication and role-based access control
- Complaint history and database persistence
- Personally identifiable information masking
- LLM evaluation and observability
- Docker containerization
- CI/CD pipeline integration
- Cloud deployment

## Limitations

This application is a learning-oriented Generative AI
proof of concept.

It does not connect to actual banking systems, perform
financial transactions or guarantee factual correctness.

The current version does not implement RAG, vector
databases or LangGraph.

## Learning Outcomes

This project demonstrates practical understanding of:

- Generative AI application development
- LLM API integration
- Prompt engineering
- LangChain and LCEL
- Pydantic structured output
- Python backend development
- FastAPI and GraphQL
- React frontend development
- End-to-end AI application architecture
- Responsible AI considerations in BFSI

## Author

Developed by YOUR_NAME

GenAI | Python | Full-Stack Development | BFSI

GitHub: https://github.com/YOUR_USERNAME

## Disclaimer

This project is intended for educational and portfolio
purposes only. It is not a production banking application
or financial advisory system.

