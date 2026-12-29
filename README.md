# AI Financial Research Assistant

A proposed AI-powered financial research and learning assistant that
combines **Retrieval-Augmented Generation (RAG)**, **Model Context
Protocol (MCP)** tools, and **Python-verified calculations** to help
students and beginner investors understand financial information using
cited sources.

> **Project status:** Design proposal only. The system has not been
> built or implemented yet.\
> **Scope:** Education and research only --- it does not provide
> personalized buy or sell recommendations.

## Project Overview

Financial terms, annual reports, market data, and financial ratios can
be difficult for beginners to understand. Generic chatbots may also
provide inaccurate figures, unsupported claims, or mix facts with
opinions.

The proposed assistant aims to address these problems by: - Retrieving
explanations and relevant passages from trusted financial documents. -
Fetching current financial prices and fundamentals through MCP-connected
data tools. - Performing financial calculations with Python rather than
relying on the language model for arithmetic. - Showing the source and
retrieval date for factual information. - Separating cited facts from
clearly labelled interpretation. - Refusing personalized
investment-advice requests and offering educational alternatives.

## Key Problems and Proposed Solutions

  -----------------------------------------------------------------------
  Beginner's challenge                Proposed solution
  ----------------------------------- -----------------------------------
  Financial terminology and annual    RAG retrieval explains terms and
  reports are difficult to            summarizes trusted documents.
  understand.                         

  Chatbots may guess or state         MCP supplies live data, while
  incorrect financial figures.        Python performs calculations.

  Answers may lack reliable sources   Facts include source citations and
  and dates.                          retrieval dates.

  Facts and opinions can be mixed     A fixed answer format separates
  together.                           cited facts from labelled
                                      interpretation.

  Financial information can be hard   Plain-language educational
  for beginners to follow.            explanations, without buy or sell
                                      advice.
  -----------------------------------------------------------------------

## Proposed Technology Stack

  -----------------------------------------------------------------------
  Area                    Proposed technology     Responsibility
  ----------------------- ----------------------- -----------------------
  Frontend                Next.js                 Responsive chat
                                                  interface, cited
                                                  answers, and comparison
                                                  views.

  Backend                 FastAPI                 Async, typed API
                                                  endpoints, sessions,
                                                  chat, and tool
                                                  orchestration.

  Agent workflow          LangGraph               Maintains workflow
                                                  state and decides which
                                                  tools to call.

  Language model          Claude Sonnet           Plans tool calls and
                                                  explains results in
                                                  plain language; does
                                                  not perform financial
                                                  arithmetic.

  Financial data / MCP    FastMCP and yfinance    Exposes financial-data
                                                  tools and retrieves
                                                  prices and fundamentals
                                                  with source and date.

  Alternative data        Finnhub                 Identified as an open
  provider                                        alternative to
                                                  yfinance; provider
                                                  choice remains
                                                  undecided.

  Vector database         Qdrant                  Stores and retrieves
                                                  relevant document
                                                  passages.

  Keyword retrieval       BM25                    Finds exact financial
                                                  terms such as EBITDA.

  Embeddings              bge-m3                  Supports meaning-based
                                                  retrieval of relevant
                                                  text.

  Reranking               Reranker                Re-scores retrieved
                                                  passages so the most
                                                  relevant context
                                                  reaches the model.

  Calculations            Python                  Deterministic
                                                  calculations such as
                                                  P/E, margins, growth,
                                                  and comparisons.

  Relational database     PostgreSQL              Stores chat history,
                                                  sessions, and source
                                                  metadata.

  Cache                   Redis                   Caches sessions and
                                                  repeated live-data
                                                  requests.

  Observability           Langfuse                Traces prompts, tool
                                                  calls, and latency.

  RAG evaluation          RAGAS                   Evaluates
                                                  retrieval-grounded
                                                  answer faithfulness and
                                                  relevance.

  Deployment              Docker Compose          Runs the proposed
                                                  services together in a
                                                  reproducible stack.
  -----------------------------------------------------------------------

## Proposed System Architecture

The model is responsible for reasoning, tool selection, and explanation.
External tools retrieve financial information and perform calculations.

1.  **User interface:** The user submits a financial question through
    the Next.js chat interface.
2.  **Guardrail and intent router:** The request is classified.
    Personalized investment-advice requests are refused with a polite
    educational alternative.
3.  **LangGraph agent:** For permitted educational questions, the agent
    plans the required tool calls and maintains conversation state.
4.  **RAG tool:** Qdrant and the reranker retrieve relevant glossary
    entries and annual-report passages.
