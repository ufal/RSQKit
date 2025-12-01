---
title: "Research Software Story - UDpipe"
search_exclude: false 
description: "multilingual processing tool"
contributors: [] # a comma separated list of contributors' names, as found in _data/CONTRIBUTORS.yml (add yourself to the files if you do not have an entry)
page_id: udpipe_research_software_story
type: research_software_story 
---

<!-- 
Please keep all sections and fill them in.

If this is not possible for any reason - you may remove sections (you will need to explain to the Editorial Board in your pull request why certain sections are not present).

The text describing what is needed in the sections can be removed.

Once you have completed your research community entry - please add it to _data/sidebars/main.yml under the Research Software Stories entry in alphabetical order.

All markdown and page metadata comment sections can be removed before you submit a pull request.
-->


## The Problem 
### Evolving a research prototype into a quality, multilingual, scalable framework

<!--

**What scientific or practical problem does the software solve?**

**Questions:**

- What was difficult, fragile, slow, or unreliable before this software existed?
- What scientific question or workflow needed improvement?
- Why was existing tooling not enough?
- What assumptions sit behind the problem?
- What boundaries or limitations define the scope?

*Write 2-3 full sentences first, then add bullets if helpful.*

-->

The existing UDPipe tool provides basic language analysis functionalities—such as tokenization, POS tagging, lemmatization, and dependency parsing—across a wide range of languages. UDPipe produces structured, normalized text representation in CoNLL-U format, which is essential for downstream tasks like Named Entity Recognition or Sentiment Analysis.

However, the current iteration, UDPipe 2, is a Python-only research prototype that requires a GPU for reasonable performance, which makes it more difficult to deploy compared to its predecessor. The central challenge addressed by LinPipe is to show how research software, specifically UDPipe 2, can evolve from a prototype into a containerized, web-service ready implementation. The goal is to create a full-scale, quality framework (LinPipe) that can host not only future UDPipe models but also other linguistic tools (e.g., NameTag 3) and be capable of efficiently processing large data volumes.

## The Community 
### The software is developed by a small core team.


<!--

- Describe how the development is organised (e.g. is it one person, many, how are they organised and/or governed)
- Who are the users - how experienced are they in using your software?

**Who builds the software and who uses it?**

**Questions:**

- Who are the developers and contributors?
- Who relies on the software in their research?
- What roles or expertise are involved?
- How do these groups interact?
- Are there gaps, risks, or single points of failure?

*2-3 full sentences, then optional bullets.*

-->


The user community is very large and relies heavily on the resulting service. The official UDPipe service, available via REST, handled approximately 90,000 requests per day (over 32 million requests per year) in 2023. While UDPipe 2 is primarily intended as a research tool rather than a user-friendly replacement for UDPipe 1, LinPipe is being built with core goals like ease of use and good documentation to serve a broader audience

## Technical Aspects  

<!--

**What is the software, technically?**

**Questions:**

