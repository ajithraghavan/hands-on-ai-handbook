# 🛠️ Hands-On AI Handbook

**A growing collection of hands-on AI examples, from fundamentals to advanced systems, with simple, self-explanatory code.**

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Code License: MIT](https://img.shields.io/badge/Code-MIT-yellow)
![Content: All rights reserved](https://img.shields.io/badge/Content-All%20rights%20reserved-red)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)
![Stars](https://img.shields.io/github/stars/ajithraghavan/hands-on-ai-handbook?style=social)

---

## 📖 About

Most AI tutorials either stop at "hello world" or jump straight into heavy frameworks. This handbook sits in between:

- 🧩 **One concept per example**: each chapter teaches one idea, end to end
- 📝 **Self-explanatory code**: clear names and small functions, so the code reads like the explanation
- ▶️ **Runnable**: every example works out of the box with a few setup commands
- 🌍 **Local and cloud**: run free, private models with Ollama, or use cloud APIs
- 🌱 **Always growing**: new chapters are added regularly, from fundamentals to advanced AI systems

---

## 📚 Chapters

Examples are grouped by topic. Inside each topic, start with `01` and work upward.

### 🔍 RAG (Retrieval-Augmented Generation)

| # | Example | What you'll learn | Stack |
|---|---------|-------------------|-------|
| 01 | [Simple PDF RAG](./RAG/01-simple-pdf-rag) | Chat with a PDF using Retrieval-Augmented Generation | Ollama · ChromaDB · pypdf |

> ⭐ **Star** and 👀 **watch** the repo to get notified when new topics and chapters land.

---

## 🗺️ Roadmap

Planned topics (the order may change):

- [ ] 💬 Prompting fundamentals
- [ ] 🔢 Embeddings and semantic search
- [ ] 🗨️ Chatbot with memory
- [ ] 🧰 Tool and function calling
- [ ] 🤖 AI agents
- [ ] 🔌 Model Context Protocol (MCP)
- [ ] 🎯 Fine-tuning
- [ ] 👁️ Vision models
- [ ] 🎙️ Speech (speech-to-text and text-to-speech)
- [ ] 📊 Evaluating AI systems

Have a topic you'd like covered? [Open an issue](../../issues) 🙌

---

## 🚀 Getting Started

### Prerequisites

- 🐍 [Python 3.10+](https://www.python.org/downloads/)
- 🦙 [Ollama](https://ollama.com/download) for the examples that use local models
- 🔑 An API key for the examples that use cloud models (each chapter says which one)

### Run an example

```bash
git clone https://github.com/ajithraghavan/hands-on-ai-handbook.git
cd hands-on-ai-handbook/RAG/01-simple-pdf-rag
```

Then follow that chapter's `README.md` for setup and run steps.

---

## 📂 Repository Structure

```
hands-on-ai-handbook/
├── README.md
├── LICENSE                # MIT (code)
├── CONTRIBUTING.md        # How to contribute
├── .gitignore
├── RAG/                       # 🔍 One folder per topic
│   ├── 01-simple-pdf-rag/
│   │   ├── README.md          # What you'll learn, setup, how it works
│   │   ├── requirements.txt   # Python packages
│   │   └── simple_pdf_rag.py  # The example itself
│   └── ...                    # More RAG chapters coming
└── ...                        # More topics coming 🌱
```

Every chapter follows the same pattern:

1. 🎯 **What you'll learn**
2. ⚙️ **Setup**
3. ▶️ **Run**
4. 🔍 **How it works**
5. 🧪 **Try this**: small experiments to deepen your understanding

---

## 🤝 Contributing

Contributions are welcome:

- 🐛 Found a bug? [Open an issue](../../issues)
- 💡 Have an idea for a chapter? Start a discussion or open an issue
- 🔧 Want to improve an example? Pull requests are welcome

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request, and keep examples **simple, self-explanatory and runnable**. That's the spirit of this handbook.

---

## ⭐ Support

If this handbook helps you learn, give it a ⭐. It helps others find it too!

---

## 📜 License

Copyright © 2026 Ajith Raghavan

### 💻 Source Code

All source code examples in this repository, including code comments,
are licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

### 📝 Educational Content

Unless otherwise indicated, all original written explanations,
tutorials, illustrations, diagrams, and other educational
materials (including README files) are protected by copyright.

**All rights reserved.**

No permission is granted to reproduce, redistribute, or
commercially publish these materials without prior written
permission, except as permitted by applicable law.

🔗 Sharing links to this repository, and short quotes with
credit, are always welcome!
