### Hi, I'm Sire-K 👋

Final-year **Computer Engineering** student building low-latency backend systems, storage engines, and AI inference infrastructure in **Rust** and **Python**.

- 🔭 Currently building **NeuralGate** — an AI gateway in Rust (`Axum` + custom routing DSL) that classifies prompts, enforces safety policies, and routes requests across GPU and NPU backends.
- ⚡ Recently built **ChronoKV** — a RESP-compatible key-value store in Rust with CRC32 write-ahead logging, 4 KB page snapshots, crash recovery, and a FastAPI semantic cache.
- 🎯 Seeking **Backend**, **Systems/Infrastructure**, or **Applied AI Engineering** internships.
- 📫 Reach me at: **ash.yakkha@gmaill.com** | **[linkedin.com/in/अभिशेक-देवान-077262310](https://www.linkedin.com/in/%E0%A4%85%E0%A4%AD%E0%A4%BF%E0%A4%B6%E0%A5%87%E0%A4%95-%E0%A4%A6%E0%A5%87%E0%A4%B5%E0%A4%BE%E0%A4%A8-077262310/)**

---

### Featured Engineering Work

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| **[ChronoKV](https://github.com/Sire-K/ChronoKV)** | `Rust` `Python` `FastAPI` `Docker` | RESP TCP server with append-only WAL crash recovery, 4 KB page framing, flamegraph CPU profiling, and sentence-embedding semantic cache (~27.3k ops/s local RESP throughput). |
| **[NeuralGate](https://github.com/Sire-K/NeuralGate)** | `Rust` `Axum` `Tokio` `OpenVINO` `FastAPI` | OpenAI-compatible inference router featuring a custom policy lexer/parser/evaluator DSL to route workloads between GPU and NPU workers. |
| **[Mathis "I"](https://github.com/Sire-K/Mathis-I)** | `React` `Node.js` `PostgreSQL` `OAuth 2.0` `Llama 3` | Context-filtered educational assistant retrieving curated study material before generating explanations to reduce hallucinations. |

---

### Core Stack

- **Systems & Backend:** Rust (`Tokio`, `Axum`), Python (`FastAPI`), TCP/RESP Protocols, REST APIs
- **AI & Data:** PyTorch, Sentence Transformers, OpenVINO, Semantic Caching, PostgreSQL (`pgvector`), MongoDB
- **Tooling & Profiling:** Docker, Docker Compose, Git, Linux, `perf` / Flamegraphs
