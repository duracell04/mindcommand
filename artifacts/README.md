# Historical documents and transcription register

**Import status — 2026-12-04:** seven of the eight registered source artifacts are represented by four complete Markdown transcriptions and two original HTML files. The Word and PDF vision/scope documents share one verified Markdown transcription. `Dynamic_Impact_Navigator_Onepager_v1.docx` remains unavailable and is not assumed to match the other DIN one-pager.

These are historical documents, separate from the edited research and design synthesis. Preserving their wording does not validate their claims or establish that a proposed product, launch or performance target was achieved.

## Import register

All completed imports are dated 2026-12-04. “Source recovered” means complete original document-generating content, not reconstruction from a summary.

| Historical source | Origin and source date | Repository destination | Recovery and verification |
| --- | --- | --- | --- |
| MindCommand MVP handout v1.1; LaTeX filename unspecified | Goal Setting & Execution Framework; 15 May 2025 | [mindcommand-handout-v1.1.md](mindcommand-handout-v1.1.md) | Complete original LaTeX source. All eight sections and five MVP subsections transcribed, including numerical claims, targets, mathematical notation and CTA. |
| `MindCommand_Handout.pdf` | MindCommand; exact creation date unconfirmed | [MindCommand_Handout.md](MindCommand_Handout.md) | Complete original ReportLab content: title, quotation, column labels and all 20 German responses. PDF download unavailable; visual pagination not verified. |
| `mindcommand-handout.html` | MindCommand; historical 2025 design, exact creation date unconfirmed | [mindcommand-handout.html](mindcommand-handout.html) | Complete original HTML literal recovered from its creation message, including CSS, SVG, templates and FAQ. Saved unchanged instead of using the later regeneration. |
| `Dynamic_Impact_Navigator_Onepager.docx` | AI roadmap task integration; March 2026, exact creation day unconfirmed | [Dynamic_Impact_Navigator_Onepager.md](Dynamic_Impact_Navigator_Onepager.md) | Original DOCX downloaded. All nine sections checked against its complete generation source and file preview. |
| `Dynamic_Impact_Navigator_Onepager_v1.docx` | Uploaded in MindCommand on 18 March 2026; creation date unknown | Planned: `Dynamic_Impact_Navigator_Onepager_v1.md` | **Pending.** The original upload and cited previews fail to load. No inferred duplicate or placeholder transcription created. |
| `DIN_x_MindCommand_OnePager.html` | MindCommand; 18 March 2026 | [DIN_x_MindCommand_OnePager.html](DIN_x_MindCommand_OnePager.html) | Complete final HTML literal recovered from the successful generation message. The preceding interrupted draft is not this artifact. |
| `DIN_x_MindCommand_Vision_and_Scope_Document.docx` | MindCommand Self-Regulation Model; cover states version 1.0, 18 March 2026 | [DIN_x_MindCommand_Vision_and_Scope_Document.md](DIN_x_MindCommand_Vision_and_Scope_Document.md) | Original DOCX. All 291 nonempty text paragraphs, 12 data tables, nine layout/callout tables and eight references accounted for. Cover mark retained. |
| `DIN_x_MindCommand_Vision_and_Scope_Document.pdf` | Same conversation and cover date; 11-page PDF export | [Same verified Markdown transcription](DIN_x_MindCommand_Vision_and_Scope_Document.md) | Original PDF independently extracted. All 291 DOCX paragraphs match. Reverse comparison found no additional substantive text. |

## Verification and limits

- **Word/PDF:** text compared after Unicode and whitespace normalization, retaining words, punctuation and numbers. Every Word paragraph occurs in both PDF and Markdown. After removing that content and running headers/page numbers, the PDF contains only bullet glyphs, an image marker and two repeated table-heading rows. These page-break headings are represented once. Content is preserved, not print pagination.
- **Tables and visuals:** 12 Word data tables retain cells and order; nine cover/callout boxes become sequential paragraphs. The final documents contain a [chevron cover mark](assets/din-mindcommand-chevron.png), copied unchanged. They do not embed the system diagram developed in intermediate generation code. Neither downloaded Word document contains footnotes, endnotes or tracked revisions.
- **Source recovery:** LaTeX and the military PDF were transcribed from complete original document content. No passage was supplied from memory. The latter's visual rendering cannot be checked without the expired PDF. HTML was extracted directly from original string literals without executing historical programs.
- **Versions:** the downloaded unversioned DIN DOCX is fully transcribed. The separate `_v1.docx` cannot be certified as identical and remains pending until that exact file or its complete text is recovered.
- **Public scope:** no text was redacted within the imported artifacts. They contain general method, research and product material. Private coaching records and surrounding conversation text were not imported. This import is not a complete transcript or coverage audit of the five chats.

[import-manifest.json](import-manifest.json) records source checksums, recovery methods and verification counts. Generic python-docx template timestamps are not treated as document creation dates.

## Historical claims

The LaTeX handout contains unverified market-uniqueness and numerical efficacy claims, and ambitious social/merchandise targets. The military PDF is an AI-generated role-play, not a verified interview or Swiss military regulation. The HTML handout's OBAGF terminology differs from the original five-part briefing. Historical formulations are preserved and qualified separately; they do not supersede the current [method](../knowledge/method.md), [evidence](../research/evidence.md), [design decisions](../design/decisions.md) or [product scope](../design/product-scope.md).

Original HTML retains historical claims, Google Fonts references and placeholder social links. “LegalTech Radar” in the combined one-pager is a design illustration, not a live operational record. See [brand and distribution](../design/brand-and-distribution.md) for the edited account.

## Provenance, rights and future imports

These are original project documents prepared in the owner's ChatGPT conversations and published at the owner's request. No reuse licence has been selected. References identify third-party works; this import does not reproduce those works. Private chat URLs are excluded.

The owner's 2026-12-04 format instruction remains the rule:

1. **LaTeX, Word and PDF → complete Markdown.** Preserve language, wording, order, headings, lists, tables, equations, captions, footnotes and references. Summaries or binary uploads do not substitute for transcription.
2. **HTML may remain HTML.** Preserve original source and record provenance separately.
3. Obtain the actual document or complete original source. Leave partial/inaccessible imports pending; do not reconstruct missing wording.
4. Account for figures with assets or labelled descriptions. Record omissions, redactions and extraction limits.
5. Keep editorial corrections separate. Compare first/last sections, tables, references and page boundaries before marking an import complete.
6. Record filename, origin, date where known, rights/provenance, import date, destination and verification status. Publish public-safe material only.

**Preservation remains incomplete:** the versioned DIN document and a separate five-chat coverage audit remain open. Do not describe the repository as preserving all knowledge from all five chats or use this import alone as grounds for archiving them.