5.  **MCP server:** FastMCP exposes financial-data tools, proposed to
    use yfinance for live prices and fundamentals.
6.  **Python calculator:** Python calculates ratios and comparisons from
    retrieved or live data. The LLM is not used for arithmetic.
7.  **Answer composer:** Results are organized into a fixed JSON
    response structure.
8.  **User interface:** The final answer displays citations, dates,
    verified calculations, and the distinction between facts and
    interpretation.

### Answer Structure

The proposed response format contains: - **Cited Facts:** Factual
statements with their source and retrieval date. - **Verified
Calculations:** Values calculated by Python. - **Labelled
Interpretation:** An explanation clearly distinguished from factual
data.

## User Workflow

1.  Open the application and view the question box.
2.  Enter a financial question, such as "What is Company A's P/E?"
3.  The system identifies the intent (for example, a financial term,
    report, live-data question, or comparison).
4.  The guardrail checks the request. Advice requests are refused;
    educational requests continue.
5.  LangGraph plans which tools are needed.
6.  RAG retrieves relevant glossary or report passages when required.
7.  MCP retrieves live prices and fundamentals when required.
8.  Python performs financial calculations when required.
9.  The system checks and organizes sources, dates, and numerical
    results.
10. The answer composer creates the structured response.
11. The user receives an understandable answer with citations, dates,
    verified calculations, and facts separated from interpretation.

## Main Requirement Areas

-   **Frontend:** Chat UI with a facts-versus-interpretation answer
    view, visible sources and dates, and a Python-calculation indicator.
-   **Backend:** API service for chat, sessions, and tool orchestration,
    with async typed endpoints and caching.
-   **AI and LLM:** Tool-calling agent using a fixed answer schema.
-   **Financial data integration:** MCP tools for timestamped prices and
    fundamentals, with a swappable provider.
-   **Knowledge retrieval:** Hybrid keyword and semantic search with
    reranking over a financial glossary and reports.
-   **Database and storage:** Relational storage, cache, and vector
    database for sessions, source metadata, and document chunks.
-   **Security and guardrails:** Intent checks, advice refusal, safe
    input handling, and API-key protection.
-   **Testing and deployment:** Tracing, RAG evaluation, guardrail and
    failure tests, and containerized deployment.

## Development Roadmap – Three Phases

The AI Financial Research Assistant will be developed incrementally through three phases. Each phase will introduce additional capabilities, starting with a simple financial chatbot and progressing towards a complete AI-powered financial research assistant.

The objective is to build and validate each version before moving to the next phase.

### Phase 1 – Version 1.0: Basic Financial Chatbot

**Objective:** Develop a simple AI chatbot that understands and explains basic financial concepts in beginner-friendly language.

**Planned Features:**
- Simple conversational chatbot interface.
- Integration with an LLM API for AI-generated responses.
- Explanations of financial terms such as EBITDA, P/E ratio, ROI, and EPS.
- Basic conversational context and chat history within a session.
- Educational financial question-answering.
- Basic input handling and error management.

**Proposed Technologies:**
- Frontend: Streamlit
- Backend and application logic: Python
- AI Model: Claude API or another suitable LLM API
- Configuration: Python virtual environment and environment variables.

**Expected Outcome:**

A functional financial chatbot capable of answering basic financial questions and explaining financial concepts in simple language.

### Phase 2 – Version 2.0: Knowledge-Based Financial Assistant

**Objective:** Upgrade the basic chatbot with document understanding, trusted financial knowledge retrieval, and basic financial market data integration.

**Planned Features:**
- Upload and process financial PDF documents and annual reports.
- Extract and divide documents into smaller text chunks.
- Implement Retrieval-Augmented Generation (RAG).
- Generate embeddings for financial document passages.
- Store and retrieve document embeddings using Qdrant.
- Retrieve relevant information before generating answers.
- Provide source citations and document references.
- Integrate yfinance for basic stock prices and company fundamentals.
- Introduce basic Python-based financial calculations.
- Develop backend API endpoints for application communication.

**Proposed Technologies:**
- Frontend: Streamlit
- Backend: FastAPI
- AI Model: Claude API
- RAG: Document processing and retrieval pipeline
- Vector Database: Qdrant
- Embedding Model: bge-m3
- Financial Data: yfinance
- Database: PostgreSQL

**Expected Outcome:**

A knowledge-based financial assistant that can answer questions using uploaded financial documents, provide relevant source references, retrieve basic market information, and perform simple financial calculations.

### Phase 3 – Version 3.0: Complete AI Financial Research Assistant

