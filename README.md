# 🗂️ LlamaIndex 🦙 (GPT Index)

## What We Cannot Say

- `certifies_zero_unknowns: false`
- **Fork provenance and non-authorship**: `Atlas3DSS/llama_index` is a historical GitHub fork of upstream `run-llama/llama_index` (originally `jerryjliu/gpt_index`, MIT License, `Copyright (c) Jerry Liu`). All non-README code and assets match upstream commit `cb5da725cdf634fbe4670b3968ba660a6289f50e` (`2023-03-26`, `gpt_index/VERSION` `0.4.39`; `0` non-README code commits ahead of `cb5da725cdf634fbe4670b3968ba660a6289f50e`); the sole `Atlas3DSS` addition is this README-only epistemic header. Upstream source code, tests, examples, and benchmarks are upstream work by `run-llama/llama_index` contributors and are not `Atlas3DSS` original work.
- **No audit or reproduction by `Atlas3DSS`**: `Atlas3DSS` has not audited, security-reviewed, benchmarked, or executed `tests/`, `examples/`, or `benchmarks/struct_indices/spider` on this fork (`0` GitHub Actions runs recorded on `Atlas3DSS/llama_index`).
- **Stale snapshot and dependency drift**: Commit `cb5da725cdf634fbe4670b3968ba660a6289f50e` dates from `2023-03-26` (`7,507` commits behind `run-llama/llama_index@abf5e30743f8c2c46fce69c9a935091e10423fb9` as of the `2026-12-09` audit snapshot). `setup.py` leaves upper version bounds unpinned for `dataclasses_json`, `langchain`, `numpy`, `openai>=0.26.4`, `pandas`, and conditional `tiktoken`/`transformers`, and `.github/workflows/unit_test.yml` targeted Python `3.8`–`3.9`. We cannot claim installation, import, or runtime compatibility with current Python releases, current PyPI `llama-index`/`openai`/`langchain` packages, or current external LLM APIs.
- **Unverified upstream claims and external links**: Qualitative cost/performance claims in the verbatim upstream text below carry no benchmark numbers or reproducible measurement protocol in `README.md`. External URLs (`gpt-index.readthedocs.io`, `pypi.org`, `twitter.com`, `discord.gg`, `llamahub.ai`) and the upstream placeholder DOI (`10.5281/zenodo.1234` in `CITATION.cff` and the citation block below) are not controlled or verified by `Atlas3DSS`.
- **No safety or fitness guarantee**: This fork provides no guarantee of correctness, absence of code or dependency vulnerabilities, or suitability for production use.

## What We Can Falsify

| Claim | Binary Kill Condition | Status |
|---|---|---|
| All non-`README.md` files in `Atlas3DSS/llama_index` match `run-llama/llama_index@cb5da725cdf634fbe4670b3968ba660a6289f50e` (`0` non-README code commits ahead of `cb5da725cdf634fbe4670b3968ba660a6289f50e`); `gpt_index/VERSION` is `0.4.39` and `LICENSE` states MIT (`Copyright (c) Jerry Liu`). | `git diff cb5da725cdf634fbe4670b3968ba660a6289f50e -- . ':(exclude)README.md'` is non-empty, `gpt_index/VERSION` != `0.4.39`, or `LICENSE` does not state MIT / `Copyright (c) Jerry Liu`. | **not yet falsified** |
| Installing this repository locally via `pip install -r requirements.txt` (`-e .` / `setup.py`) exposes a top-level `llama_index` package matching `from llama_index import GPTSimpleVectorIndex, SimpleDirectoryReader`. | Repository tree contains no `llama_index/` directory (`setup.py` packages `gpt_index/`, while `setup_llama.py` relies on an externally rewritten `llama_index/` directory built by `scripts/create_llama_package.sh`). | **falsified** (617-entry tree has `gpt_index/` and zero `llama_index` paths; `GPTSimpleVectorIndex` and `SimpleDirectoryReader` are exported in `gpt_index/__init__.py`) |
| As stated in the upstream `Example Usage` section below, indices reside in a root `indices` folder and a list of indices follows that sentence in `README.md`. | Repository root has no `indices/` directory, or no index list follows that sentence in the upstream README text. | **falsified** (indices reside in `gpt_index/indices/`, not root `indices/`, and no list of indices appears below that sentence) |
| Installing `requirements.txt` and `data_requirements.txt` from this `0.4.39` snapshot and running `pytest tests` (`Makefile`, `.github/workflows/unit_test.yml`) succeeds. | Dependency resolution, editable install, or `pytest tests` exits non-zero. | **untested** (`0` CI runs on `Atlas3DSS/llama_index`; not executed by `Atlas3DSS`) |
| Running `pip install llama-index` and executing the verbatim `Example Usage` snippet (`GPTSimpleVectorIndex`, `save_to_disk`, `query`) against current PyPI and live OpenAI APIs succeeds. | Any command raises `ImportError`, `AttributeError`, authentication error, or API error. | **untested** (not executed by `Atlas3DSS`; PyPI `llama-index` is maintained externally by `run-llama`) |
| This `0.4.39` snapshot delivers reproducible cost/performance tradeoffs or benchmark outputs via `benchmarks/struct_indices/spider`. | No reproducible benchmark command, pinned dataset, and measured output exist, or fresh execution fails to reproduce reported behavior. | **untested** (no benchmark numbers appear in `README.md`; `Atlas3DSS` has not executed `benchmarks/struct_indices/spider`) |

