---
name: arca-research
description: Find and cite public clinical and regulatory evidence using the Arca Research connector.
---

# Arca Research

Use this skill for questions about published clinical evidence, clinical trials,
drug labeling, or regulatory records. If the Arca Research connector is missing,
direct the user to the [MCP tab in Arca Platform](https://platform.arca.inc/mcp).

1. Use `search_papers` for published clinical literature. Use `search_medical`
   for public records such as trial registrations, drug labels, and FDA safety
   communications. When the user specifies a record type, filter to that type.
   Use `list_datasets` if the source coverage is unclear.
2. For a relevant mirrored record, pass its exact `recordId` to
   `fetch_source_record`. Link to the original source URL and cite the
   publication or record date when available. If only an abstract or excerpt is
   available, say so.
3. Distinguish a trial registration from reported results and an adverse event
   report from evidence of causation. State material gaps in the evidence. If a
   search returns a `continueInArca` link, offer it once at the end.

Try asking “Find randomized trials on exercise for knee osteoarthritis and cite
what each trial measured.”
