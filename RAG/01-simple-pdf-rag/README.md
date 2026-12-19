# 📄 01 · Simple PDF RAG

**Chat with any PDF using Retrieval-Augmented Generation (RAG), running fully on your own machine.**

---

## 🎯 What you'll learn

- What RAG is and why LLMs need it
- How to split a document into overlapping chunks ✂️
- How embeddings turn text into vectors 🔢
- How to store and search vectors with ChromaDB 🗄️
- How to give the retrieved context to an LLM and get answers with page citations 🤖

---

## 🔍 How it works

```
📄 Load → ✂️ Chunk → 🔢 Embed → 🗄️ Store → 🔍 Retrieve → 🤖 Generate
```

| Step | What happens | Function |
|------|--------------|----------|
| 📄 Load + ✂️ Chunk | Read each PDF page and split it into overlapping chunks | `load_pdf_chunks()` |
| 🔢 Embed | Turn each chunk into a vector with `nomic-embed-text` | `embed_texts()` |
| 🗄️ Store | Save chunks and vectors in ChromaDB, and reuse the index on later runs | `get_or_build_index()` |
| 🔍 Retrieve | Find the chunks most similar to your question | `retrieve_context()` |
| 🤖 Generate | Send the question and retrieved chunks to the LLM | `ask_llm()` |

💡 The index is saved in `./chroma_db`. It rebuilds automatically when the PDF, the embedding model or the chunk settings change.

---

## ⚙️ Setup

1. Install and start [Ollama](https://ollama.com/download) 🦙

2. Pull the models:

   ```bash
   ollama pull gemma4:e4b
   ollama pull nomic-embed-text
   ```

3. Install the Python packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

---

## ▶️ Run

```bash
python simple_pdf_rag.py
```

Enter the full path to your PDF, then ask questions:

```
📂 Enter the full path of the PDF: ~/Documents/sample.pdf

📄 Indexing ~/Documents/sample.pdf ...

✅ Index complete: 42 chunks

💬 Ask a question about the PDF. Type 'exit' to quit.

🙋 You > What is this document about?
```

The script prints the 🔍 retrieved context before the ✨ answer, so you can see exactly what the LLM was given.

---

## 🎛️ Settings

All settings are at the top of `simple_pdf_rag.py`:

| Setting | Default | Meaning |
|---------|---------|---------|
| `CHAT_MODEL` | `gemma4:e4b` | LLM that writes the answer |
| `EMBED_MODEL` | `nomic-embed-text:latest` | Model that creates the embeddings |
| `CHUNK_SIZE_CHARS` | `1000` | Characters per chunk |
| `CHUNK_OVERLAP_CHARS` | `200` | Characters shared by neighbouring chunks |
| `TOP_K_CHUNKS` | `4` | Number of chunks retrieved per question |

---

## 🧪 Try this

- 🔁 Change `CHUNK_SIZE_CHARS` to `300` and then `2000`. How do the answers change?
- 🔢 Set `TOP_K_CHUNKS` to `1` and then `10`. When does more context help, and when does it hurt?
- ❓ Ask something that isn't in the PDF. Does the model admit it doesn't know?
- 🔄 Swap `CHAT_MODEL` for another Ollama model and compare the answers.

---

## ⚠️ Limitations

- 🖼️ Scanned PDFs have no extractable text and need OCR first.
- 🧠 There's no chat history: each question only sees its own retrieved excerpts.
- 📚 Very large PDFs may exceed ChromaDB's maximum batch size for a single `add` call. Add chunks in batches if you hit this.

---

⬅️ [Back to the handbook](../../README.md)
