# Contributing to CPTACdata

Report bugs and request features at
<https://github.com/waldronlab/CPTACdata/issues>. Pull requests should
target the `devel` branch and pass `R CMD check` and `BiocCheck`, which
run on every pull request.

## Use of AI tools

CPTACdata was developed with the help of Anthropic's Claude models. No
other AI tools (such as GitHub Copilot, Posit Assistant or ChatGPT) were
used.

### Tools and extent

- **Claude Code** (command-line tool), with Claude Haiku 5.5 and Claude
  Opus 5.5, drafted most of the code, tests, documentation and vignettes.
  This includes the initial commit (`appendCPTAC()`, the PDC GraphQL
  helpers, the `cptacProjects` build script and the first tests), later
  features such as `getCPTAC()`, `cptacCohorts` and the PDC Data Use
  Agreement prompt, refactoring to address `BiocCheck` findings, and the
  CI workflows.
- **Claude GitHub Action** (`claude[bot]`, Claude Sonnet 5.5) wrote one
  pull request commit (`3aebb13`) on request, and reviews pull requests
  through `.github/workflows/claude.yml`.

Commits that an AI tool helped write say so in a trailer, such as
`Co-Authored-By: Claude Opus 5.5` or `Assisted-by: Claude Haiku 5.5`.
The initial commit was drafted with Claude Code before this convention
was adopted and has no trailer. `git log` gives the full record.
Claude is listed as a contributor (`ctb`) in `DESCRIPTION`.

### Review, validation and testing

The maintainer directed each change, decided on the design (for
example, asking for consent to the PDC Data Use Agreement instead of
accepting it silently, and keeping technical replicates), and read and
edited every AI-drafted change before committing it. Changes were
validated by:

- unit tests with `testthat` that use recorded PDC API responses
  (`tests/testthat/fixtures/`), so they run offline;
- checking queries and results by hand against the live PDC API;
- sanity checks in the data set build scripts in `data-raw/`, such as
  checking that every sample label matches a PDC aliquot;
- `R CMD check` and `BiocCheck` on every push and pull request.

### Licensing and provenance

The code was written for this package from the PDC API documentation and
the Bioconductor packages it builds on; it is not copied from other
projects. Claude was used through a Claude Team plan, which is governed
by Anthropic's [Commercial Terms of
Service](https://www.anthropic.com/legal/commercial-terms). Under those
terms the customer owns its outputs, and Anthropic assigns to the
customer any right, title and interest it has in them. The AI-assisted
code can therefore be distributed under the package's Artistic-2.0
license.

### Responsibility

The maintainer, Marcel Ramos, is responsible for all code in CPTACdata,
whether or not an AI tool helped write it, including its correctness,
reliability and maintenance in Bioconductor.

