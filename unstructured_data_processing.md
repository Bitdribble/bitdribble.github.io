---
layout: page
mathjax: true
title: Unstructured Data Processing
---
Notes on processing large sets of unstructured documents: parsing, extraction, and LLM pipelines over PDFs, emails, transcripts, and similar corpora.

#### DocETL
* [DocETL](https://docetl.org), [github](https://github.com/ucbepic/docetl), [docs](https://ucbepic.github.io/docetl/)
  * Declarative system for LLM-powered processing of large document collections. Users compose operators in natural language; DocETL rewrites and evaluates the pipeline.
  * S. Shankar, T. Chambers, T. Shah, A. G. Parameswaran, E. Wu: [DocETL: Agentic Query Rewriting and Evaluation for Complex Document Processing](https://www.vldb.org/pvldb/vol18/p3035-shankar.pdf) (VLDB 2025)
  * L. Wei, S. Shankar, S. Zeighami, Y. Chung, F. Ozcan, A. G. Parameswaran: [Multi-Objective Agentic Rewrites for Unstructured Data Processing](https://arxiv.org/abs/2512.02289) (VLDB 2026), [PDF](https://www.vldb.org/pvldb/vol19/p3062-shankar.pdf)
    * Introduces MOAR, DocETL's optimizer for accuracy and cost together. Rewrite directives decompose operators or data; a global search explores rewrites over whole pipelines.
    * [MOAR optimizer docs](https://ucbepic.github.io/docetl/optimization/moar/)
  * S. Shankar et al: [Steering Semantic Data Processing With DocWrangler](https://arxiv.org/abs/2504.14764) (UIST 2025), [PDF](https://people.eecs.berkeley.edu/~bjoern/papers/shankar-docwrangler-uist2025.pdf)
    * Mixed-initiative IDE for inspecting documents, refining prompts, and decomposing operations. [Playground](https://docetl.org/playground)
  * Data People Research Blog: [Reimagining LLM-Powered Unstructured Data Analysis with DocETL](https://data-people-group.github.io/blogs/2024/09/24/docetl/) (2024)

#### Related systems
* LOTUS
  * [github](https://github.com/lotus-data/lotus), [docs](https://lotus-ai.readthedocs.io/)
  * L. Patel et al: [Semantic Operators and Their Optimization: Enabling LLM-Based Data Processing with Accuracy Guarantees in LOTUS](https://www.vldb.org/pvldb/vol18/p4171-patel.pdf) (VLDB 2025), [arXiv](https://arxiv.org/abs/2407.11418)
* Palimpzest
  * [github](https://github.com/mitdbg/palimpzest), [docs](https://palimpzest.org/)
  * C. Liu et al: [Palimpzest: Optimizing AI-Powered Analytics with Declarative Query Processing](https://www.vldb.org/cidrdb/papers/2025/p12-liu.pdf) (CIDR 2025), [arXiv](https://arxiv.org/abs/2405.14696)

#### Document parsing
* [Unstructured](https://www.unstructured.io/), [github](https://github.com/Unstructured-IO/unstructured)
  * [How Unstructured Unlocked 100k+ Pages of IRS Manuals](https://medium.com/@unstructured-io/leveraging-enterprise-specific-data-with-llms-how-unstructured-unlocked-100k-pages-of-irs-manuals-33e16308c1e3) (2023)
* [Docling](https://docling-project.github.io/docling), [github](https://github.com/docling-project/docling)
* [Marker](https://github.com/datalab-to/marker)
* [MinerU](https://opendatalab.github.io/MinerU/), [github](https://github.com/opendatalab/MinerU)
* [LlamaParse](https://www.llamaindex.ai/llamaparse)
* See also [OCR](/ocr) for text extraction, table extraction, and converting unstructured data into JSON.

#### Posts
* [Building an AI Knowledge Base](/machine_learning/artificial_intelligence/rag/llm/2026/04/16/building-an-ai-knowledge-base/) — ingestion, parsing, and chunking as the front of a RAG pipeline
* [Vector Database Examples](/machine_learning/2023/08/13/vector-database-examples/) — loading PDFs with Unstructured into Weaviate

#### Other
* [AI Agents](/artificial_intelligence/agents)
* [Artificial Intelligence](/artificial_intelligence)
* [Cloud Data Platform](/cloud_data_platform)
  * [Extract, Transform, Load](/cloud_data_platform/extract_transform_load)
* [Document Classification](/document_classification)
* [Language Models](/language_models)
* [OCR](/ocr)
* [The AI Retrieval Stack](/artificial_intelligence/retrieval_stack)
