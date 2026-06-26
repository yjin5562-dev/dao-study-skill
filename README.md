# dao-study-skill

`dao-study-skill` helps curate Daoist and classical-study materials into a clean knowledge base.

## What It Is

It is a workflow for source triage, OCR quality review, reading-order design, metadata cleanup, and safe knowledge-base construction.

## Use Cases

- Organize public-domain Daoist texts.
- Review OCR quality and completeness.
- Build a manifest for a local corpus.
- Separate public-safe metadata from private or copyrighted material.

## Install

```bash
mkdir -p ~/.codex/skills
cp -R dao-study-skill ~/.codex/skills/dao-study-skill
```

## Usage

```text
Use dao-study-skill to review this folder of classical text files and produce a source inventory, OCR quality report, and reading order.
```

## Not Public

No books, PDFs, scans, OCR dumps, private notes, copyrighted full text, API keys, or personal records are included.

## Local Private Data

```bash
export DAO_CORPUS_ROOT=/path/to/private-dao-corpus
```

Use private files locally and publish only metadata, source rules, and short permitted excerpts.
