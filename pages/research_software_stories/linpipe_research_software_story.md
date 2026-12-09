---
title: "Research Software Story - LinPipe"
search_exclude: false
description: "multilingual natural language processing pipeline, the successor of UDPipe, NameTag, and other NLP tools"
contributors: [Milan Straka, Jana Straková]
page_id: linpipe_research_software_story
type: research_software_story
---

This story is a continuation of the [UDPipe research software story](udpipe_research_software_story), which
described the plan to evolve the UDPipe 2 research prototype into a production-quality framework called LinPipe.
One year later, this story describes what LinPipe is, which of the planned practices have been put in place, and
what has changed compared to the original plan.

## The Problem
### Turning state-of-the-art NLP research prototypes into a single, easy-to-deploy, multilingual pipeline

The Institute of Formal and Applied Linguistics (ÚFAL) at Charles University develops several popular
natural language processing (NLP) tools, such as UDPipe (tokenization, part-of-speech tagging, lemmatization, and
dependency parsing for nearly 100 languages), NameTag (named entity recognition), MorphoDiTa (morphological
analysis), and CorPipe (coreference resolution). These tools achieve state-of-the-art results and have won several
shared tasks, but their latest versions are Python-only research prototypes that need a GPU for reasonable
performance, are difficult to deploy, and each of them uses its own data format and interface. On the other hand,
older production-ready versions (such as UDPipe 1, distributed as a single binary with bindings for several
programming languages) do not reach the accuracy of the current models.

LinPipe aims to bridge this gap: a single multilingual text processing pipeline that integrates all these NLP
tasks, delivers state-of-the-art performance, and is as easy to use and deploy as UDPipe 1, both locally
(on-premises) and as a server-side web service.

- Training and inference are handled separately: models are trained in Python, while inference is performed by an
  efficient C++ engine with no Python runtime required.
- Models will be represented using the ONNX format, so they can be trained in any framework supporting ONNX export
  (with PyTorch expected to be the primary one) and inference will use ONNX Runtime supporting a wide range of hardware.
- All tools exchange data using a common document representation, with import and export of popular formats such
  as CoNLL-U.

Compared to the UDPipe story, the problem is now formulated more broadly: LinPipe is no longer seen primarily as
the next UDPipe, but as the common successor of all the above-mentioned tools.


## The Community
### LinPipe is developed by a small core team for linguists, NLP researchers, and industry users

LinPipe is developed by two developers, Milan Straka and Jana Straková, from ÚFAL, Faculty of Mathematics and
Physics, Charles University in Prague. The team has extensive experience in NLP and in maintaining NLP tools over
more than a decade, reaching state-of-the-art results and winning 11 shared tasks (CoNLL 2018,
SIGMORPHON 2019, CoNLL 2020, EvaLatin 2020, MultiLexNorm 2021, CRAC 2022-2026,
EvaLatin 2024).

The expected users of LinPipe are the existing users of its predecessors:
- linguists, digital humanities researchers, and NLP researchers who want fast and reliable text processing
  (tagging, parsing, named entity recognition, etc.) without having to study these tasks in detail; some of them
  also train their own models;
- users from industry and academia who integrate the tools into their pipelines, especially when efficient
  on-site processing is needed.

The size of this community is illustrated by the UDPipe REST web service hosted by ÚFAL, which handled
approximately 32 million requests in 2023, 15 million requests in 2024, and 37 million requests in 2025.
Users and developers interact via email, conferences and workshops, and GitHub issues.


## Technical Aspects

LinPipe is research software infrastructure: a general-purpose NLP framework intended to be used by many
researchers and projects, and to host the models of several ÚFAL NLP tools. It consists of three main components:

- **C++ inference engine**: implemented in C++20 and distributed as a single binary; it loads an input, applies
  a user-configured pipeline of NLP operations, and writes the result. It is also the basis of the planned REST
  server for server-side processing. Currently, it consists of about 11,000 lines of C++ code (excluding vendored
  libraries and generated data tables).
- **Bindings**: the inference engine is exposed to other programming languages using SWIG-generated bindings;
  Python is the main user-facing API, and Java bindings are also provided for testing a viability of
  a statically-typed language.
