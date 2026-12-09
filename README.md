### Hi, I'm Alessandro

AI Engineer based in Milan. I build AI that runs close to the user: on-device LLMs, real-time voice pipelines and GenAI backends.

- **Now, at One-O-One Games (until December 2026):** AI characters for an Unreal Engine 5 game that run fully offline on the player's machine. The pipeline is speech recognition → fine-tuned small LLM → text-to-speech, on NVIDIA, AMD and NPU hardware. I cut the prototype's time to first audio from 3.3 s to under 0.5 s. In a voice-controlled prototype I replaced a 4B LLM with a LoRA fine-tuned 1.7B: 58% lower latency and 64% less GPU memory, and fine-tuning lifted its accuracy on a held-out set from 48% to 89% (n=56).
- **Before, almost 4 years at Accenture (Data & AI):** a multi-agent system for legal and regulatory documents, and RAG backends on Azure OpenAI and Azure AI Search over collections of up to 10,000+ documents.
- **Education:** MSc in Data Science and Business Analytics, Bocconi University.

#### In progress

Each repository states its status at the top, and results are added only when they are measured.

| Project | Question it answers | Status |
|---|---|---|
| [**ai-act-navigator**](https://github.com/Asidual/ai-act-navigator) | Cited answers and a guided AI Act assessment over EU AI and data law (AI Act, GDPR, NIS2), with hybrid retrieval, an eval harness and local/cloud routing | First milestone in development |
| [**small-beats-large**](https://github.com/Asidual/small-beats-large) | Can a fine-tuned 1–2B model beat a larger one on a narrow task, at a fraction of the latency and cost? | Evaluation harness in development |
| [**local-vs-cloud-llm-bench**](https://github.com/Asidual/local-vs-cloud-llm-bench) | When does running a model yourself beat calling an API? llama.cpp, Ollama, vLLM, SGLang and hosted APIs on latency, throughput, memory, quality and cost | Planned |
| [**advanced-ai-engineering**](https://github.com/Asidual/advanced-ai-engineering) | My study roadmap: deep learning foundations, LLM training and inference, serving, RAG and agents, on-device voice AI | Study notes in progress |

#### Side projects

| Project | What it is | Stack |
|---|---|---|
| [**StudyPlanAI**](https://github.com/Asidual/StudyPlanAI) | Local-first AI tutor: a multi-role LLM pipeline (researcher, curriculum architect, scheduler, reviewer) builds a day-by-day study plan, then writes each day's lesson and quiz | Python, Ollama / LM Studio |
| [**VisualTheory**](https://github.com/Asidual/VisualTheory) | Bilingual interactive course on the maths behind deep learning, with visual labs and Python exercises that run in the browser (12 of 52 planned lessons live) | Astro, React, D3, three.js, Pyodide |
| [**LLM fine-tuning**](https://github.com/Asidual/DeepLearning_MachineLearning) | Supervised fine-tuning of TinyLlama-1.1B with LoRA on Dolly-15k | Hugging Face TRL, PEFT |
| [**FocusTimer**](https://github.com/Asidual/FocusTimer) | Pomodoro desktop app for Windows 11: always-on-top window, tasks, local history, fully offline | Tauri 2 (Rust), React, TypeScript |
| [**Sound Alchemists**](https://soundalchemists.it) | Freelance: bilingual website for a Milan sound studio, with a before/after audio player and a Spotify playlist served through a Cloudflare Worker | HTML, CSS, JS, Cloudflare |
| [**Thesis**](https://github.com/Asidual/Thesis) | MSc thesis on NLP for patents: GPT-2 fine-tuning and an XGBoost model of patent value | Python, Transformers, XGBoost |

#### Stack

Python · Rust · TypeScript · PyTorch · Hugging Face · LangChain · FastAPI · llama.cpp · ONNX Runtime · Azure · Docker

#### Contact

[LinkedIn](https://www.linkedin.com/in/alessandro-laudisa-4b93a3163/)