**Objective:** Transform the knowledge-based assistant into an intelligent financial research agent capable of coordinating multiple tools, retrieving financial information, performing verified calculations, and generating structured research answers.

**Planned Features:**

**1. AI Agent and Workflow Management**
- Integrate LangGraph for agent orchestration.
- Manage multi-step financial research workflows.
- Select appropriate tools based on user intent.
- Maintain workflow state and conversation context.

**2. MCP-Based Financial Data Integration**
- Develop an MCP server using FastMCP.
- Expose financial data retrieval functions as MCP tools.
- Integrate yfinance for financial prices and company fundamentals.
- Keep the financial data provider replaceable, with Finnhub as a proposed alternative.

**3. Verified Financial Calculations**
- Implement a dedicated Python calculation engine.
- Calculate financial ratios such as P/E, EPS, and net margin.
- Calculate revenue growth and other supported financial metrics.
- Compare multiple companies using verified numerical inputs.
- Prevent the LLM from performing financial arithmetic.

**4. Advanced RAG Implementation**
- Integrate hybrid retrieval using BM25 and vector search.
- Use bge-m3 for semantic embeddings.
- Implement a reranker to improve retrieved document relevance.
- Improve citation accuracy and source-grounded responses.

**5. Structured Answers and Safety**
- Implement a fixed JSON response structure.
- Separate cited facts from labelled interpretation.
- Display financial data sources and retrieval dates.
- Add guardrails to refuse personalized investment advice.
- Provide educational alternatives when prohibited advice is requested.

**6. Monitoring, Evaluation and Deployment**
- Integrate Langfuse for monitoring prompts, tool calls, and application performance.
- Use RAGAS to evaluate retrieval and answer quality.
- Test tool failures, guardrails, and incorrect or missing data.
- Containerize application services using Docker Compose.

**Proposed Technologies:**
- Frontend: Next.js
- Backend: FastAPI
- Agent Framework: LangGraph
- LLM: Claude Sonnet
- MCP Integration: FastMCP
- Financial Data: yfinance / Finnhub
- Vector Database: Qdrant
- Keyword Retrieval: BM25
- Embeddings: bge-m3
- Reranking: Reranker
- Calculations: Python
- Relational Database: PostgreSQL
- Caching: Redis
- Monitoring: Langfuse
- Evaluation: RAGAS
- Deployment: Docker Compose

**Expected Outcome:**

A complete AI Financial Research Assistant that combines document-based knowledge retrieval, MCP-connected financial data tools, Python-verified calculations, and AI-powered explanations to deliver structured, source-backed financial research.

### Phase-Wise Development Comparison

| Capability | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| Financial chatbot | Yes | Yes | Yes |
| Financial explanations | Yes | Yes | Yes |
| PDF understanding | No | Yes | Yes |
| RAG implementation | No | Basic | Advanced |
| Source citations | No | Yes | Yes |
| Market data integration | No | Basic | MCP tools |
| Python calculations | No | Basic | Advanced |
| Company comparison | No | Basic | Advanced |
| AI agent orchestration | No | No | LangGraph |
| Advanced retrieval | No | No | Hybrid + Reranking |
| Monitoring and evaluation | Basic testing | Basic testing | Langfuse + RAGAS |

### Development Strategy

The project will follow an incremental development approach:

1. **Phase 1 – Build the Foundation:** Develop a working financial chatbot and establish the basic application structure.
2. **Phase 2 – Add Financial Knowledge:** Introduce document processing, RAG, citations, market data integration, and basic calculations.
3. **Phase 3 – Build the Intelligent Research Agent:** Integrate LangGraph, MCP tools, advanced retrieval, verified calculations, guardrails, monitoring, and deployment.

Each phase will be tested and validated before progressing to the next version.

**Note:** All three phases represent the proposed development plan. Features will be considered implemented only after development and successful testing.

## Team

  Role            Name
  --------------- ---------------------
  Team Leader     Manoj S
  Team Member 1   Kanimozhi S
  Team Member 2   Mohamed Aslam Ali B
  Team Member 3   Jineeswari M

## Important Scope and Limitations

-   This repository currently documents a **proposed design**, not a
    working application.
-   The technology choices and architecture describe the proposal and
    should not be treated as implemented features.
-   The financial data provider decision between yfinance and Finnhub is
    still open.
-   The assistant is intended for education and research only; it must
    not provide personalized buy or sell advice.

## Reference

The project design and proposed workflow are documented in the
presentation:

**AI_Financial_Research_Assistant.pptx**
