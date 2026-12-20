# Sochimazuru Onyeneke

[![My self-intro film, made in code](media/self-intro.gif)](https://youtu.be/98aGMAxS6tI)

<sub>My self-intro film, designed and animated in code. [Watch it with sound on YouTube](https://youtu.be/98aGMAxS6tI).</sub>

Applied AI engineer. I build AI that works in production: RAG assistants, AI agents and fast, affordable LLM inference. I also research how to make it cheaper and more reliable.

Previously AI inference research engineer at **imec** (Leuven): I benchmarked 100+ models across 600+ GPU configurations. MSc Machine Vision & AI (Université Paris-Saclay) and MSc Data Science & AI (ECE Paris). Based in Paris, working in English and French.

**Portfolio, films and contact:** [sochimazuru-dev.vercel.app](https://sochimazuru-dev.vercel.app) · [LinkedIn](https://www.linkedin.com/in/sochimazuru-onyeneke-78712722b) · [Malt](https://www.malt.com/profile/onyenekesochimazurukennethjunior)

---

## AI systems

**[Lazarus](https://github.com/Sochimazuru/Lazarus)**: multimodal RAG over research papers  
Reads text, figures, tables and equations, builds a knowledge graph and a vector index in PostgreSQL, and answers with `[DocID:Page]` citations. 90% Hit@5, 0.81 faithfulness, about $0.002 per query. Usable from AI agents over MCP.

**[GraphScout](https://github.com/Sochimazuru/graphscout)**: GraphRAG on a laptop  
Turns research papers into a knowledge graph with a local LLM, then answers multi-hop questions by letting small agents walk the graph, showing the evidence path for every answer. Runs fully offline with Ollama.

**[Local transcript analysis](https://github.com/Sochimazuru/local-llm-transcript-fit)**: private NLP, no cloud  
Assesses course fit from student transcripts entirely offline, with summarisation and semantic embeddings, because the data is too sensitive for a cloud LLM.

## LLM inference and cost

**[LLM QualiCost](https://github.com/Sochimazuru/LLMQualityCost)**: self-host or pay for an API?  
From my imec work: matches models to real self-hosted serving setups and commercial APIs, and prices both on the same workload. It caught a pricing omission that made APIs look 12–58× cheaper; for 4 of 5 models, hardware pays back in 5–19 months.

**[LLM serving inference engine](https://github.com/Sochimazuru/llm-inference-engine)**: plan deployments without a GPU cluster  
A serving simulator with an ML surrogate model that predicts latency, throughput, utilisation and cost under different workloads.

## Research

**[Lazarus (research)](https://github.com/Sochimazuru/Lazarus-Public)**: finding the failed experiments papers bury  
Ongoing work on extracting negative and failed findings from ML papers, with a manuscript, gold set and benchmark.

**[Natural Language Autoencoders, reproduced](https://github.com/Sochimazuru/nla_reproduction)**: interpretability at small scale  
A local reproduction and diagnostic study of compressing LLM activations into natural language and reconstructing them, on Qwen2.5-0.5B.

## Products

**[PHLife](https://github.com/Sochimazuru/Phlife)**: [phlife.app](https://phlife.app)  
A multiplayer life game set in a 3D city inspired by Port Harcourt: real-time rooms, a server-authoritative economy and ledger. 500+ registered players, 32% weekly retention.

**[Aitherly](https://github.com/Sochimazuru/Aitherly)**: [theaitherly.com](https://www.theaitherly.com)  
A founder workspace from idea to first customers, and Blueprint, which turns any video into its production plan: shot cuts, camera motion, colour palette and prompts for AI video models.

## Films made in code

Product films, ads and brand films built with Remotion, with voiceover and sound design: for MUZAH Homes, Jelegs Real Estate and GSD-Forum. Watch them at [sochimazuru-dev.vercel.app](https://sochimazuru-dev.vercel.app/#work).

## Earlier projects

[Structured RAG over PDFs](https://github.com/Sochimazuru/Structured-Rag-LLM) · [Digit recogniser (neural network)](https://github.com/Sochimazuru/Digit-Recognizer-NN) · [Function approximation in JAX](https://github.com/Sochimazuru/function-approximation-jax) · [Data visualisation in Python](https://github.com/Sochimazuru/Data-visualization-in-python)

---

**Stack:** Python · PyTorch · Hugging Face · LangChain / LangGraph · MCP · vLLM · Ollama · LiteLLM · FastAPI · PostgreSQL / pgvector · Next.js · TypeScript · Docker · AWS · Remotion

Open to freelance projects and roles: **mrsochimazuru@gmail.com**
