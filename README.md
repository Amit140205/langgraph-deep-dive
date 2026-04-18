# LangGraph Workflow Examples

A collection of practical LangGraph workflow implementations demonstrating core concepts — from simple state machines to complex agentic systems with tool use and persistence.

---

## 📁 Repository Structure

```
.
├── 0_test_installation.ipynb        # Verify LangGraph installation
├── 1_bmi_workflow.ipynb             # Sequential workflow — BMI calculator
├── 2_simple_llm_workflow.ipynb      # Single-node LLM Q&A
├── 3_prompt_chaining.ipynb          # Multi-step blog generation with scoring
├── 4_parallel_workflow_batsman.ipynb # Parallel execution — cricket stats
├── 5_essay_workflow.ipynb           # Parallel evaluation with reducer pattern
├── 6_conditional_workflow_quadratic.ipynb  # Conditional routing — quadratic solver
├── 7_customer_review_workflow.ipynb # Sentiment-based branching
├── 8_post_generator_iterative.ipynb # Iterative refinement loop
├── 9_chatbot.ipynb                  # Stateful chatbot with MemorySaver
├── 10_persistance.ipynb             # Checkpoints and time-travel
├── 11_fault_tolerance.ipynb         # Fault tolerance (Colab link)
├── 14_langraph_tools.ipynb          # Tool integration — search, calculator, stock price
└── 20_langgraph_rag.ipynb           # RAG agent with PDF retrieval and FAISS
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- An OpenAI API key

### Installation

```bash
pip install langgraph langchain-openai langchain-community python-dotenv pydantic requests faiss-cpu pypdf langchain-text-splitters
```

### Environment Setup

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
STOCK_PRIZE_API_KEY=your_alphavantage_api_key   # Required for notebook 14 only
```

---

## 📓 Notebook Descriptions

### `0_test_installation.ipynb`
Confirms LangGraph is correctly installed by importing `StateGraph`.

---

### `1_bmi_workflow.ipynb`
A beginner-friendly sequential workflow that:
- Accepts `weight_kg` and `height_m` as input state
- Calculates BMI in one node
- Labels the result (Underweight / Normal / Overweight / Obese) in the next

**Concepts:** `TypedDict` state, sequential edges, `graph.compile()`

---

### `2_simple_llm_workflow.ipynb`
A minimal single-node workflow that sends a user question to GPT-4o-mini and returns the answer.

**Concepts:** LLM integration, `ChatOpenAI`, basic state flow

---

### `3_prompt_chaining.ipynb`
A three-stage blog generation pipeline:
1. Generate an outline from a topic
2. Write a full blog from the outline
3. Score the blog out of 10

**Concepts:** Prompt chaining, multi-step LLM workflows

---

### `4_parallel_workflow_batsman.ipynb`
Calculates three cricket batting statistics in parallel:
- Strike Rate
- Balls Per Boundary
- Boundary Percentage

All three nodes run simultaneously and feed into a final summary node.

**Concepts:** Fan-out/fan-in, parallel node execution, partial state returns (`{"key": value}`)

---

### `5_essay_workflow.ipynb`
Evaluates an essay across three dimensions in parallel:
- Clarity of thought
- Depth of analysis
- Language quality

Uses `pydantic` structured output and `Annotated[list[int], operator.add]` to aggregate scores into a final evaluation.

**Concepts:** `with_structured_output`, `Annotated` reducer, parallel evaluation

---

### `6_conditional_workflow_quadratic.ipynb`
Solves a quadratic equation and routes to the correct outcome node based on the discriminant:
- `real_roots` — two distinct real roots
- `repeated_roots` — one repeated root
- `no_real_roots` — no real solution

**Concepts:** `add_conditional_edges`, `Literal` return types, conditional branching

---

### `7_customer_review_workflow.ipynb`
An automated customer review handler:
1. Detects sentiment (positive / negative)
2. Routes positive reviews to a thank-you response
3. Routes negative reviews through a diagnosis step (issue type, tone, urgency) before generating an empathetic reply

**Concepts:** Multi-branch conditional routing, structured output schemas, `pydantic` models

---

### `8_post_generator_iterative.ipynb`
Generates, evaluates, and iteratively improves a social media post:
1. Generate a post on a given topic
2. Evaluate it against humor, originality, and format criteria
3. If rejected and within `max_iteration`, refine and re-evaluate

Tracks all post and feedback history using `Annotated[list[str], operator.add]`.

**Concepts:** Iterative loops, self-referencing edges, iteration control, history tracking

---

### `9_chatbot.ipynb`
A stateful conversational chatbot built with:
- `add_messages` for automatic message list management
- `MemorySaver` checkpointer for session persistence
- `thread_id` config for multi-user isolation

**Concepts:** Conversation state, `BaseMessage`, `HumanMessage`, `MemorySaver`, `thread_id`

---

### `10_persistance.ipynb`
Demonstrates LangGraph's persistence and time-travel capabilities:
- `InMemorySaver` checkpointer attached to a joke workflow
- `get_state(config)` to inspect current state
- `get_state_history(config)` to view all past checkpoints
- Re-running from a specific `checkpoint_id`
- `update_state()` to patch state mid-execution

**Concepts:** `InMemorySaver`, checkpoints, time-travel, state introspection

---

### `11_fault_tolerance.ipynb`
Links to a Google Colab notebook covering fault-tolerant graph execution.

---

### `14_langraph_tools.ipynb`
Integrates external tools into a LangGraph agent:
- **DuckDuckGoSearchRun** — web search
- **Calculator** — basic arithmetic via a custom `@tool`
- **Stock price lookup** — Alpha Vantage API via a custom `@tool`

Demonstrates two graph patterns:
1. **Without loop** — tool result returned directly to user (raw output)
2. **With loop** — tool result passed back through the LLM for a natural language response

**Concepts:** `bind_tools`, `ToolNode`, `tools_condition`, custom tools, ReAct-style agents

---

### `20_langgraph_rag.ipynb`
A Retrieval-Augmented Generation (RAG) agent that answers questions from a PDF document:
1. Loads and chunks a PDF using `PyPDFLoader` and `RecursiveCharacterTextSplitter`
2. Embeds chunks with `OpenAIEmbeddings` and stores them in a `FAISS` vector store
3. Exposes retrieval as a `@tool` that the LLM can call on demand
4. Routes through `ToolNode` and loops back to the LLM for a natural language answer

**Concepts:** `PyPDFLoader`, `FAISS`, `OpenAIEmbeddings`, RAG pattern, `ToolNode`, `tools_condition`

---

## 📦 Dependencies

| Package | Purpose |
|--------|---------|
| `langgraph` | Core workflow framework |
| `langchain-openai` | GPT model integration |
| `langchain-community` | DuckDuckGo search, PyPDFLoader, FAISS |
| `langchain-core` | Messages, tools, base classes |
| `langchain-text-splitters` | Document chunking |
| `python-dotenv` | Environment variable loading |
| `pydantic` | Structured output schemas |
| `requests` | HTTP calls for stock price API |
| `faiss-cpu` | Vector similarity search |
| `pypdf` | PDF parsing |

---
