# ragie-php Documentation

`ragie-php` is a PHP SDK for the [Ragie](https://ragie.ai/) retrieval API. Ragie is a managed RAG (Retrieval-Augmented Generation) service: you upload documents, Ragie indexes them, and you query the index to get the most relevant passages for grounding LLM responses. This library handles all the HTTP plumbing, with built-in caching, retries, and typed models.

New to RAG? Start with [What is RAG?](getting-started/what-is-rag.md) for a plain-language explanation.

- **Language**: PHP 8.1+
- **Focus**: Retrieval only. LLM orchestration lives in `paragra-php`.
- **Install**: `composer require ragie/ragie-php`

## Why this library exists

- Keep Ragie access lightweight and dependency-free.
- Provide ergonomic helpers (batching, caching, debugging) without hiding the underlying API.
- Offer a reproducible workflow: tests + docs + SDK regen all run from a clean checkout.

## What lives where

| Layer         | Repository     | Responsibilities                                           |
| ------------- | -------------- | ---------------------------------------------------------- |
| SDK           | `ragie-php`    | HTTP client, auth, retries, caching, typed models          |
| Orchestration | `paragra-php`  | Provider pools, fallback plans, embeddings/vector adapters |
| Demo app      | `ask.vexy.art` | Reference web app + smoke-test target                      |

Keep these layers decoupled—`ragie-php` must compile and test without ParaGra present.

## Documentation structure

- [Getting Started](getting-started/installation.md) covers installation and the first query.
- [Architecture](architecture/overview.md) explains the client layout and extension points.
- [Guides](guides/cookbook.md) provide production-ready snippets.
- [How-To](how-to/configuration.md) documents testing, configuration, and debugging.
- [Reference](reference/cli.md) lists utility scripts, docs tooling, and release steps.

Use the left navigation or search (⌘K / Ctrl+K) to jump around.
