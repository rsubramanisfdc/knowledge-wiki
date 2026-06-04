# Personal Knowledge Wiki

An LLM-maintained knowledge base following Andrej Karpathy's wiki pattern.

## Quick Start

### Add a source
Place any document (PDF, markdown, text, image) in the `sources/` directory, then:
```
ingest sources/your-document.pdf
```

### Ask a question
```
query "What are the key principles of X?"
```

### Check wiki health
```
lint
```

## Structure

```
wiki/
├── sources/          # Your raw source materials (immutable)
├── wiki/            # LLM-generated knowledge pages
│   └── index.md     # Content catalog
├── log.md           # Chronological record
├── CLAUDE.md        # Schema and instructions for the LLM
└── README.md        # This file
```

## How It Works

1. **You curate** — Add sources, ask questions, direct analysis
2. **LLM maintains** — Reads sources, updates pages, manages cross-references
3. **Wiki compounds** — Knowledge builds incrementally over time

The key insight: instead of RAG over raw documents, the LLM actively maintains a structured, interlinked wiki that gets smarter with each addition.

## Use Cases

- Research tracking and synthesis
- Meeting notes and decision logs  
- Technical documentation
- Career development resources
- Project knowledge bases
- Competitive analysis

---

Based on the pattern by [@karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)