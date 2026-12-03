
### Evaluation Fundamental
- Why traditional automation is insufficient
- Deterministic vs non-deterministic systems
- LLM variability
- Evaluation dimensions
- Golden datasets
- Human evaluation
- LLM-as-a-judge

Test Case
      ↓
Dataset
      ↓
LLM Application
      ↓
Trace
      ↓
Evaluator
      ↓
Score
      ↓
Experiment
      ↓
Regression

**QA Mapping**

| QA Concept       | AI Evaluation          |
| ---------------- | ---------------------- |
| Test case        | Dataset example        |
| Test suite       | Evaluation dataset     |
| Assertion        | Evaluator              |
| Expected result  | Reference answer       |
| Test execution   | Experiment             |
| Test report      | Evaluation results     |
| Regression suite | Evaluation dataset     |
| Defect           | Failed/poor evaluation |
| CI gate          | Evaluation threshold   |

### LangSmith Architecture (Session-1)

#### Explain
Application
    │
    ├── Prompt
    ├── LLM
    ├── Retriever
    ├── Tool
    └── Agent
           │
           ▼
       LangSmith
           │
      ┌────┼────┐
	▼                   ▼                ▼
   Traces            Runs           Evaluations


#### Introduce:

- Projects
- Runs
- Traces
- Threads
- Metadata
- Tags
- Feedback
- Datasets

Build a tiny Python application.

```
Question
   ↓
LLM
   ↓
Answer
   ↓
LangSmith trace
```

Then deliberately introduce a bad answer.

Show the team how to investigate the trace.

### Tracing, Observability & Debugging (Session-2)
#### Traces

```
Request
  │
  ├── Prompt
  │
  ├── Retriever
  │     ├── Document 1
  │     ├── Document 2
  │     └── Document 3
  │
  ├── LLM
  │
  └── Final Response
```

Then show how LangSmith helps inspect each step.
#### Important concepts

Teach:

- Runs
- Nested runs
- Trace hierarchy
- Inputs
- Outputs
- Latency
- Tokens
- Cost
- Metadata
- Tags
- Errors

Then introduce:

#### RAG debugging

```
Question
   ↓
Retriever
   ↓
Wrong documents
   ↓
LLM
   ↓
Wrong answer
```

The LLM may not actually be the problem.  The retriever may be.

This is where **AI QA becomes much more interesting than traditional UI automation.**

### Datasets + Evaluators (Session-3)
###### Dataset

Example:

```
{
  "question": "What is the refund period?",
  "reference_answer": "30 days"
}
```

Create perhaps: **50–100 evaluation cases.** Then introduce evaluators.

#### **Evaluator categories**

#### 1. Exact / deterministic evaluator

Good for things like:

```
JSON schema
Required fields
Forbidden words
HTTP status
SQL result
Tool invocation
```

Example:

```
assert response["status"] == "success"
```

#### 2. Semantic evaluator

Example:

```
Expected:
The refund period is 30 days.

Actual:
Customers can request their money back within
thirty calendar days.
```

Not exact.

But semantically correct.
#### 3. LLM-as-a-Judge

For example:

```
Evaluate the answer from 1–5.

Criteria:
1. Correctness
2. Relevance
3. Completeness
4. Groundedness
```

Required more hands on.

#### One very important topic: evaluator quality

Don't teach:

> "LLM judge = truth."

Teach:

> **"The evaluator itself needs validation."**

This is one of the biggest mistakes teams make.

For example:

```
LLM Application
       ↓
LLM Judge
       ↓
Score
```

But:

```
How do we know the Judge is correct?
```

Therefore:

```
Human evaluation
       ↓
Golden evaluation set
       ↓
Judge calibration
       ↓
LLM evaluator
```

This should become part of evaluation methodology.