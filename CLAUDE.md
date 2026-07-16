# Project instructions

## Microsoft datacenter research

`microsoft-datacenter-gw-capacity.md` is the canonical working document for all
research on Microsoft datacenter builds and power capacity (GW). For any task
in this repo relating to MSFT datacenter capacity, buildout, or power footprint:

- **Read and reference that file first** — it contains the current estimates,
  the historical series, the pipeline, the estimation methodology, and all
  sources with verification status.
- **Update it in place** when new data arrives (quarterly earnings calls in
  late Jan/Apr/Jul/Oct; the annual Environmental Data Fact Sheet each July),
  rather than creating parallel documents.
- Preserve its conventions: label claims as verified/unverified, distinguish
  IT load vs facility power, and distinguish operational vs contracted/pipeline
  capacity.
- Exports (Word, PDF, etc.) are derived artifacts — regenerate them from the
  markdown, never edit them directly.

### Automated tracking routines (do not duplicate)

Two scheduled routines maintain the canonical document on branch
`claude/microsoft-power-capacity-205dei`:

- **Weekly sweep** (`trig_01PRaHtXFMiVARX7rjFE5r94`, Mondays 13:00 UTC): new
  PPA announcements, EIA 860M generation go-lives, permit/interconnection news
  at major campuses, capacity disclosures, neocloud contracts.
- **Quarterly deep update** (`trig_01DD2qS8x1poftBWq2ggbNSs`, 1st of
  Feb/May/Aug/Nov 14:00 UTC): earnings-call GW disclosures, 10-Q lease
  recomputation (Step 4 of the doc), and — in August — the new Environmental
  Data Fact Sheet series extension.
