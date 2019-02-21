## Agenda

- Shortly present SWISS-MODEL in the context of our collaboration for Genome3D SAB and CATH-team
  - Quick intro on SM and its usual workflow
  - Focus on model building and model quality estimates
- Get to know Genome3D and how models from this collaboration will fit in there
- Discuss topics below and work on how to optimally choose between SM and FunFam-models for a given target sequence

## Topics for discussion

### What is the central deliverable of the project?

- Proposal: A process going from target sequence to optimal structural model(s) of domain(s) linked to FunFam annotations like FunSites
  - Part 1: produce optimal combination of API1+API2 with standard SM models
  - Part 2: use API3 to add annotations
- All deliverables for ELIXIR can be based on process above (see below)
- Example case study with homology model + annotations to assess mutations using process above should help for any training material

### What do we need to get optimal combination of API1 & API2

- Benchmarking of API1 & API2 on a dataset with known solution (CAMEO)
  - So far we look at quality estimates, but that's not ground truth
  - Use lDDT as comparison score to focus on high quality models
  - Optimize combination of SM & FunFams to choose best model for given domain
- Needs API1 working automatically on any given target sequence
  - Can retroactively use CAMEO targets for up to a year to combine with SM models assuming that API1 doesn't use information which was only available after CAMEO target was released

### Link to promises from proposal

- WF1: regularly update SM models to put in Genome3D & InterPro
  - Part 1 of proposed process above covers the computations needed here
  - Need to take into consideration computational effort for full model organisms
  - Should be able to use SMR results instead of recomputing SM models
  - Analytics: desire to keep track of SM models requested via Genome3D & InterPro
    - Or is it best to cross-link to display in SMR?
    - Need to define a strategy to deal with cached items. An idea was to have a minimalistic API call to SM for that (to be defined)
- WF2: on demand import of 3D structures into InterPro
  - Should trivially follow the exact same pipeline as WF1
- Training material:
  - Involvement in ELIXIR All Hands Meeting 17-20.6.19?
  - Add process proposed above to ELIXIR training workflow
  - [Webinar already scheduled](https://www.elixir-europe.org/events/webinar-interoperability-protein-structure-sequence-resources). Details can be discussed later.
  - Anything else?
- D1: Publish OpenAPI specification for CATH / SWISSMODEL API
  - OpenAPI specification good enough for API2?
- D2: Documentation / scripts for client implementation of CATH + SWISS-MODEL annotation pipeline
  - Proposed process above covers all of this (assuming it's well documented)
  - All documentation and scripts should go into github as we were doing anyways
- D3: Implementation and documentation tested and verified by InterPro
  - To be done once Part 1 of proposed process above is ready
  - Who to involve in InterPro to test it? I suggest to involve them as soon as a working prototype of WF1 is ready...
- D4: Implementation and documentation tested and verified by PDBe
  - Only using API4 between CATH and PDBe or involvement from SM/SMR needed?

## Minutes

- WF1: regularly update SM models to put in Genome3D & InterPro
  - Need API1 to test the workflow
  - Once API1 is available, SWISS-MODEL will run the past 1 year of CAMEO target and assess the model quality, in comparison with models from the SWISS-MODEL automatic modelling pipeline and the SWISS-MODEL Repository.
  - Handling of multiple alignments: SWISS-MODEL can create models for several alignments, and we can choose the best one based on QMEAN quality estimates.
  - Proposal doesn't require regular updates of the models once the project ends
  - Questions that are still open:
    - Are the model coordinates imported into Genome3D with the API, or linked to?
      - Related is the display of SWISS-MODEL models.
    - If coordinates are imported: who handles updating the models. Ian proposed to write a script for that purpose.
    - Regularity of model updates. How does this affect the load on Genome3D if run automatically from SWISS-MODEL.
    - Submission of full protein models from SWISS-MODEL Repository is not currently possible (Genome3D only accepts domain models) but under consideration. Modelling domains automatically for core species can be considered on the SWISS-MODEL side.
- WF2: on demand import of 3D structures into InterPro
  - This is between CATH and InterPro/PDBe. No involvement from SWISS-MODEL needed.
  - Cross-links: proposal to generalise HEAD requests on API endpoints for all participants in Genome3D (no data exchange, only server log of usage/display)
- Training:
  - Web tutorials: consider using TESS within ELIXIR
  - Videos: Webinar in September 2019
  - Book chapter: 1 page per Genome3D participants
- D1: Publish OpenAPI specification for CATH / SWISSMODEL API
  - Done for API2, will use the same tools/methods for API1
- D2: Documentation / scripts for client implementation of CATH + SWISS-MODEL annotation pipeline
  - Auto-generated documentation for API endpoint sufficient
  - Example API client in this repository qualifies
  - Ian will write a README file describing the 4 APIs + a bit of Sphynx doc, maybe in a separate repository
- D3: Implementation and documentation tested and verified by InterPro
  - To be done by InterPro
- D4: Implementation and documentation tested and verified by PDBe 
  - To be done by PDBe
- Example case study: should be investigated once we have a working WF1 prototype.

Additional points of interest outside of this project / for future proposals:
- Model quality estimation: QMEAN for all models submitted to Genome3D
- General interest in modeling API to replace MODELLER
- Template selection is a problem for CATH and API1. For now we will build several models and choose but CATH would like to use our expertise there.
