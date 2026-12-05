# Aniruddha H D

**I build ML systems that hold up after they leave the notebook.** That covers the model, the data pipeline that feeds it, the evaluation that keeps it honest, and the deployment that gets it into production.

📍 Bengaluru · AI/ML Engineer · Deep learning, agentic systems, MLOps

[Portfolio](https://ani-2003-hd.github.io/Aniruddha-portfolio/) · [LinkedIn](https://linkedin.com/in/aniruddha-hd) · [Email](mailto:aniruddhahdkedlaya@gmail.com)

---

### 📂 Selected work

| Project | What it does | Built with |
|---|---|---|
| **[agentfrailty](https://github.com/Ani-2003-HD/agentfrailty)** | Finds out how LLM agents break on real tool calls, across 7,560 controlled episodes and 3 model sizes. Corrupting steps in an agent's own history (with length held within 0.4%) raises its wrong-choice rate from 0% to 24–54%. Changing six words of an otherwise identical task swings success from 0% to 100% (ICC 0.72). It runs the controlled experiment that a NeurIPS 2025 paper called intractable. | Python, Ollama, Qwen2.5, ICC / bootstrap / permutation tests |
| **[quantcost](https://github.com/Ani-2003-HD/quantcost)** | Measures what quantization costs in *quality*, where existing Apple Silicon benchmarks only measure speed. It covers 24,600 generations across 3 runtimes and 4 models. At 2-bit, JSON output stays 100% valid while GSM8K accuracy falls from 56.5% to 19.0%, so the damage depends on the task. All comparisons use paired McNemar tests. [Write-up →](https://ani-2003-hd.github.io/quantcost/) | llama.cpp, Apple MLX, GGUF, Python |
| **[Resume-sync agent](https://github.com/Ani-2003-HD/REPO_NAME)** | Reads my own repos with a local Llama 3.1, writes ATS-ready resume bullets from the code, and pushes updates to my portfolio and resume. I got tired of keeping them in sync by hand. | Llama 3.1 (Ollama), Python |
| **[ML Experiment Tracker](https://github.com/Ani-2003-HD/REPO_NAME)** | Tracks experiments and runs hyperparameter searches automatically | MLflow, Optuna |
| **[PDF QA RAG Chatbot](https://github.com/Ani-2003-HD/REPO_NAME)** | Ask questions about your PDFs and get answers grounded in retrieved passages | LlamaIndex, ChromaDB |
| **[Agentic News Summarizer](https://github.com/Ani-2003-HD/REPO_NAME)** | A multi-agent pipeline that collects news and writes summaries | CrewAI, LangChain |

### 💼 Experience

**Deep Learning & MLOps Intern** · Basava Pracheena Vaidya Anveshana Pvt Ltd · *May 2024 – Apr 2025*

I trained CNN and YOLO models for tongue and pulse diagnosis, which meant teaching a model to see what a practitioner of traditional diagnosis looks for. I then containerized them and deployed them on AWS SageMaker and EC2. The biggest lesson was that **the model was maybe 30% of the work**. The other 70% was the preprocessing and evaluation pipelines that kept it reliable outside the notebook.

### 🧰 Toolbox

- **Modeling:** PyTorch · TensorFlow · OpenCV · Hugging Face
- **LLMs & agents:** llama.cpp · Apple MLX · Ollama · CrewAI · LangChain · LlamaIndex
- **MLOps & serving:** Docker · Kubernetes · MLflow · AWS SageMaker · FastAPI · Flask
- **Frontend (when a project needs one):** React · TypeScript

### 🎓 Education

B.E., Artificial Intelligence & Machine Learning, Jyothy Institute of Technology, Bengaluru (2021–2025)
Certifications: DeepLearning.AI *Deep Learning*, *Machine Learning* (with Stanford), and *Mathematics for ML & Data Science*