- What type of software is it (e.g. analysis tool, prototype tools, workflow, service, registry …)?
- What tier of software is it (analysis code, prototype tools, research software infrastructure - see https://everse.software/RSQKit/three_tier_view)
- Which languages, frameworks, or technologies does it use?
- How large or complex is the codebase? (e.g. size, complexity, activity, when did development start)
- What constraints shape it? (data size, performance, domain-specific rules)

*Begin with full sentences.*

-->

High-performance, multi-language system based on C++ and Python

LinPipe is designed as a full-scale framework intended to transition existing tools (like UDPipe) into an integrated State-of-the-Art (SotA) service.

LinPipe development features a C++ component dedicated solely to inference (training is not supported in the C++ part) and a Python component intended for model training and evaluation metrics.

### Libraries and Systems 

<!--
**What major libraries, systems, or ecosystems does the software depend on?**

**Questions:**

- What scientific libraries, frameworks, or APIs does it rely on?
- Which external systems does it integrate with?
- What data formats or domain tools must it support?
- What does someone need to know before contributing?

*Write 2-3 clear sentences before listing items.*

-->

**TODO**
<!--
e.g.:
C++20
pytorch
GPU acceleration
CONLLu processor
mBert, RobeCzech etal.

-->

## Software Practices 


<!--

**What practices guide development and collaboration?**

**Questions:**

- How do you use version control?
- Is there code review? Testing? Release processes?
- How are decisions made?
- How do people communicate about changes?
- What's informal but still important?
- What have the benefits been of using these practices?

*First: 2-3 sentences capturing reality as it is.*

-->

**TODO**
<!--
semver should be mentioned here
 -->

## Community 


<!--

**How do new users and developers start using or contributing to the software?**

**Questions:**

- What is a typical user (developer) journey?
- What do new contributors usually do first?
- What examples, notebooks, wikis, or tutorials exist?
- How do people learn the workflow?
- What obstacles do newcomers face?

*Write full sentences about the “on-ramp”, then add bullets.*

-->

**TODO**

## Tools 


<!--

**Questions:**

- What linters, formatters, CI systems, test runners, or similar are used?
- How do you containerise or package the environment?
- What workflow or documentation tools help keep things stable?
- Which of these tools make daily development easier?

*Begin with sentences; bullets optional.*

Note: if any tools mentioned don’t exist in https://github.com/EVERSE-ResearchSoftware/RSQKit/blob/main/_data/tool_and_resource_list.yml consider adding them

-->

The project uses specific tools to streamline development and deployment:
- **Build System**: LinPipe uses `make` as its build system, which the developers find more suitable than CMake.
- **Testing**: *DocTest*, *unittest* (python std lib)
- **Linting**: *flake8*
- **Continuous Integration (CI/CD)** **TBD**: *GitHub Actions* will be utilized to run tests across multiple operating systems. The CI/CD workflows will be expanded to include building and uploading the Python package automatically.
- **Packaging**: Python packages will be automatically published on *PyPI*.
- **Maintenance**: The team expects to benefit from *Dependabot*, which is automatically used by GitHub for dependency management.
- **Documentation Tooling**: *MKDocs* is the planned and preferred documentation system for LinPipe.


## FAIR & Open 


<!--

**How does your software align with FAIR principles and open practices?** *2-3 sentences*

**Questions:**

- Is the code publicly findable? How?
- What licence do you use?
- How can others access the software and its documentation?
- What formats or standards promote interoperability?
- How can others reuse or build on your work?
- How open is the development process?

Note: to understand more about FAIR see - https://everse.software/RSQKit/fair_rs

-->

The project is committed to open and FAIR practices:
- License: The software is open source under the MPL-2.0 license.
- Findable/Accessible: The code is publicly hosted and versioned [on GitHub @ ufal/linpipe](https://github.com/ufal/linpipe).
- Metadata: The team plans to add descriptive metadata and ensure it is kept up-to-date.
- Citation: The team intends to add support for citation.
- Unique Identifier: Will be obtained via [LINDAT/CLARIAH-CZ repository](https://lindat.mff.cuni.cz/repository/).
- Packaging: Publishing the software as a downloadable package (via PyPI) is a goal.



## Documentation 

<!--

**What documentation exists, and where is it?**

**Questions:**

- Where is the main entry point?
- What forms of documentation exist (README, wiki, notebooks…)?
- What is missing or incomplete?
- What do users find most useful right now?
- What do *you* wish existed?

*Write sentences first, then bullets for specifics.*

-->

Currently, documentation for LinPipe is described as "very rudimentary". UDPipe 2 has a README. The goal for LinPipe is to have good documentation. The team plans to use MKDocs as the documentation system. Documenting the project will help new users and contributors learn how to work with the tools.

## Sustainability 
### Add a short one-two liner subtitle about how is the research software being made sustainable

<!--

**How is the software managed, maintained, and supported over time?**

**Questions:**

- Who maintains it?
- How active is the project?
- What governance (formal or informal) exists?
- What funding supports development or maintenance?
- What risks or future uncertainties matter?
- What plans exist beyond current grants?

*Begin with a few sentences. Clarity beats detail.*

-->

**TODO**

## References 

<!--

**What external material shapes or supports the project?**

**Questions:**

- Documentation
- Tools
- Research papers
- External standards
- Anything the story builds upon

*Write 1-2 sentences, then list items.*

-->
- Project pages (with supporting material such as publications)
  - https://ufal.mff.cuni.cz/linpipe
  - https://ufal.mff.cuni.cz/udpipe
- Code repositories:
  - https://github.com/ufal/linpipe
  - https://github.com/ufal/udpipe
- Misc:
  - https://universaldependencies.org/


