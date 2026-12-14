# GenAI for a Java backend engineer
 
Phase 4 (weeks 17–20) and Phase 5 (weeks 21–23). Back to the [master plan](./00-master-plan.md).
 
This takes sections 3 to 6 of the AI roadmap you pasted and drops the rest. You are not becoming an ML researcher. The aim is to design, build and operate an LLM feature inside a backend service and answer questions about it.
 
Build in Java with Spring AI or LangChain4j so the work reinforces your main stack. Read Python examples when you need to; do not switch languages.
 
A cue after a dash lists what a good answer must include.
 
## 1. LLM fundamentals (week 17)
 
**Know:** tokens, context window, how a model generates text one token at a time, temperature and top-p, system and user messages, structured output, function calling, streaming, embeddings, hallucination, fine-tuning vs retrieval vs prompting, model selection by cost, latency and quality.
 
1. What is a token, and why do cost and limits depend on tokens and not characters?
2. What happens when the conversation exceeds the context window? What are your options? — truncate, summarise, retrieve only what is relevant.
3. What do temperature and top-p control? What would you set for data extraction?
4. Why do models hallucinate, and what reduces it? — grounding in retrieved text, asking for citations, allowing "I don't know", checking outputs.
5. How do you get reliable JSON out of a model? — schema-constrained output, validation, retry on failure.
6. How does function calling work, step by step? — the model returns a tool name and arguments; your code runs the tool; the result goes back to the model.
7. Prompting vs retrieval vs fine-tuning: when is each the right fix?
8. What is LoRA, in two sentences?
9. How do you choose between a large and a small model for a feature?
10. Why stream responses, and how do you stream to a browser from Spring?
11. Self-attention in plain words: what does it let the model do?
12. How do you version and test prompts?
 
**Hands-on:** call one model API from Spring Boot. Return structured JSON mapped to a record. Add a timeout, a retry and token-usage logging.
 
## 2. Embeddings and vector search (week 18)
 
**Know:** what an embedding is, cosine similarity, approximate nearest-neighbour indexes, vector stores, metadata filters.
 
1. What is an embedding, and why do similar texts end up close together?
2. Cosine similarity vs dot product vs Euclidean distance.
3. Why use approximate search and not exact search? What do you trade away?
4. What is HNSW at a high level?
5. Dedicated vector database vs a vector extension on PostgreSQL: how do you choose?
6. What must you do when you change the embedding model? — re-embed everything; vectors from different models are not comparable.
7. Where does keyword search beat vector search? — exact identifiers, codes, rare names.
 
## 3. RAG (weeks 17–19)
 
**Know:** ingestion and parsing, chunking strategies, retrieval, hybrid search, reranking, query transformation, prompt assembly, citations, evaluation.
 
**Ingestion and chunking**
 
1. Draw the RAG pipeline from a PDF to an answer.
2. Fixed-size vs recursive vs semantic vs structure-based chunking.
3. What goes wrong when chunks are too small, and when they are too large?
4. Why overlap chunks?
5. How do you handle tables, scanned pages and images?
6. What metadata do you store with each chunk, and why?
7. A document is updated. How do you re-index it without duplicates?
 
**Retrieval**
 
8. What is hybrid search, and how do you merge the two result lists? — keyword plus vector; reciprocal rank fusion.
9. What does a reranker do, and why not rerank everything? — a slower, more accurate model rescoring the top candidates.
10. What is query rewriting? What is multi-query retrieval?
11. How many chunks do you pass to the model, and what limits that number?
12. How do you handle follow-up questions that depend on earlier turns?
13. The right chunk exists but is never retrieved. How do you debug it?
 
**Generation**
 
14. How do you make the model answer only from the retrieved text?
15. How do you return citations the user can check?
16. What should the system do when nothing relevant is retrieved?
 
**Evaluation**
 
17. How do you evaluate retrieval separately from generation? — retrieval: recall@k, precision@k, MRR; generation: faithfulness and answer relevance.
18. What is a golden dataset, and how do you build one?
19. What is faithfulness, and how is it measured?
20. How do you stop quality regressing when you change the chunk size or the prompt?
21. Which numbers would you put on a dashboard in production?
 
**Scale and cost**
 
22. How does the design change from 1,000 documents to 10 million?
23. Where does latency go in a RAG request, and how do you cut it?
24. What can you cache?
25. How do you estimate the monthly cost of the feature?
 
## 4. Security and safety (week 20)
 
**Know:** tenant isolation, access control at retrieval, PII detection and masking, prompt injection, output validation, audit logging.
 
