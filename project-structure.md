# Workgroups

* **Management**: planning, hosting hangouts/meetings, reporting **(WG1)**
* **Use cases**: provide clear understanding, list challenges/risks, provide input (meta)data and define expected results/output. **(WG2)**
* **Workflows**: descriptions (mix **WG2/WG3**), provide blueprint workflows/CWL/WDL, etc. **(WG3)**
* **Tools**: packaging, re-usable/producible. **(WG4)**
* **Implementation(s)**: link with other ELIXIR implementation networks such as Galaxy, Cloud infra (EOSC) etc. < provide input to **WG4** about required workflow setups/definitions. **(WG5)**

![workgroup structure](img/workgroups.png)

## WG1 Management

* Frequent workgroup meetings: monitor progress, monitor and manage changes to project scope.
* Communication (GH-issues, GH-wiki, e-mail, organise and inform about meetings)

## WG2 Use cases

The use cases should always be leading to provide real-world, usable, and most important useful workflows for users dealing with metabolite identification.

* [x] **UC1**: [Tomato](https://github.com/elixir-metabolomics-community/project-information/wiki/identification-usecase-tomato) including publicly available data set(s).
* [ ] **UC2**: [Human](https://github.com/elixir-metabolomics-community/project-information/wiki/identification-usecase-human) including publicly available data set(s).
* [ ] **UC3**: [Lipids](https://github.com/elixir-metabolomics-community/project-information/wiki/identification-usecase-lipids) including publicly available data set(s).

### Milestones

* June 2019
   * [ ] WG2_M1: Documents (freeze of GH-wiki pages) that describe the 3 use cases for discussion at [Metabolomics2019](http://metabolomics2019.org/).
   * [ ] WG2_M2: Design choices for the workflow (with **WG3**): initial (example) input data and description of expected output (format) and interoperability aspects (could result in a paper) Michael van Vliet, Kristian Peters and Ralf Weber
* t.b.d.
   * [ ] WG2_M3: Workflow in Galaxy and a demonstration / 
   * [ ] WG2_M4: Demonstrate identification pipeline(s) with real data at several infrastructures

## WG3 Workflows

### Milestones

* t.b.d.
   * [ ] WG3_M1: Workflow blueprint(s): tools required for different workflows (each use case). Capture this in an open and community accepted/useful format (e.g. CWL, WDL, Snakefile).
   * [ ] WG3_M2: Workflow repository, for easy and automated access, versioning, and technical documentation.
   * [ ] WG3_M3: Workflow documentation and tutorial(s).
   * [ ] WG3_M4: Update workflow blueprint(s)
   * [ ] WG3_M5: Define workflow release/update strategy.

## WG4 Tools

### Milestones

* t.b.d.
   * [ ] WG4_M1: Tools inventory/matrix: tools specified within the WG3 workflows, overview of availability, license, state, developer/support, input/output (format), input for tool x,y,z, (interoperability).
   * [ ] WG4_M2: Report on tool availability, overlap, missing, maturity. Can the results of similar tools be combined to improve/increase output?
   * [ ] WG4_M3: Tool improvement suggestions, standardise in-/output, interface adjustments (GUI>CLI)
   * [ ] WG4_M3: Setup automated testing, building and packaging of individual tools.

## WG5 Implementation Strategies, documentation, and education

### Milestones

* t.b.d.
   * [ ] WG5_M1: Inventory of possible implementation option (available within the ELIXIR eco-system preferably).
   * [ ] WG5_M2: Identify (realistic) implementation options (best/max. 3) for running the identification pipelines. Including assessment of usage/applicability within the metabolomics domain.
   * [ ] WG5_M3: Implement workflows into supporting digital research environments.
   * [ ] WG5_M4: Setup online tutorial/course and make available via: [TESS](https://tess.elixir-europe.org/)