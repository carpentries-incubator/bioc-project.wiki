## Lesson plan

Brainstorm lesson points, and organise them thematically, to facilitate the design of episodes.

### Introduction to Bioconductor

See the episode [Introduction to Bioconductor](https://carpentries-incubator.github.io/bioc-project/02-introduction-to-bioconductor/index.html).

Topics:

- [ ] Mission statement and objectives
- [x] Brief history of the Bioconductor project (e.g., timeline of milestones)
- [x] Core publications of the Bioconductor project (i.e., core infrastructure, not research papers simply using Bioconductor packages)
- [x] Relationship to the CRAN repository
- [x] Release cycle
- [x] Types of packages
- [x] The Bioconductor main website
- [ ] The Bioconductor support website
- [x] Package classification using biocViews
- [x] Interoperability of Bioconductor packages
- [x] Education: Conferences, workshops, courses, (online) books, YouTube channel
- [x] Communication: support website, Slack workspace, developers mailing list
- [x] Governance: Scientific, Technical, and Community Advisory Boards (i.e., SAB, TAB, and CAB)
- [x] Code of Conduct (CoC) Committee
- [x] Overview of packages in an analytical workflow

Challenges:

- [x] Find information on the Bioconductor main website
- [ ] Explore software packages using biocViews on the Bioconductor main website
- [ ] Explore annotation packages using biocViews on the Bioconductor main website
- [ ] Explore workflow packages using biocViews on the Bioconductor main website

### Installing Bioconductor

See the episode [Installing Bioconductor](https://carpentries-incubator.github.io/bioc-project/03-installing-bioconductor/index.html).

Topics:

- [x] Installing the `BiocManager` package
- [x] Bioconductor releases and their relationship to R versions
- [x] Versioning of Bioconductor packages
- [x] The release and devel branches of the Bioconductor repository
- [x] Installing Bioconductor packages
- [x] Checking for package updates
- [x] Updating Bioconductor packages
- [x] Finding packages using biocViews

Challenges:

- [ ] Install BiocManager from CRAN

### Getting help

See the episode [Getting help](https://carpentries-incubator.github.io/bioc-project/04-getting-help/index.html).

#### Using the local documentation installed with packages

- [ ] Man pages (description, arguments, examples)
- [ ] Vignettes

#### Using online documentation

- [ ] Package landing pages
- [ ] The Bioconductor main website
- [ ] Educational materials from courses and workshops
- [ ] Workflow packages and vignettes

#### Asking for help

- [ ] The Bioconductor support site
- [ ] Issues on source code repositories (e.g., GitHub)
- [ ] Why you should not email package developers directly

Challenges:

- [ ] TODO

### The S4 class system and Bioconductor common classes

_This section does not have a dedicated episode yet. It may be too technical to appear in this lesson as is._

Topics:

- [ ] Common data structures: `DNAStringSet`, `GRanges`, `GAlignments`, `SummarizedExperiment`, `TxDb`
- [ ] Bioconductor Core Team
- [ ] Less redundancy
- [ ] More interoperability
- [ ] Stability: slow and thoughtful development
- [ ] Part of the review for new packages
- [ ] Classes and basic functionality implemented separately from data processing methods
- [ ] S4 is a formal definition of class slots and types
- [ ] S4 implements inheritance and validity checks

Challenges:

- [ ] TODO

### Working with biological strings

See the episode [Biostrings](https://carpentries-incubator.github.io/bioc-project/05-biostrings/index.html).

Topics:

- [x] Motivation for representing biological strings as S4 objects
- [x] Representing a single DNA string
- [x] Importing a collection of DNA strings from a file
- [x] Examples of methods available to process biological strings

Challenges

- [ ] Install the `Biostrings` package.
- [ ] Inspect the `DNA_ALPHABET` built-in object.
- [ ] Import a small set of DNA sequences from a FASTA file; inspect the class of the object.
- [ ] Use the `letterFrequency()` function. Compare with regular character string inputs.
- [ ] List the package vignettes and examine their contents.

### Bioconductor and Python

No episode yet.

- [ ] The `basilisk` package
