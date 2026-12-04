# Adding knowledge

## Where material belongs

| Material | Destination |
| --- | --- |
| Definition or method refinement | knowledge/ |
| Paper, research summary or objection | research/ |
| Product, interface or brand reasoning | design/ |
| Cross-project relationship | connections/ |
| Reusable blank form | templates/ |
| Historical development | history/ |
| Source document transcription (LaTeX, Word or PDF → Markdown), or original HTML | artifacts/ |

For a new research note, copy [the template](templates/research-note.md). For an artifact import, follow [the transcription rules and artifact register](artifacts/README.md). Transcribe LaTeX, Word and PDF into complete Markdown files; HTML may remain HTML. Record the source filename, origin, date, rights/provenance, status and a short description. A summary does not count as a transcription. A file's presence is not evidence that its claims are correct.

Use a pull request for substantive changes so the reasoning and difference remain reviewable. Small corrections can follow the owner's normal workflow. Public visibility is already the intended repository setting.

## Editorial convention

Use these labels where relevant:
- **Historical:** records what was discussed at a particular time.
- **Draft:** proposed wording or design that may change.
- **Hypothesis:** a testable claim without sufficient project evidence.
- **Literature finding:** a bounded claim supported by the cited source.
- **Project result:** an observation from a documented MindCommand evaluation.

A paper's support for a component does not validate the whole system. Report study population, task, comparison and measurement before transferring conclusions. Record contrary evidence and failed experiments alongside positive findings.

## Public scope and rights

Publish general ideas, original synthesis, attributed short excerpts and material whose redistribution rights are clear. Link to third-party publications instead of uploading copies by default. Use invented examples rather than identifiable coaching or business records. Private chat URLs are not public sources and are not part of the public provenance index.

This initial repository has no selected reuse licence. A future licensing decision should identify the material it covers.

## Review before committing

Check that local links resolve, JSON parses, graph identifiers are unique, graph relations use declared types, and cited source IDs exist. Review the diff for unsupported efficacy claims, obsolete product claims and private material.

