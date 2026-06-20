# LLM Wiki Template

A template for building a personal, interlinked knowledge base that [Claude Code](https://claude.com/claude-code) maintains for you. Based on Andrej Karpathy's LLM Wiki pattern.

You curate the sources and ask the questions. Claude reads the material, writes interlinked wiki pages, cites every claim back to its source, and keeps an index and a log so the knowledge compounds over time.

## How it works

```
raw/          source documents you add (immutable -- Claude never edits these)
wiki/         markdown pages Claude writes and maintains
wiki/index.md table of contents for the whole wiki
wiki/log.md   append-only record of every change
AGENTS.md     the instructions Claude follows (CLAUDE.md is a symlink to it)
```

The loop is simple: drop a source into `raw/`, ask Claude to ingest it, and the wiki grows. Pages link to each other with `[[wiki-links]]`, so related ideas stay connected.

## Getting started

1. **Use this template** (or clone it) to create your own wiki repo.
2. **Set the topic.** Open `AGENTS.md` and fill in the `## Purpose` section -- replace the `<...>` placeholders with what you want to track and learn.
3. **Add a source.** Put a document (PDF, markdown, notes) into `raw/`.
4. **Ingest it.** Open Claude Code in the repo and say:
   > Ingest `raw/your-file.pdf` into the wiki.

   Claude discusses the key takeaways with you, then writes summary and concept pages, links them, and updates `index.md` and `log.md`.
5. **Ask questions.** Once you have content:
   > What does the wiki say about X?

   Claude reads the index, synthesizes an answer from the relevant pages, cites them, and offers to file the answer back as a new page.

## Useful commands

Just ask Claude in plain language:

- **Ingest** -- "Ingest `raw/<file>` into the wiki."
- **Question** -- "What does the wiki say about <topic>?"
- **Lint** -- "Lint the wiki." Finds contradictions, orphan pages, missing concept pages, and format issues.

## Conventions

- Sources in `raw/` are immutable -- treat them as the ground truth.
- Page names are lowercase with hyphens (e.g. `machine-learning.md`).
- Every factual claim cites its source file, e.g. `(source: paper.pdf)`.
- `index.md` and `log.md` are updated after every change.

See [`AGENTS.md`](./AGENTS.md) for the full set of rules Claude follows.
