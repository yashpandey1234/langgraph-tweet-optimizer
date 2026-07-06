# LangGraph Iterative Agent — Cyclical Graphs & Self-Correcting Generation

A follow-up learning repo exploring **cycles (loops)** in LangGraph — a graph that can route back to an earlier node and repeat itself until a quality condition is met — built as a self-improving X (Twitter) post generator with a generate → evaluate → optimize loop.

## 📌 Why this repo

Earlier repos covered sequential chains, parallel fan-out/fan-in, and one-shot conditional branching. Real generation tasks often aren't "one and done" — they need to **generate, critique, and refine repeatedly** until output quality is acceptable, or until a retry budget runs out. This repo documents learning that cyclical pattern: a conditional edge that can loop a graph back on itself instead of just moving forward.

## 🧠 Concepts Learned

- **Cyclical graphs (loops)** — an edge from `optimize` back to `evaluate`, allowing the graph to repeat the evaluate → optimize cycle multiple times instead of a strictly forward-only flow.
- **Conditional edge with an explicit routing map** — `add_conditional_edges('evaluate', route_evaluation, {'approved': END, 'needs_improvement': 'optimize'})`, mapping router return values directly to named destination nodes (including `END`).
- **Generate → Evaluate → Optimize (multi-role agent pattern)** — using three separate LLM instances (`generator_llm`, `evaluator_llm`, `optimizer_llm`) each with a distinct persona/system prompt, mimicking a writer, a critic, and an editor working together.
- **Iteration counters & stopping conditions** — tracking `iteration` vs. `max_iteration` in state so the loop terminates safely even if the evaluator never approves the output (preventing infinite loops).
- **Structured, criteria-based evaluation** — a Pydantic schema (`TweetEvaluation` with `evaluation: Literal["approved", "needs_improvement"]` and a `feedback` string) so the critic's judgment is machine-readable and directly drives routing.
- **Explicit rejection rules in prompts** — encoding hard "auto-reject" criteria (character limits, format bans, generic closing lines) directly into the evaluator's prompt for consistent, strict grading.
- **Full history tracking via reducers** — using `Annotated[list[str], operator.add]` for both `tweet_history` and `feedback_history`, so every draft and every round of feedback across the whole loop is preserved and inspectable at the end, not just the final result.

## 🛠️ Tech Stack

| Category | Tools/Libraries |
|---|---|
| Orchestration | [LangGraph](https://pypi.org/project/langgraph/) (cyclical `add_conditional_edges`) |
| LLM Framework | [LangChain](https://python.langchain.com/) (`langchain-core`, `langchain-groq`) |
| LLM Provider | [Groq API](https://groq.com/) — `llama-3.3-70b-versatile` (3 separate role-based instances) |
| Structured Output | [Pydantic](https://docs.pydantic.dev/) (`BaseModel`, `Field`, `Literal`) |
| Message Types | `SystemMessage` / `HumanMessage` (`langchain_core.messages`) for persona-driven prompting |
| Language | Python 3.11+ (`typing.Annotated`, `operator.add` as a state reducer) |
| Env Management | `python-dotenv` |
| Notebook Environment | Jupyter Notebook |

## 📂 Notebook in this repo

| Notebook | What it demonstrates |
|---|---|
| `8_X_post_generator.ipynb` | A **self-correcting generation loop**: generates a tweet on a given topic, has a strict critic LLM evaluate it against explicit criteria (originality, humor, punchiness, virality, format), and — if rejected — sends it to an optimizer LLM for a rewrite, looping back to evaluation again, up to a maximum number of iterations, while preserving the full history of every draft and every piece of feedback. |

## 🚀 Real-World Problems This Pattern Can Solve

The **generate → critique → refine loop with a stopping condition** is one of the most powerful patterns for producing high-quality AI output, because it builds in self-correction instead of accepting the first draft:

- **Marketing/social media content generation at scale** — direct extension of this notebook: auto-generating and self-refining ad copy, captions, or posts until they meet a brand's quality bar, without a human reviewing every single draft.
- **Automated code review & fixing loops** — generate code → have a critic model check it against style/correctness rules → auto-fix and re-check, similar to how many AI coding agents work today.
- **Essay/report writing assistants** — draft → critique against a rubric → revise, repeatedly, before presenting a final polished version to the user (extends the earlier UPSC essay evaluator into an active writer, not just a grader).
- **Legal/compliance document drafting** — generate a clause or contract section → check against compliance rules → revise until it passes, reducing manual legal review cycles.
- **Customer email/response drafting** — generate a support reply → evaluate tone/policy-compliance → refine until approved, before it's ever sent to a customer.
- **Ad creative / A-B copy testing pipelines** — iteratively refine creative copy against predicted engagement criteria before it ever reaches a human marketer.
- **Automated research summarization** — generate a summary → critique for accuracy/completeness against source material → refine, reducing hallucination and improving faithfulness.
- **Product description generation for e-commerce** — generate → check against SEO/brand-voice/length rules → refine automatically, useful for stores with thousands of SKUs.

The common thread: **any task where "first draft quality" isn't good enough, and a repeatable critique-and-refine cycle can close the gap automatically** is a strong fit for this iterative agent pattern — it's the foundation of most modern "self-improving" AI agents.

## ⚙️ Setup

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the root (use `.env.example` as a template) and add your own key:

```
GROQ_API_KEY="your-groq-api-key-here"
```

Then run the notebook via Jupyter:

```bash
jupyter notebook
```

## 📦 requirements.txt

```
langgraph
langchain-core
langchain-groq
python-dotenv
pydantic
```

## 🗺️ Next Steps / Roadmap

- [ ] Add a human-in-the-loop approval step before publishing the final approved tweet
- [ ] Log iteration count and final evaluation scores to compare "how many rounds it typically takes" across topics
- [ ] Extend the same generate-evaluate-optimize loop to other content types (LinkedIn posts, product descriptions)
- [ ] Add checkpointing so long-running or paused generation loops can be resumed
- [ ] Experiment with different models per role (e.g., a cheaper model for generation, a stronger model for evaluation)

---

*This repo is a continuation of my LangGraph learning log, focused on cyclical, self-correcting agent workflows.*