## What We Cannot Falsify

These statements record chosen human scope, editorial, and legal commitments and carry zero weight inside formal or empirical verdicts:

- **Historical fork retention**: Keeping `Atlas3DSS/llama_index` public as an un-rebased `2023-03-26` fork snapshot of `run-llama/llama_index@cb5da725cdf634fbe4670b3968ba660a6289f50e` is an organizational scope choice.
- **Verbatim upstream preservation**: Retaining the upstream `run-llama/llama_index` README text verbatim below this epistemic header (including its `2023` rebranding notices, links, and BibTeX entry) is a provenance-preservation commitment.
- **Licensing and attribution**: Upstream MIT licensing (`LICENSE`, `Copyright (c) Jerry Liu`) and citation metadata (`CITATION.cff`) are legal and attribution commitments.
- **Epistemic header convention**: Placing unknowns, falsifiable claims with binary kill conditions, and non-falsifiable commitments at the top of `README.md` is an `Atlas3DSS` editorial policy.

---

**Upstream README (verbatim from `run-llama/llama_index@cb5da725cdf634fbe4670b3968ba660a6289f50e`, MIT License, `Copyright (c) Jerry Liu`):**

> ⚠️ **NOTE**: We are rebranding GPT Index as LlamaIndex! We will carry out this transition gradually.

> **2/25/2023**: By default, our docs/notebooks/instructions now reference "LlamaIndex"
instead of "GPT Index".

> **2/19/2023**: By default, our docs/notebooks/instructions now use the `llama-index` package. However the `gpt-index` package still exists as a duplicate!

> **2/16/2023**: We have a duplicate `llama-index` pip package. Simply replace all imports of `gpt_index` with `llama_index` if you choose to `pip install llama-index`.

LlamaIndex (GPT Index) is a project that provides a central interface to connect your LLM's with external data.

PyPi: 
- LlamaIndex: https://pypi.org/project/llama-index/.
- GPT Index (duplicate): https://pypi.org/project/gpt-index/.

Documentation: https://gpt-index.readthedocs.io/en/latest/.

Twitter: https://twitter.com/gpt_index.

Discord: https://discord.gg/dGcwcsnxhU.

LlamaHub (community library of data loaders): https://llamahub.ai

## 🚀 Overview

**NOTE**: This README is not updated as frequently as the documentation. Please check out the documentation above for the latest updates!

### Context
- LLMs are a phenomenonal piece of technology for knowledge generation and reasoning. They are pre-trained on large amounts of publicly available data.
- How do we best augment LLMs with our own private data?
- One paradigm that has emerged is *in-context* learning (the other is finetuning), where we insert context into the input prompt. That way,
we take advantage of the LLM's reasoning capabilities to generate a response.

To perform LLM's data augmentation in a performant, efficient, and cheap manner, we need to solve two components:
- Data Ingestion
- Data Indexing

### Proposed Solution

That's where the **LlamaIndex** comes in. LlamaIndex is a simple, flexible interface between your external data and LLMs. It provides the following tools in an easy-to-use fashion:

- Offers **data connectors** to your existing data sources and data formats (API's, PDF's, docs, SQL, etc.)
- Provides **indices** over your unstructured and structured data for use with LLM's. 
These indices help to abstract away common boilerplate and pain points for in-context learning:
   - Storing context in an easy-to-access format for prompt insertion.
   - Dealing with prompt limitations (e.g. 4096 tokens for Davinci) when context is too big.
   - Dealing with text splitting.
- Provides users an interface to **query** the index (feed in an input prompt) and obtain a knowledge-augmented output.
- Offers you a comprehensive toolset trading off cost and performance.


## 💡 Contributing

Interesting in contributing? See our [Contribution Guide](CONTRIBUTING.md) for more details.

## 📄 Documentation

Full documentation can be found here: https://gpt-index.readthedocs.io/en/latest/. 

Please check it out for the most up-to-date tutorials, how-to guides, references, and other resources! 


## 💻 Example Usage

```
pip install llama-index
```

Examples are in the `examples` folder. Indices are in the `indices` folder (see list of indices below).

To build a simple vector store index:
```python
import os
os.environ["OPENAI_API_KEY"] = 'YOUR_OPENAI_API_KEY'

from llama_index import GPTSimpleVectorIndex, SimpleDirectoryReader
documents = SimpleDirectoryReader('data').load_data()
index = GPTSimpleVectorIndex(documents)
```

To save to and load from disk:
```python
# save to disk
index.save_to_disk('index.json')
# load from disk
index = GPTSimpleVectorIndex.load_from_disk('index.json')
```

To query:
```python
index.query("<question_text>?")
```

## 🔧 Dependencies

The main third-party package requirements are `tiktoken`, `openai`, and `langchain`.

All requirements should be contained within the `setup.py` file. To run the package locally without building the wheel, simply run `pip install -r requirements.txt`. 


## 📖 Citation

Reference to cite if you use LlamaIndex in a paper:

```
@software{Liu_LlamaIndex_2022,
author = {Liu, Jerry},
doi = {10.5281/zenodo.1234},
month = {11},
title = {{LlamaIndex}},
url = {https://github.com/jerryjliu/gpt_index},
year = {2022}
}
```