- **Training package**: `linpipe.training` is a Python-only package for training and evaluating LinPipe models,
  including model and evaluation infrastructure based on the [minnt](https://minnt.org/) framework for
  PyTorch.

The design of the inference engine has been substantially refined since the UDPipe story. Data are represented
as a `Corpus` of `Documents`, each consisting of `Layers` storing the annotations (plain text, tokens, labeled
tokens, token spans, labeled token spans, ...). The layers expose their content through `Views`, which provide a
uniform API for accessing a particular kind of linguistic information independently of its storage, so that NLP
operations do not depend on concrete layer types. Pipelines are described on the command line or in the API as a
sequence of operations (including loading and saving in various formats). Models are managed by a model hub that
downloads models from an online repository described by JSON metadata (validated by JSON Schemas), verifies their
integrity using SHA-256 checksums, supports concurrent use via file locking, and keeps loaded models in a thread-safe
cache.

The development of the first models is planned in the following order: NameTag 4 (named entity recognition) first,
followed by UDPipe 3 (morphosyntactic analysis). The ONNX Runtime integration is still planned and will be added
together with the first neural models.


### Libraries and Systems

The C++ inference engine is designed to have minimal external dependencies, so that it can be easily compiled
and distributed on all major platforms. All its dependencies are therefore vendored directly in the repository,
each with a README describing its origin and a script for updating it to a new version:
- JSON for Modern C++ for JSON processing;
- cpp-httplib with Mbed TLS for downloading models and for the REST server (Mbed TLS replaced OpenSSL to
  simplify building on all platforms);
- {fmt} for string formatting, fast_float for number parsing, unordered_dense for hash tables;
- SentencePiece and fastText for subword tokenization and embeddings, Oniguruma for regular expressions, UniLib for
  Unicode support, liblzma for compression;
- doctest for unit testing.

The `linpipe.training` package depends primarily on PyTorch, HuggingFace, and minnt (and therefore on the
common Python scientific ecosystem); additional dependencies and task-specific evaluators will be added
with the individual models.

Regarding formats, LinPipe uses its own JSON-based document format (`lif`, _Li_nPipe _f_ormat) so that all
integrated NLP tools can exchange data, and it will provide import and export of common formats such as plain text,
CoNLL-U, TEI, and others.

Contributing to the training package should be straightforward for NLP researchers familiar with PyTorch, while
contributing to the inference engine requires familiarity with modern C++; the developer documentation and a
documented code style aim to make this easier.


## Software Practices
### Every change is reviewed, tested, and checked on all supported platforms

LinPipe uses Git for version control, with the main repository hosted on GitHub. All changes are made through
pull requests and reviewed by the other developer before being merged, which has also proven valuable as a way of
discussing design decisions; larger design decisions are first described in the developer documentation/PR/issue,
discussed at regular meetings, and only then implemented.

Every pull request is automatically checked by continuous integration, which:
- compiles the C++ sources with warnings treated as errors and runs the unit tests on Linux (several versions of
  GCC and Clang, on both amd64 and aarch64), Windows (Visual Studio, on both x64 and arm64), and macOS (Clang on
  arm64);
- builds and tests the Python and Java bindings on Linux (amd64 and aarch64), Windows, and macOS;
- checks formatting using clang-format, lints the code with clang-tidy (with warnings reported as errors), and
  verifies that all sources are ASCII-only.

The project follows semantic versioning; the Python packages are released as initial development releases on
TestPyPI, built automatically by GitHub Actions as binary wheels for Linux, Windows, and macOS on both amd64 and
arm64.

LinPipe also provides instructions for AI coding agents (an `AGENTS.md` file) describing the project structure,
code style, and the commands for compiling, testing, formatting, linting, building the bindings, and building the
documentation, so that AI-assisted contributions follow the same quality standards and are checked by the same
tools as all other changes.

Compared to the plan described in the UDPipe story, code review now covers all changes (not only external pull
requests), linting and formatting checks became part of CI, and the CI was extended to the bindings and to the
aarch64/arm64 architecture.


## Community
### Users will start with the Python package and the documentation website, developers with the developer documentation

The intended user journey starts at the [linpipe.org](https://linpipe.org/) website, continues by installing
the `linpipe` Python package from PyPI (which also provides the `linpipe` command-line tool), and running a pipeline
from the command line or from Python. Example inputs together with example commands, and examples of the Python and
Java APIs, are part of the repository.

For new developers, the documentation website contains a developer section describing the system architecture,
the design of individual parts, and the code style; the `AGENTS.md` file additionally serves as a concise summary
of the development workflow.

Since LinPipe does not yet provide trained models, its user community currently consists mostly of the users of
its predecessors, who communicate their needs and feature requests via email, conferences, and GitHub issues; we
expect the LinPipe user community to grow once the first models are released.


## Tools
### Automation keeps the quality checks, bindings, packages, and documentation consistent

LinPipe uses the following tools:
- **Build System**: `make` (with a shared set of makefiles supporting GCC, Clang, and Visual Studio) for the
  C++ engine; SWIG for generating the bindings; scikit-build-core for building the Python wheels.
- **Formatting and Linting**: *clang-format* and *clang-tidy* for C++ (with `make check` checking only changed
  files for fast feedback, and `make reformat` fixing formatting automatically); *flake8* for Python.
- **Testing**: *doctest* for C++ unit tests; the bindings are tested by running the Python and Java examples.
- **Continuous Integration**: *GitHub Actions* running the tests, the bindings tests, the style checks, and the
  linting on all supported platforms.
- **Packaging**: GitHub Actions workflows building the `linpipe` package (source distribution and binary wheels
  for Linux, Windows, and macOS on amd64 and arm64) and the `linpipe.training` package, and publishing them to
  (Test)PyPI.
- **Documentation Tooling**: *Zensical* builds the documentation website. The Python API reference is generated
  automatically: the documentation comments in the SWIG interface files are exported as Python docstrings into a
  generated `.pyi` stub, which Zensical renders. Similarly, the reference of all pipeline operations is generated
  automatically from the C++ operation registry, so the documentation always matches the code.

Instead of the originally planned mkdocs-material, LinPipe uses Zensical, its successor developed by the same
team.


## FAIR & Open
### LinPipe is developed in the open and distributed through standard channels

The project is committed to open and FAIR practices:
- License: Open source under the MPL-2.0 license, for both the inference engine and the training package.
- Findable/Accessible: The code is publicly hosted and versioned on [GitHub @ ufal/linpipe](https://github.com/ufal/linpipe),
  with the documentation at [linpipe.org](https://linpipe.org/).
- Packaging: The `linpipe` and `linpipe.training` packages are published as initial development releases on
  TestPyPI, with descriptive package metadata; releases on PyPI will follow.
- Interoperability: Models are described using machine-readable JSON metadata with published JSON Schemas;
  documents will be importable and exportable in common formats such as CoNLL-U; models will use the open ONNX
  format.
- Reusability: Besides the command-line tool, LinPipe is accessible via Python and Java APIs (with the possibility
  of adding any other SWIG-supported language), and the planned REST server will make it accessible from
  any programming language.
- Citation and Unique Identifier: Still planned; a persistent identifier will be obtained via the
  [LINDAT/CLARIAH-CZ repository](https://lindat.mff.cuni.cz/repository/) together with the first stable release.


## Documentation
### Documentation is generated from a single source of truth whenever possible

The main entry point of the documentation is the [linpipe.org](https://linpipe.org/) website, built by Zensical
from the repository. It currently contains:
- an overview of the design and goals of LinPipe;
- a user manual describing how pipelines are specified;
- a reference of all pipeline operations, generated from the C++ code;
- a Python API reference, generated from the documentation comments in the SWIG interface files;
- developer documentation describing the system architecture, design of individual components, and the code style.

Generating the reference documentation from the code proved very useful, as it avoids the documentation getting
out of sync with the implementation. The installation instructions, tutorials, and model documentation will be
written together with the first released models; the training package will be documented mainly by its README,
with the official models serving as examples.


## Sustainability
### LinPipe is developed by an experienced team with a long track record of maintaining NLP tools

LinPipe is developed by researchers funded by the university and research grants; the current development is
co-funded by the European Union and the Ministry of Education, Youth and Sports of the Czech Republic. The team
will seek further research funding to continue development and maintenance of LinPipe in the long term.

The team has maintained NLP tools such as MorphoDiTa, UDPipe, and NameTag for more than a decade. The main risk
is the small size of the team; this is mitigated by both developers reviewing all changes (so that every part of
the code is known to both of them), by the developer documentation, and by extensive automation of testing,
packaging, and documentation, which reduces the maintenance effort.


## References

- Project pages
  - https://linpipe.org/
  - https://ufal.mff.cuni.cz/linpipe
- Code repository:
  - https://github.com/ufal/linpipe
- Predecessors:
  - UDPipe research software story: [udpipe_research_software_story](udpipe_research_software_story)
  - UDPipe: https://ufal.mff.cuni.cz/udpipe
  - NameTag: https://ufal.mff.cuni.cz/nametag
  - MorphoDiTa: https://ufal.mff.cuni.cz/morphodita
  - CorPipe: https://github.com/ufal/corpipe
- Used frameworks and formats:
  - minnt: https://minnt.org/
  - ONNX: https://onnx.ai/
  - Zensical: https://zensical.org/
  - Universal Dependencies: https://universaldependencies.org/
