## Featured Projects

### Java Nuts — Coffee Data Engineering Platform

[![Standalone example tests](https://github.com/javan-pohl/java-nuts-showcase/actions/workflows/example-tests.yml/badge.svg?branch=main)](https://github.com/javan-pohl/java-nuts-showcase/actions/workflows/example-tests.yml)

[Engineering showcase — architecture, case studies, benchmarks and source code](https://github.com/javan-pohl/java-nuts-showcase)

An end-to-end data engineering platform for discovering, extracting, structuring, and cataloging coffee products across thousands of heterogeneous e-commerce websites.

- Architected an end-to-end data engineering platform using Python, PostgreSQL, NestJS and Next.js, integrating generalized web scraping, ETL pipelines, REST APIs and relational data modeling. Successfully processed over **3,500 websites** and extracted over **32,000 products across 2,000+ websites** without requiring site-specific scrapers.

- Engineered adaptive fetch strategies, Playwright-based browser automation, HTML parsing, and multi-signal product detection across heterogeneous e-commerce platforms. Developed algorithms for identifying relevant page content and removing navigation, unrelated product listings, and other extraneous elements. Achieved an observed **79% reduction in median webpage processing time**.

- Conducted extensive CPU profiling, root cause analysis, and benchmarking across Python processes, browser workloads, and virtualized infrastructure. Optimized extraction algorithms and eliminated redundant computational work, achieving a **74% observed reduction in scraper CPU utilization**.

- Optimized automated product image identification and historical data backfill workflows using persistent Python workers, shared caching, and parallel processing, **reducing execution time from 11 minutes to 13 seconds in 100-product pilots**.

- Engineered multi-stage entity resolution algorithms combining hierarchical geographic matching, multi-attribute identity scoring, and LLM-assisted disambiguation. Resolved geographic origins against a reference dataset containing **2.57 million locations and 5.27 million place names**.

- Architected asynchronous LLM extraction and research pipelines incorporating structured data extraction, context engineering, prompt caching, token-cost monitoring, and the OpenAI Batch API with **50% lower per-token pricing**.

- Developed automated regression testing methodologies using real-world e-commerce websites. Designed validation frameworks to evaluate extraction accuracy, protect primary product content, and detect regressions across heterogeneous website structures.

- Designed agent-assisted development workflows incorporating agent harness configuration, **multi-agent orchestration**, subagent delegation, spec-driven development, human-in-the-loop review, and automated regression testing.

Technologies: Python, TypeScript, Playwright, Chromium, Beautiful Soup, PostgreSQL, NestJS, Next.js, OpenAI API, Langfuse, pytest, Jest, Linux, QEMU/KVM.

### Que Dicho — Language Technology & NLP

[![Standalone example tests](https://github.com/javan-pohl/que-dicho-showcase/actions/workflows/example-tests.yml/badge.svg?branch=main)](https://github.com/javan-pohl/que-dicho-showcase/actions/workflows/example-tests.yml)

[Engineering showcase — architecture, case studies, benchmarks and source code](https://github.com/javan-pohl/que-dicho-showcase)

Que Dicho is a language-learning application that allows users to save personalized, AI-generated audio recordings of their translated phrases.

Perhaps the most technically ambitious aspect of Que Dicho is its ability to connect words encountered in conversational phrases to their original dictionary entries—even when irregular conjugations, grammatical transformations, and contextual ambiguity make conventional dictionary lookups ineffective.

- Architected a multi-stage natural language processing system integrating morphological analysis, lemmatization, dictionary-backed candidate retrieval, and LLM-assisted contextual disambiguation to resolve words and their meanings in context.

- Designed and optimized an indexed lexical database supporting **3.42 million indexed word-form rows and 110,188 canonical dictionary entries**, achieving **0.46 ms p95 indexed accent-insensitive word-form lookup latency** in local PostgreSQL benchmarks.

- Developed ETL pipelines integrating multilingual dictionary datasets and generating approximately **1.63 million fused-clitic surface forms across more than 12,000 verb headwords** in a documented historical build.

- Developed custom linguistic algorithms to resolve irregular conjugations, ambiguous homographs, pronominal verbs, and compound clitic constructions, supported by an extensive regression suite with **584 passing tests**.

Technologies: TypeScript, Node.js, Express, React, PostgreSQL, Prisma, Stanza, OpenAI API, whisper.cpp, FFmpeg, Vitest, Playwright.
