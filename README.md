# SEFS – Semantic File System

A self-organizing file system. SEFS watches a folder, reads what each document is
about, and automatically sorts it into **Domain / Topic** folders using sentence
embeddings and clustering. A live web view shows the folder tree updating in real time.

## How it works

1. **Watch** – `file_watcher.py` (watchdog) reports create / modify / move / delete events into a queue.
2. **Process** – `content_processor.py` waits for the file to finish writing, extracts text
   (PDF, DOCX, CSV, TXT, MD and code files) and embeds it with `all-MiniLM-L6-v2` (SentenceTransformers).
3. **Cluster** – `semantic_intelligence.py` groups files with agglomerative clustering (cosine distance),
   names each cluster from its top TF-IDF keywords, detects the domain (Programming, Finance, Legal, Study Material)
   and moves the files into `Domain/Cluster/`. Reclustering is debounced so bursts of changes trigger one reorganization.
4. **Visualize** – `ui_server.py` (Flask + Server-Sent Events) streams the tree to `static/index.html`
   (React). `visual_ui.py` is an optional PySide6 desktop view.

## Run

```bash
pip install -r requirements.txt
python main.py path/to/folder      # or: set SEFS_ROOT=path/to/folder
```

Open http://localhost:5000 (change with `SEFS_PORT`). If no folder is given, `./SEFS_Root` is used.

> Warning: SEFS **moves files** inside the chosen folder. Point it at a test folder first.

## Project structure

| File | Role |
|---|---|
| `main.py` | Orchestrator: scan, watcher thread, event queue, debounced reclustering, UI server |
| `file_watcher.py` | Filesystem events via watchdog |
| `content_processor.py` | Text extraction + embeddings |
| `semantic_intelligence.py` | Clustering, naming, domain detection, file moves |
| `ui_server.py` | Flask + SSE live tree |
| `static/index.html` | Browser visualization |
| `visual_ui.py` | Optional PySide6 view |
| `server.py` | Standalone watcher + UI (shows the folder tree only, no clustering) |
