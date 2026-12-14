# What is RAG?

**RAG** stands for **Retrieval-Augmented Generation**. It is a technique that makes AI answers more accurate and trustworthy by grounding them in your own documents.

## The problem RAG solves

Large language models (LLMs) like GPT or Claude are trained on huge amounts of public text — but they know nothing about your private documents, internal knowledge bases, or anything published after their training cutoff. If you ask them about your company's refund policy, they will make something up.

RAG fixes this by adding a *search* step before the AI generates an answer.

## How RAG works — step by step

```
Your question
    │
    ▼
1. RETRIEVE  ── Search your documents for relevant passages
    │
    ▼
2. AUGMENT   ── Add those passages to the prompt as context
    │
    ▼
3. GENERATE  ── LLM answers using the retrieved context
    │
    ▼
A grounded, accurate answer
```

1. **Retrieve** — Your documents are pre-indexed as vector embeddings (numeric representations of meaning). When a question arrives, the same technique is applied to find the most semantically similar passages in milliseconds.
1. **Augment** — The retrieved passages are inserted into the LLM prompt alongside the original question.
1. **Generate** — The LLM produces an answer that is grounded in real content from your documents, not its training data.

## What Ragie does

[Ragie](https://ragie.ai/) is a managed service that handles steps 1 and 2 for you:

- **Indexing**: you upload documents (PDF, DOCX, web pages, …) and Ragie converts them into searchable vector embeddings.
- **Retrieval**: you send a query and Ragie returns the most relevant passages ("chunks").
- **Optional reranking**: Ragie can re-score results with a cross-encoder model for higher precision.

You are responsible for step 3 — passing the chunks to the LLM of your choice.

## What ragie-php does

`ragie-php` is the PHP client for Ragie's retrieval API. It makes step 1 a single method call:

```php
use Ragie\Client;

$ragie = new Client($_ENV['RAGIE_API_KEY']);

// Find the most relevant passages for the user's question
$result = $ragie->retrieve('What is our refund policy?');

// Pass these chunks to your LLM
foreach ($result->getChunks() as $chunk) {
    echo $chunk->getText() . "\n";
}
```

The library adds practical production concerns on top:

| Feature                | Why it matters                                  |
| ---------------------- | ----------------------------------------------- |
| **Caching**            | Avoid repeat API calls for identical questions  |
| **Retry with backoff** | Survive transient network and rate-limit errors |
| **Batch retrieval**    | Fetch answers for many questions in one go      |
| **Metrics**            | Track query volume and cache hit rate           |
| **Debug mode**         | See exactly what is sent and received           |

## Key terms

| Term              | Plain-language meaning                                           |
| ----------------- | ---------------------------------------------------------------- |
| **Embedding**     | A list of numbers that captures the *meaning* of a piece of text |
| **Vector search** | Finding passages whose meaning is closest to your query          |
| **Chunk**         | A short passage of text extracted from a document                |
| **Reranking**     | A second pass that re-orders results by relevance                |
| **Top-K**         | How many chunks to return (e.g. top 10)                          |

## Next step

Read the [Quickstart](quickstart.md) to make your first retrieval call.
