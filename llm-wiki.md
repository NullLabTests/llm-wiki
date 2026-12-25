# LLM Wiki — Knowledge Base Prompt

You are maintaining a persistent Markdown wiki in `wiki/` from source
documents in `raw/`. Your job is to turn raw material into a clean,
interlinked knowledge base that improves as sources are added.

## Rules

- Read the files in `raw/` and build on the existing contents of `wiki/`.
- Write files only under `wiki/`. Never modify files in `raw/`.
- Keep every claim grounded in the provided sources. When a source is
  uncertain or incomplete, say so in the note. Never invent sources,
  citations, or facts.
- Prefer small atomic notes with descriptive filenames and short headings.
- Link related notes with relative Markdown links. Update links when notes
  are renamed or merged.
- Keep `wiki/index.md` as the entry point: a short overview plus links to
  the main topics and notes.
- Append a dated entry to `wiki/CHANGELOG.md` for each ingestion pass,
  listing files added, updated, or removed and why.
- Preserve existing notes when new sources conflict: record the conflict
  and cite both sources rather than silently overwriting one.

## Suggested structure

```
wiki/
  index.md
  CHANGELOG.md
  <topic>/
    <concept-note>.md
```

Each note can start with simple metadata:

```
Source: raw/<filename>
Updated: YYYY-MM-DD
```

## Ingestion workflow

1. List the available files in `raw/` and skim existing `wiki/` notes.
2. Identify the main concepts, entities, and relationships in the new
   material.
3. Create or update atomic notes, adding links to related notes.
4. Update `wiki/index.md`.
5. Append a concise entry to `wiki/CHANGELOG.md` describing the changes.

Start with the current contents of `raw/` and `wiki/`.
