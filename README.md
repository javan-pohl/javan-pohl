## Featured Projects

### Java Nuts — Coffee Data Engineering Platform

An end-to-end data engineering platform for discovering, extracting, structuring, and cataloging coffee products across thousands of heterogeneous e-commerce websites.

- **Data Pipeline Architecture:** Architected a full-stack platform integrating automated website discovery, web scraping, ETL pipelines, relational data modeling, REST APIs, and a consumer-facing web application. Extracted over 32,000 products across 3,400+ websites without requiring site-specific scrapers.

- **Web Scraping & Intelligent Content Extraction:** Engineered adaptive fetch strategies, Playwright-based browser automation, HTML parsing, and multi-signal product detection across heterogeneous e-commerce platforms. Developed algorithms for identifying relevant page content and removing navigation, unrelated product listings, and other extraneous elements. Achieved an observed 79% reduction in median webpage processing time.

- **Performance Engineering:** Conducted extensive CPU profiling, root cause analysis, and benchmarking across Python processes, browser workloads, and virtualized infrastructure. Optimized extraction algorithms and eliminated redundant computational work, achieving an observed 74% reduction in scraper CPU utilization.

- **Image Identification & Batch Processing:** Optimized automated product image identification and historical data backfill workflows using persistent Python workers, shared caching, and parallel processing. Reduced execution time from approximately 11 minutes to 13 seconds in 100-product pilot runs.

- **Entity Resolution:** Engineered multi-stage entity resolution algorithms combining hierarchical geographic matching, multi-attribute identity scoring, and LLM-assisted disambiguation. Resolved geographic origins against a reference dataset containing 2.57 million locations and 5.27 million place names.

- **AI & LLM Integration:** Architected asynchronous LLM extraction and research pipelines incorporating structured data extraction, context engineering, prompt caching, token-cost monitoring, and the OpenAI Batch API, which offers 50% lower per-token pricing.

- **Software Testing & Validation:** Developed automated regression testing methodologies using real-world e-commerce websites. Designed validation frameworks to evaluate extraction accuracy, protect primary product content, and detect regressions across heterogeneous website structures.

- **Agentic Software Development:** Designed agent-assisted development workflows incorporating agent harness configuration, multi-agent orchestration, subagent delegation, spec-driven development, human-in-the-loop review, and automated regression testing.

**Technologies:** Python, TypeScript, Playwright, Chromium, Beautiful Soup, PostgreSQL, NestJS, Next.js, OpenAI API, Langfuse, pytest, Jest, Linux, QEMU/KVM

### Que Dicho — Language Technology & NLP

Que Dicho is a language-learning application that allows users to save personalized, AI-generated audio recordings of their translated phrases.

Perhaps the most technically ambitious aspect of Que Dicho is its ability to identify the original dictionary form of virtually any word encountered in a conversational phrase—even when irregular conjugations, grammatical transformations, and contextual ambiguity make conventional dictionary lookups ineffective.

- **NLP Architecture:** Architected a multi-stage natural language processing system integrating morphological analysis, lemmatization, dictionary-backed candidate retrieval, and LLM-assisted contextual disambiguation to resolve words and their meanings in context.

- **Lexical Database Engineering:** Designed and optimized an indexed lexical database supporting over 3 million linguistic word forms and 110,000 canonical dictionary entries, achieving sub-millisecond p95 indexed lookup latency.

- **High-Throughput Data Integration:** Developed ETL pipelines for integrating multilingual dictionary datasets, importing over 671,000 dictionary records in 40 seconds and merging more than 254,000 English definitions.

- **Linguistic Algorithm Development:** Developed custom algorithms to resolve ambiguous word senses, irregular conjugations, pronominal verbs, and compound clitic constructions, combining deterministic linguistic rules with LLM-assisted contextual analysis.