1. How do you make sure a user only gets answers from documents they may read? — filter by permission inside the retrieval query; never retrieve first and trust the prompt to hide it.
2. What is prompt injection? What is indirect prompt injection through a document or web page?
3. Why can a system prompt not be your only defence?
4. How do you limit the damage if injection succeeds? — least-privilege tools, confirmation for writes, output checks.
5. Where do you mask PII: before embedding, before the model call, in logs?
6. What do you log for an LLM request, and what must you not log?
7. What is a guardrail, and where do input and output guardrails sit?
8. Which data may be sent to an external model provider, and who decides?
 
## 5. Agents and tool use (week 21)
 
**Know:** workflow vs agent, common workflow patterns, tool calling, ReAct, state and memory, human approval, step and budget limits, single agent vs multiple agents.
 
1. What is the difference between a workflow and an agent? — a workflow follows code paths you wrote; an agent lets the model decide the next step and tool.
2. When is an agent the wrong choice? — when the steps are known in advance; a workflow is cheaper, faster and testable.
3. Describe prompt chaining, routing, parallelisation, orchestrator–workers and evaluator–optimiser.
4. Explain the ReAct loop.
5. How do you design a tool so that a model uses it correctly? — clear name and description, narrow typed parameters, useful error messages.
6. Why must tools validate their inputs even though the model produced them?
7. Which tool calls need human approval, and how do you implement the pause?
8. How do you stop an agent looping forever? — step limit, token or cost budget, timeout.
9. Short-term vs long-term memory for an agent.
10. What is checkpointing, and why does it matter for long tasks?
11. When do several agents beat one agent with several tools? What does it cost?
12. A tool call fails halfway through a multi-step task. What should happen?
13. How do you make write tools safe to retry?
 
**Hands-on:** add two read-only tools and one write tool to a chat endpoint. The write tool must require explicit confirmation.
 
## 6. MCP and agent protocols (week 22)
 
**Know:** host, client and server; tools, resources and prompts; transports; authorisation; agent-to-agent protocol at a concept level.
 
1. What problem does MCP solve? — one standard way for any assistant to use any tool server, in place of a custom integration per pair.
2. What are the roles of host, client and server?
3. Tools vs resources vs prompts.
4. Local transport (stdio) vs remote transport (HTTP): when each?
5. How should a remote MCP server authenticate and authorise callers?
6. What are the risks of installing a third-party MCP server? — a malicious tool description can steer the model; the server sees whatever is sent to it.
7. How do you apply least privilege to an MCP server?
8. How does MCP differ from an agent-to-agent protocol? — MCP connects an agent to tools; agent-to-agent connects agents to each other.
 
**Your own experience.** The release-preparation skill in your work repository has draft-by-default writes, explicit per-action authorisation and a rule that it never executes a deployment. If you wrote or maintain it, prepare to explain:
 
- Why each guardrail exists and what could go wrong without it.
- What the agent may read, what it may write, and who authorises the write.
- How missing information is treated (as unknown, not as consent).
- What you would change after using it in real releases.
 
Describe it generically. Do not name the client, systems or internal tools.
 
## 7. Evaluation, tracing and operations (week 23)
 
**Know:** offline and online evaluation, model-graded evaluation, traces and spans, cost and latency tracking, fallbacks, prompt and model versioning.
 
1. How do you evaluate an agent, not just a single answer? — task success rate, correct tool choice and arguments, steps taken, cost and time per task.
2. What does a trace of an agent run contain?
3. When is it acceptable to use a model to grade another model's output, and how do you check the grader?
4. How do you test a prompt change before release?
5. What do you do when the model provider is slow or down? — timeout, retry, fall back to another model, degrade the feature.
6. How do you cap cost per user or per tenant?
7. How do you roll out a new model version safely?
8. A user reports a wrong answer. Walk through the investigation.
9. Which metrics tell you the feature is healthy?
 
## 8. AI system design questions
 
Practise with the framework in [04-system-design.md](./04-system-design.md).
 
1. Design a document question-answering platform for an enterprise with 10 million documents.
2. Design a customer-support assistant that can look up orders and issue refunds.
3. Design a document-processing pipeline that extracts fields and routes uncertain cases to a person.
4. Design a multi-tenant chat service with a monthly cost cap per tenant.
5. Design the evaluation system for any of the above.
 
## 9. Sources
 
Use the primary documentation, one source per topic:
 
- Spring AI or LangChain4j reference documentation for the Java side.
- The model provider's own guides for prompting, structured output and tool use.
- Anthropic's "Building Effective Agents" for workflow and agent patterns.
- The MCP specification and SDK documentation.
- RAGAS documentation for evaluation metrics.
- The Illustrated Transformer for the one-time conceptual read.