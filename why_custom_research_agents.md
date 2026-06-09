# Why build your own research agents if LLMs already do agentic search?

For the prompt you just ran, you probably shouldn't. A frontier model with built-in web search would've given you a comparable RAG survey faster and with less code to maintain.

The question is really *when does the custom pipeline earn its keep?* The dividing line is **control and provenance vs. convenience**.

---

## Reasons to build your own

1. **Source control.**
   Your planner forces Tavily-broad-then-targeted-arXiv, restricts arXiv to specific domains, and dedups by DOI. Built-in search picks its own sources opportunistically. If you need to guarantee "only peer-reviewed sources" or "only our internal corpus," you have to own the retrieval.

2. **Proprietary / unreachable data.**
   The biggest one. A provider's agentic search hits the open web. It cannot query your company wiki, a paywalled journal API, an EHR database, or an internal vector store. The moment your knowledge lives behind your own walls, DIY isn't optional.

3. **Provenance & reproducibility.**
   Your app records every tool call, stores history in a DB, exposes per-step progress, and produces numbered citations with links. Built-in agentic search is largely a black box — you often can't show *exactly* what it retrieved or reproduce it. For research, compliance, or anything audited, that traceability is the product.

4. **Process you design, not process it improvises.**
   You built a *reflective* loop — a dedicated editor agent reviews the draft. The model's own search stops when it subjectively feels done; it won't reliably follow a multi-stage methodology (broad → targeted → rank → draft → critique → finalize) that you've specified.

5. **Guaranteed output shape.**
   Your writer agent enforces abstract/sections/References/word counts. Chat search gives you whatever prose comes back.

6. **Cost, model routing, and tool depth.**
   You run a cheap `o4-mini` planner and `gpt-4.1-mini` workers, and your arXiv tool downloads and extracts full PDF text rather than snippets. You control the budget and how deep each tool digs.

7. **Productization.**
   Yours is a FastAPI service with task IDs and progress polling — something other systems can call. Built-in chat search isn't an embeddable API with your UX and SLAs.

---

## The honest counter-case

- Providers are often *better at the search part itself* — query reformulation, freshness, reranking — than a hand-rolled loop.
- You own the orchestration bugs. The project needed five fixes just to run locally (encoding, threading, template API, history tuple mismatch). That maintenance never stops.
- For one-off or low-stakes questions, custom agents are pure overhead.
- The line is blurring. Much of "agent building" is now thin wrappers; provider tool-use + a sharp prompt can match a bespoke pipeline.

---

## The synthesis

Build your own when you need **control, provenance, proprietary-data access, an enforced workflow, guaranteed output, cost/model control, or to ship it as a service.**

Reach for built-in agentic search when you need *a good answer to an open-web question, fast,* and don't need those guarantees.

And it's not binary — the sophisticated move is to make the provider's agentic search **one tool** your orchestrator can call, while you keep the provenance, domain restrictions, structured output, and reflective-editing layer on top. You get their retrieval quality *inside* your control envelope.
