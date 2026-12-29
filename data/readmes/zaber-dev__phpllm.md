<p align="center">
  <a href="https://phpllm.zaber.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp">
      <img src="assets/banner-light.webp" alt="PHP-LLM: run open AI models inside PHP, even on shared hosting" width="820">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/zaber-dev/phpllm/actions/workflows/ci.yml"><img src="https://github.com/zaber-dev/phpllm/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
  <a href="https://packagist.org/packages/zaber-dev/phpllm"><img src="https://img.shields.io/packagist/v/zaber-dev/phpllm" alt="Latest version"></a>
  <a href="composer.json"><img src="https://img.shields.io/badge/PHP-8.1%20to%208.5-777bb4" alt="PHP 8.1 to 8.5"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://phpllm.zaber.dev">Website</a> ·
  <a href="docs/GETTING_STARTED.md">Getting started</a> ·
  <a href="docs/GUIDE.md">Guide</a> ·
  <a href="docs/SHARED_HOSTING_GUIDE.md">Shared hosting</a> ·
  <a href="docs/HTTP_API.md">HTTP API</a> ·
  <a href="examples">Examples</a>
</p>

PHP-LLM runs open AI models such as Qwen, Llama and Gemma inside your PHP application. The model works on your own server: no API key, no cost per request, and no text that leaves your machine. You need PHP and Composer, not Python, Docker or root access.

```bash
composer require zaber-dev/phpllm
vendor/bin/phpllm engine:install
```

```php
use PhpLlm\LLM;

$llm = LLM::pull('qwen2.5:0.5b');        // downloads the model the first time

echo $llm->generate('Explain Composer in one sentence.');
```

## What you can do

**Stream answers** as they are written:

```php
foreach ($llm->stream('Tell me about Dhaka.') as $piece) {
    echo $piece;
    flush();
}
```

**Get objects instead of text.** The engine can only produce JSON that fits your class:

```php
final class Contact
{
    public function __construct(
        public readonly string $name,
        public readonly ?string $phone,
    ) {
    }
}

$contact = $llm->json('Call Sara on 01711-000000 tomorrow.', Contact::class, ['temperature' => 0]);
echo $contact->name;   // Sara
```

**Let the model call your functions:**

```php
$chat = $llm->conversation('You are a shop assistant. Use the tools to answer.')
    ->tool('stock', 'Units in stock for a product', fn (string $product): int => $shop->stock($product));

echo $chat->send('Do you have blue mugs?');
```

**Search by meaning** with embeddings:

```php
[$a, $b] = LLM::pull('all-minilm')->embed(['How do I return an item?', 'Refunds within 30 days']);
```

**Use it from any language.** `vendor/bin/phpllm serve` starts an HTTP API that works with Ollama and OpenAI clients:

```bash
curl http://127.0.0.1:11434/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model": "qwen2.5:0.5b", "messages": [{"role": "user", "content": "Hello!"}]}'
```

There is more in the [guide](docs/GUIDE.md): pictures, reasoning models, background jobs, and use in [Laravel, Symfony and WordPress](docs/FRAMEWORKS.md).

## Why PHP-LLM

- **Any GGUF model.** Name one from [ollama.com](https://ollama.com/library), any repository on [Hugging Face](https://huggingface.co/models?library=gguf), a URL or a file. There is no list of allowed models.
- **No built-in limits.** Answers, context and threads are not capped. The context size follows the model and the memory of your server, and you can set all of them.
- **Fast.** The work is done by [llama.cpp](https://github.com/ggml-org/llama.cpp), which PHP-LLM installs, starts, shares between requests and stops when it is idle. PHP itself needs about 2 MB.
- **Self-contained.** No Composer dependencies. The Linux engine is one static file that runs on any distribution.
- **Runs on shared hosting,** including CloudLinux accounts where PHP may not start programs. [Here is how.](docs/SHARED_HOSTING_GUIDE.md)
- **Works without the engine too.** A second engine written in PHP runs small models anywhere PHP runs. It is slow, and meant for tiny models, tests and learning.

## How fast is it?

Tokens per second. One token is about three quarters of an English word.

| Model | Download | Shared hosting, 2 threads | Laptop from 2017, 4 threads |
| :--- | ---: | ---: | ---: |
| `smollm2:360m` | 258 MB | – | 59 |
| `qwen2.5:0.5b` | 468 MB | 38 | 45 |
| `qwen3:0.6b` | 499 MB | 42 | – |
| `llama3.2:1b` | 770 MB | 29 | 26 |
| `qwen2.5-coder:1.5b` | 1.0 GB | 22 | 21 |
| `gemma-4:2b` | 3.2 GB | – | 11 |

A web page on that shared hosting account answered a short question in 0.3 seconds. [How this was measured](docs/BENCHMARKS.md), or run `vendor/bin/phpllm bench <model>` yourself.

Small models are good at classifying, extracting, rewriting, summarising and answering from text you give them. They know less than the large models behind paid services and make mistakes, so check what matters.

## Requirements

- 64-bit PHP 8.1 or newer with `json` and `mbstring`
- `curl` to download models, `pdo_sqlite` for the job queue (both optional)
- Linux (x64, ARM), macOS on Apple silicon, or Windows (x64, ARM)
- About 1 GB of free memory for the smallest chat models, more for larger ones

Run `vendor/bin/phpllm doctor` to check a server.

## Documentation

| | |
| :--- | :--- |
| [Getting started](docs/GETTING_STARTED.md) | Install, first answer, first web page |
| [Guide](docs/GUIDE.md) | Chat, streaming, JSON, tools, embeddings, pictures, jobs |
| [Learn](LEARN.md) | Tutorial: build a small version of this package yourself, in eight steps |
| [Choosing a model](docs/MODEL_GUIDE.md) | What fits your server, and where to find more |
| [Shared hosting](docs/SHARED_HOSTING_GUIDE.md) | cPanel, hPanel, DirectAdmin and CloudLinux |
| [Frameworks](docs/FRAMEWORKS.md) | Laravel, Symfony, WordPress |
| [Command line](docs/CLI.md) | Every command and option |
| [HTTP API](docs/HTTP_API.md) | Ollama and OpenAI compatible endpoints |
| [Configuration](docs/CONFIGURATION.md) | Environment variables |
| [PHP API reference](docs/API_REFERENCE.md) | Classes, methods and options |
| [Architecture](docs/ARCHITECTURE.md) | How it works inside |
| [Benchmarks](docs/BENCHMARKS.md) | Measurements and method |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | When something does not work |
| [Upgrading](docs/UPGRADING.md) | From 0.5 to 0.6 |

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to set things up; `composer check` runs everything CI runs. Please report security problems [privately](SECURITY.md).

## License

PHP-LLM is released under the [MIT license](LICENSE). The engine it installs is [llama.cpp](https://github.com/ggml-org/llama.cpp), also MIT. Models have licenses of their own; read them before you use one commercially.
