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
