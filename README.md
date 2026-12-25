# LLM Wiki

A copy-paste prompt and Markdown layout for maintaining a persistent,
interlinked personal wiki from raw documents using an LLM.

This repository is a prompt/workflow kit, not an application or Python
package. You decide which model and chat tool to use; the files in `raw/` and
`wiki/` stay in your own checkout.

## Workflow

1. Put source documents, notes, or PDFs (as extracted text) in `raw/`.
2. Give `llm-wiki.md` to your LLM as the instruction prompt and ask it to
   process the current `raw/` folder.
3. The model writes and updates Markdown notes under `wiki/`, maintaining an
   index and change log. Changes are normal files, so review them with `git
   diff` before keeping them.
4. Repeat when you add sources. The value comes from smaller, linked notes
   that are revised over time instead of stateless document retrieval.

## Files

| Path | Purpose |
|------|---------|
| `llm-wiki.md` | The instruction prompt for the LLM |
| `raw/` | Source documents you add locally |
| `wiki/` | Generated and maintained knowledge-base notes |

## Notes and limitations

- LLM-generated summaries can be incomplete or wrong. Keep source references
  in notes and verify important claims against `raw/`.
- The prompt only writes inside `wiki/`; it does not fetch external data on
  its own.
- Suggested layout inside `wiki/`: `index.md`, atomic concept notes, and
  `CHANGELOG.md`. A simple starting structure is enough; let it grow with use.

Inspired by Andrej Karpathy's LLM Wiki concept.

## License

MIT — see [LICENSE](LICENSE).
