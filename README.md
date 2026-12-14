# ragie-php

PHP client for the [Ragie AI](https://ragie.ai/) API. Ragie is a managed RAG (Retrieval-Augmented Generation) service: you upload documents, Ragie indexes them, and you query the index to retrieve relevant passages for grounding LLM responses.

**RAG in brief:** Instead of asking an LLM to answer from memory, you first search your document collection for relevant content, then pass those passages to the LLM as context. The LLM generates an answer grounded in real documents — not hallucinations. Ragie handles the indexing and retrieval side of that pipeline.

This library provides two layers:

1. **High-level client** (`src/Client.php`) — Simple methods for the most common operations: retrieve, batch retrieve, async retrieve. Fluent configuration, built-in caching, metrics, and retry logic.
1. **Generated low-level client** (`src/Ragie/Api/`) — Auto-generated from `openapi.json`. Full access to every Ragie REST endpoint. Do not edit this directory manually.

## Install

```bash
composer require ragie/ragie-php
```

Requires PHP 8.1+.

## Quick start

```php
<?php
require_once 'vendor/autoload.php';

use Ragie\Client;

$ragie = new Client($_ENV['RAGIE_API_KEY']);

// Retrieve the most relevant passages for a question
$result = $ragie->retrieve('What is the refund policy?');

foreach ($result->getChunks() as $chunk) {
    echo $chunk->getText() . "\n";
}
```

## Retrieval options

```php
use Ragie\Client;
use Ragie\RetrievalOptions;

$ragie = new Client($_ENV['RAGIE_API_KEY']);

// Fetch top 20 results with reranking enabled
$result = $ragie->retrieve(
    'Explain neural networks',
    RetrievalOptions::create()->withTopK(20)->withRerank()
);

// Set defaults once, apply to every call
$ragie = (new Client($_ENV['RAGIE_API_KEY']))
    ->withDefaultTopK(10)
    ->withDefaultRerank();

$result = $ragie->retrieve('machine learning basics');
```

## Batch and async retrieval

```php
// Process multiple queries in one call
$results = $ragie->retrieveBatch([
    'What is RAG?',
    'Explain vector embeddings',
    'How does reranking work?',
]);

foreach ($results as $i => $result) {
    echo "Query $i: " . count($result->getChunks()) . " chunks\n";
}

// Fire off concurrent retrievals as promises
$promises = $ragie->retrieveAsync([
    'first question',
    'second question',
]);
$settled = \GuzzleHttp\Promise\Utils::settle($promises)->wait();
```

## Caching

Avoid duplicate API calls for identical queries:

```php
use Ragie\Client;
use Ragie\Cache\ArrayQueryCache;

$ragie = (new Client($_ENV['RAGIE_API_KEY']))
    ->withCache(new ArrayQueryCache(), ttlSeconds: 300);

// First call hits the API; second call returns the cached result
$result1 = $ragie->retrieve('What is RAG?');
$result2 = $ragie->retrieve('What is RAG?'); // served from cache
```

Any `QueryCacheInterface` implementation works — including PSR-16 adapters.

## Retry policy

```php
use Ragie\Client;
use Ragie\Retry\RetryPolicy;

$ragie = (new Client($_ENV['RAGIE_API_KEY']))
    ->withRetryPolicy(RetryPolicy::exponential(maxAttempts: 3, baseDelayMs: 500));
```

The client retries on 429 (rate limit) and 5xx responses. The retry policy surfaces the final exception so orchestrators like ParaGra can trigger their own fallback logic.

## Structured logging

```php
use Ragie\Client;

// Pass any PSR-3 logger
$ragie = (new Client($_ENV['RAGIE_API_KEY']))
    ->withLogger($myPsr3Logger);
```

## Metrics and cost tracking

```php
$ragie = (new Client($_ENV['RAGIE_API_KEY']))
    ->withMetrics();

$result = $ragie->retrieve('...');

$metrics = $ragie->getMetricsCollector()->getSummary();
echo "Total queries: {$metrics['total_queries']}\n";
echo "Cache hit rate: {$metrics['cache_hit_rate']}\n";
```

## Document management

Access the full Ragie REST API through the generated client:

```php
$documentsApi = $ragie->getDocumentsApi();

// Upload a document
$documentsApi->createDocument([...]);

// List all documents
$documents = $documentsApi->listDocuments();
```

## Debug mode

```php
$ragie = (new Client($_ENV['RAGIE_API_KEY']))->enableDebug();
```

Logs all HTTP requests and responses.

## Architecture

```
src/
├── Client.php              # High-level convenience client
├── RetrievalOptions.php    # Fluent options builder for retrieve()
├── RetrievalResult.php     # Typed result object with getChunks()
├── Cache/                  # QueryCacheInterface + ArrayQueryCache
├── Retry/                  # RetryPolicy with exponential backoff
├── Metrics/                # MetricsCollector + CostTracker
├── Logging/                # StructuredLogger (PSR-3 adapter)
├── Validation/             # InputSanitizer (query length, whitespace)
├── Exception/              # InvalidQueryException and friends
└── Ragie/Api/              # AUTO-GENERATED — do not edit manually
    ├── Api/DocumentsApi.php
    ├── Api/RetrievalsApi.php
    └── Api/ResponsesApi.php
```

The generated layer is rebuilt from `openapi.json` via `./build_generatapi.sh`. Never edit files under `src/Ragie/Api/` by hand — they will be overwritten.

## Regenerating the generated client

When the Ragie OpenAPI spec changes:

```bash
# Update openapi.json, then:
./build_generatapi.sh
```

## Testing

```bash
./test.sh          # lint + PHPStan + Psalm + PHPUnit (recommended)
composer test      # tests only
composer lint      # fix code style
composer stan      # PHPStan
composer psalm     # Psalm
composer qa        # all checks
```

Set `RAGIE_API_KEY` in your environment before running integration tests against the live API.

## Documentation

Markdown sources live in `src-docs/`. Build the static site locally:

```bash
uvx zensical build --clean    # regenerate docs/
uvx zensical serve            # live preview at localhost
```

## Pair with ParaGra for full orchestration

`ragie-php` handles Ragie API access. For multi-provider orchestration, automatic fallback between Ragie/Gemini/AskYoda, and combined retrieval+generation in one call, see [`vexy/paragra-php`](../paragra-php).

## Requirements

- PHP 8.1+ (tested through PHP 8.5)
- Composer

## License

MIT
