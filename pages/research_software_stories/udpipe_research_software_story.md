---
title: "Research Software Story - UDPipe"
search_exclude: false 
description: "multilingual natural language processing tool"
contributors: [] # a comma separated list of contributors' names, as found in _data/CONTRIBUTORS.yml (add yourself to the files if you do not have an entry)
page_id: udpipe_research_software_story
type: research_software_story 
---

## The Problem 
### Evolving a research prototype into a quality, multilingual, scalable NLP framework

The existing UDPipe tool provides basic language analysis functionalities—such as tokenization, POS tagging, lemmatization, and dependency parsing—for a wide range of languages. UDPipe produces structured, normalized text representation in CoNLL-U format, which is essential for both linguists/historians/researchers and downstream tasks such as Named Entity Recognition, Semantic Parsing, etc.

However, the current iteration, UDPipe 2, is a Python-only research prototype that requires a GPU for reasonable performance, which makes it more difficult to deploy compared to its predecessor. The central challenge to be addressed is to demonstrate how research software, specifically UDPipe 2, can evolve from a prototype into a containerized, web-service-ready implementation. The goal is to create a full-scale, high-quality framework (dubbed LinPipe) that can host not only future UDPipe models but also other linguistic tools (e.g., NameTag 3, CorPipe, PERIN, etc.) that is user-friendly and capable of efficiently processing large data volumes on available hardware, while maintaining state-of-the-art performance.

- The new framework should work as easily as UDPipe 1, which can be distributed as a single binary and provides bindings for several programming languages including Python, R, C#, Java, and Perl.
- The existing UDPipe 2 is built on TensorFlow, which requires a working Python environment for serving and makes binding to other languages less practical. It also supports GPUs only on Linux.
- The plan for LinPipe is to use ONNX model representation. Therefore, training can be performed using any framework that supports exporting to ONNX, and inference will use ONNX Runtime that is available as a library and supports a wide range of hardware.


## The Community 
### The software is developed by a small core team

UDPipe and LinPipe are developed by a small team consisting of two developers (Milan Straka and Jana Straková) from the Institute of Formal and Applied Linguistics (ÚFAL), Faculty of Mathematics and Physics, Charles University in Prague. The team has extensive experience in natural language processing (NLP), reaching state-of-the-art results in several NLP tasks and winning several shared tasks in recent years (CoNLL 2018, SIGMORPHON 2019, CoNLL 2020, MultiLexNorm 2021, CRAC 2022-2025).

There are several groups of UDPipe users:
- linguists and NLP researchers who use UDPipe specifically for morphosyntactic analysis in various research projects, including linguistic annotation, corpus linguistics, and computational linguistics. These users sometimes train their own models with UDPipe.
- users from industry and academia who integrate UDPipe into their NLP pipelines for other downstream tasks.

Users and developers interact through direct communication channels: email, conferences and workshops, and GitHub issues.

The main entry point for users is the official UDPipe REST web service hosted by ÚFAL, which provides access to pre-trained models for nearly 100 languages. The service handled approximately 32 million requests in 2023 (90k requests per day on average), 15 million requests in 2024 (40k requests per day on average), and 37 million requests in 2025 (100k requests per day on average).


## Technical Aspects  

UDPipe 2 is a research prototype that can be used either as a standalone tool or as a REST web service. It is implemented in Python and uses TensorFlow as a deep learning framework.

The UDPipe 2 code base consists of 10,000 lines of Python code and development started in 2018. The code also depends on several parts of the original UDPipe 1 code base, spanning approximately 15,000 lines of C++ code (out of 140,000 lines of UDPipe 1 code in total).

The original UDPipe 2 was designed as a research prototype, focusing on achieving state-of-the-art results in morphosyntactic analysis across many languages. In contrast, UDPipe 1 was designed as a production-ready tool.

The goal behind LinPipe is to offer a user-friendly and production-ready tool for NLP processing, capable of delivering the performance of UDPipe 2 and other state-of-the-art or near-state-of-the-art NLP tools, while also being easy to deploy and use on a wide range of hardware configurations.

LinPipe has several components:
- A C++-17 inference engine that can load and run ONNX models using the ONNX Runtime library and provides required NLP functionalities. It should be distributed as a single binary and offer bindings for several programming languages.
- A Python training and evaluation framework allowing training of new models. Most models will be trained using PyTorch, but we also plan to convert some existing TensorFlow models to ONNX. This component will be deployed as a PyPI package, and it is intended primarily for NLP researchers.


### Libraries and Systems 

The C++ inference engine of LinPipe is designed to have little external dependencies, relying primarily on the ONNX Runtime library for wide hardware support. Several additional C++ libraries are bundled directly into the LinPipe code base to minimize external dependencies (including libraries for JSON parsing, REST API handling, subword tokenization, compression, and others).

The Python training and evaluation framework has more dependencies, primarily PyTorch, HuggingFace Transformers, evaluators for specific NLP tasks, and other common Python libraries.

