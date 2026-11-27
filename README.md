# Natalie Lam

**Software Engineering Student | Python, APIs, Reproducible AI Tooling**

Available full-time from Dec 2026 | l.natalie@proton.me | [github.com/natalielpx](https://github.com/natalielpx) | [in/natalielpx](https://linkedin.com/in/natalielpx) | Paris, France

## Skills

- **Programming Languages** — Python, Bash, C, C++, x86 Assembly
- **Python, APIs, & ML** — FastAPI, Pydantic v2, pytest, REST APIs, NumPy, Pandas, MLflow
- **Tools** — Git, GitHub, GitLab, Linux (Debian, Ubuntu), GDB, Valgrind
- **DevOps** — AWS, GCP, Docker, Docker Compose, Kubernetes, Helm, Argo CD, Ansible
- **Language Proficiencies** — English (Native), Mandarin Chinese (Native), French (Professional Working Proficiency)

## Projects

### Offline RAG Q&A Assistant for Code
*Python, Pydantic v2, pytest, FastAPI, Ollama, Qdrant, Fastembed*

- Built a FastAPI service offering top-k search and retrieve-then-generate Q&A with qwen2.5 on a local Ollama instance
- Defined Pydantic schemas for LLM-proposed file patches (create/modify/delete) and validated model output against them
- Built Pydantic v2 config layer with custom validators and wrote pytest unit tests with tmp_path fixtures for config parsing
- Split C++ source via tree-sitter, embedded chunks via fastembed (jina-embeddings-v2-base-code), and stored them in Qdrant
- Reduced disk and compute churn with incremental indexing: content-hashed chunks mean edits re-embed only changed files' chunks, and deleting a source file removes its chunks, so the store holds no orphaned data
- Enabled fully offline operation: after a one-time model download on first run, RAG works without internet access
- Orchestrated fully containerised stack, so containers can be rebuilt without losing state or re-downloading model weights

### Tourism Footfall Forecasting POC for DGE Hackathon
*Python, XGBoost, MLflow, FastAPI, Docker Compose*

- Led a team of 5 to build a POC to anticipate tourist overcrowding during the Hackathon gestion des flux touristiques
- Built a feature pipeline combining regional visitor counts, Open-Meteo weather data and holiday calendars
- Applied a strict time-based split to prevent data leakage: training 2023–24, validation 2025, backtest 2026
- Compared 3 XGBoost variants against a seasonal baseline (MAE, MAPE, RMSE)
- Registered the best model in MLflow and served it through a FastAPI API
- Deployed on AWS EC2 with Docker Compose: public demo to explore forecasts and adjust alert thresholds

### Kubernetes Infrastructure & GitOps Delivery
*K3s, K3d, Argo CD, Helm, GitLab, Ansible, Docker, Traefik*

- Diagnosed OOMKilled pods and resolved them by adjusting limits and disabling optional components
- Documented the full build, including architecture, troubleshooting steps, and resource sizing, in a published tutorial for others to reproduce: [natalielpx.github.io/Inception-of-Things/](https://natalielpx.github.io/Inception-of-Things/)

### Automated Cloud Deployment on GCP
*Ansible, GCP, Docker Compose, Dockerfile*

- Provisioned multiple e2-standard-2 virtual instances on GCP and deployed a multi-service web stack with idempotent Ansible playbooks, allowing servers to be built from scratch via a single command
- Managed and encrypted secrets via Ansible Vault, versioned in Git, and set up with idempotent credential bootstrap script
- Secured cloud server with two firewall layers: GCP rules (HTTP, HTTPS, SSH only) and a default-deny UFW host firewall

### Non-blocking HTTP Server from Scratch
*C++, epoll, non-blocking I/O*

- Co-developed (team of 3) HTTP/1.1 server: GET, POST, DELETE; static sites; uploads and downloads; no external libraries
- Built event-driven I/O core on one epoll call driving all reads and writes: server stays responsive under concurrent connections
- Handled timeouts, implemented accurate status codes and default error pages, and load-tested with Siege

### Binary Analysis & Memory Corruption (OverRide)
*GDB, x86 Assembly, Linux*

- Identified vulnerabilities in each binary (gets, oversized fgets, attacker-controlled strncpy length) and implemented each exploit
- Overwrote in-memory length variable to defeat strncpy bounds check, enabling second overflow to redirect execution
- Used ret2libc attack into libc's system() to get around ptrace-based check that blocked direct execve

### Dining Philosophers Simulation
*C, POSIX Threads, Mutexes*

- Engineered a multi-threaded concurrency model using a finite-state machine and POSIX threads
- Validated memory/thread safety, and absence of deadlocks under stress testing via Valgrind (helgrind)

## Workshops

### Computer-Use Agent (Guided), H Company
*OpenAI SDK, Pydantic, Selenium*

Completed a guided workshop on building an agent that plays Universal Paperclips in a browser, wiring a click tool that the agent calls and an observe-decide-act loop around a hosted vision model

## Education

**RNCP 7 Expert in Information Technology Architecture**, 42 Paris
11/2022 – 12/2027 (exp.)

**Bachelor of Science in Mathematics**, National Taiwan University
09/2015 – 01/2020
