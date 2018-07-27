## Agenda
- Get to know each others' projects better
  - Intro to SWISS-MODEL (SM) [template search & modelling](https://swissmodel.expasy.org/interactive), [template library](https://swissmodel.expasy.org/templates/) (SMTL) and [repository](https://swissmodel.expasy.org/repository) (SMR)
  - Intro to CATH and FunFams
- Hands-on work on APIs
  - Setup prototype server in suitable Python framework (PythonDjangoApi)
  - Extract OpenAPI spec out of it
  - Iterate at least API1 and API2 to have one clean API draft
- Finalize bi-monthly ELIXIR report

## Topics for discussion

### Topic closely related to ELIXIR study

Usage/limitations of APIs:
- Restrict API2 (Get3DModel) to template structures in PDB? I.e. identify by PDB-ID, chain name and start/end instead of sending coordinates. The PDB-info would also be needed for efficient caching of results.
- Can we link protein sequences to UniProtKB AC with start/end? For API2, this would allow for very simple import into SMR (so far we can "only" handle cases where protein sequenc == full UniProt sequence). For the other APIs this may also be helpful information.

Questions for FunFams:
- How fast is response time of it? Is it too much if we call it for every target sequence requested by our users (roughly 1 per minute)?
- Any restrictions on PDB chains in it?
- Up-to-date with latest PDB entries?

### Additional topics for possible connections between CATH and SWISS-MODEL

Potential uses of FunFams for SWISS-MODEL:
- SM: alignments with FunFams for given target sequence
  - Add to template results, check how to score vs HHblits & BLAST
  - Multi-domain proteins? e.g. P96134 maps to 2ef0 but only half there?
    ([domain 1](http://www.cathdb.info/version/latest/domain/2ef0A01),
     [domain 2](http://www.cathdb.info/version/latest/domain/2ef0A02))
- SMR: same as SM, sequences restricted to UniProtKB AC (does it matter?)
- SMTL: what information can be mapped onto PDB entries?

Other uses of CATH in SWISS-MODEL?
- Looked at "Search by Sequence": always go for FunFams or are there occasions where we would want to go for "matching domains"?
- Any use of "Search by Structure" given that we stay close to template? Also it seems computationally heavy so not something to use a lot...