Regarding formats, LinPipe uses a custom JSON-based format to represent documents with linguistic annotations with the goal of allowing easy integration of all included NLP tools. LinPipe will offer visualization of the format in a web browser, and it will provide import/export to common formats such as CoNLL-U, TEI, and others.

Contributing to the Python training and evaluation framework should be relatively straightforward for NLP researchers familiar with PyTorch and HuggingFace Transformers, while contributing to the C++ inference engine may require more effort, as contributors will need to be familiar with C++ and the other libraries used.


## Software Practices 
### LinPipe is developed using modern software practices to ensure quality and maintainability

LinPipe uses Git for version control and provides CI/CD workflows using GitHub Actions. It employs code review for external pull requests on GitHub, as well as internal code review among the two developers. Testing is done using unit tests, with integration tests planned. The team follows semantic versioning for releases, ensuring clear communication of changes and compatibility.

Given the small size of the development team, communication about changes and decisions is currently done informally through direct discussions. However, the team recognizes the importance of documenting decisions and plans to improve this aspect if the team grows in the future.


## Community 
### UDPipe is used by a diverse community of linguists and NLP researchers

Most UDPipe users are linguists and NLP researchers who utilize the tool for morphosyntactic analysis in various research projects. These users usually do not directly contribute code; instead, they propose various feature requests, which they communicate either directly at conferences, via email, or through GitHub issues.


## Tools 
### LinPipe employs a variety of tools to enhance development efficiency and software quality

LinPipe uses a collection of tools to streamline development and ensure software quality:
- **Build System**: LinPipe uses `make` as its build system supporting Linux, Windows, and macOS.
- **Linting**: C++ sources are linted using *clang-tidy*, while Python code uses *flake8* linter.
- **Testing**: The C++ part is tested using *DocTest*, while the Python part uses the standard *unittest* framework.
- **Continuous Integration (CI/CD)**: *GitHub Actions* are utilized to run tests across multiple operating systems. In the future, the CI/CD workflows will be expanded to automatically build and upload the Python package.
- **Packaging**: Python packages will be automatically published on *PyPI*.
- **Maintenance**: The team expects to benefit from *Dependabot*, which is automatically provided by GitHub for dependency management.
- **Documentation Tooling**: *mkdocs-material* is the planned and preferred documentation system for LinPipe.


## FAIR & Open 
### LinPipe is committed to open and FAIR research software practices

The project is committed to open and FAIR practices:
- License: Open source under the MPL-2.0 license.
- Findable/Accessible: The code is publicly hosted and versioned on [GitHub @ ufal/linpipe](https://github.com/ufal/linpipe).
- Metadata: The team plans to add descriptive metadata and ensure it is kept up-to-date.
- Citation: The team intends to add support for citation.
- Unique Identifier: To be obtained via the [LINDAT/CLARIAH-CZ repository](https://lindat.mff.cuni.cz/repository/).
- Packaging: Publishing the software as a downloadable package (via PyPI) is a goal.


## Documentation 
### LinPipe will concentrate on example-based documentation to help users get started quickly

UDPipe 1 has an extensive user documentation at https://ufal.mff.cuni.cz/udpipe/1, including installation instructions, user's manual with a tutorial, API documentation, and detailed model documentation. Furthermore, the REST web service has its own documentation at https://lindat.mff.cuni.cz/services/udpipe/api-reference.php.

UDPipe 2 documentation is currently very rudimentary, consisting of a README file and web page https://ufal.mff.cuni.cz/udpipe/2 with detailed model documentation.

LinPipe aims to provide good user documentation, with tutorials to help users get started quickly and examples illustrating many common use cases for the users to choose from. The team plans to use MKDocs as the documentation system for tutorials, examples, and API documentation. The inference engine is the main priority for documentation, as it is intended for a wider audience of users. The training and evaluation framework will have more of a README-style documentation, with official models serving as examples.


## Sustainability 
### LinPipe is currently developed using grant funding

LinPipe is currently developed by researchers funded by the university and research grants, and the team will seek further research funding to continue development and maintenance of LinPipe in the long term. Note that the team has a strong track record of maintaining and developing NLP tools (MorphoDiTa, UDPipe, NameTag, etc.) over more than a decade, and the team is confident in their ability to sustain LinPipe in the future.


## References 

- Project pages (with supporting material such as publications)
  - https://ufal.mff.cuni.cz/linpipe
  - https://ufal.mff.cuni.cz/udpipe/2
  - https://ufal.mff.cuni.cz/udpipe/1
- Code repositories:
  - https://github.com/ufal/linpipe
  - https://github.com/ufal/udpipe
- Additional models planned for integration into LinPipe:
  - NameTag 3: https://github.com/ufal/nametag3
  - CorPipe: https://github.com/ufal/crac2025-corpipe
  - PERIN: https://github.com/ufal/perin
- Related resources:
  - https://universaldependencies.org/
