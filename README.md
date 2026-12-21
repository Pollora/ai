# Pollora AI

<p>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Pollora/ai" alt="License"></a>
</p>

One Laravel entry point for the Pollora AI stack. Install it in a Pollora project and every AI library you add — agents, AI visibility, content abilities, MCP — runs on Laravel's router, queue, cache and Eloquent, with one configuration file and one shared model gateway.

> **Status: in design.** Nothing is released yet. Follow the [milestones](https://github.com/Pollora/ai/milestones).

> Part of [Pollora](https://pollora.dev), the Laravel framework for WordPress. The libraries stay usable without Laravel, in a plain WordPress or Bedrock site; this package is what they gain in a Pollora project.

## What it integrates

Each part turns on only when its library is installed.

| Library | What this package adds in a Pollora project |
| --- | --- |
| `laravel/ai` | One `ModelGateway` bound in the container, shared by every Pollora AI package, with provider failover |
| [`pollora/adi`](https://github.com/Pollora/adi) | Agents on the Laravel queue, Eloquent persistence, attribute discovery, `pollora:adi:*` commands |
| [`pollora/ai-visibility-core`](https://github.com/Pollora/ai-visibility-core) | `/llms.txt` and Markdown twins served by the Laravel router, regenerated on the queue |
| [`pollora/content-abilities`](https://github.com/Pollora/content-abilities) | Content abilities enabled and tuned in code |
| [`pollora/oauth-server`](https://github.com/Pollora/oauth-server) | An MCP server on `laravel/mcp`, protected by OAuth 2.1, without the WordPress MCP Adapter |

The shared gateway is the point: budgets, model routing and the journal apply to everything that calls a model on the site, not only to agents.

## Configuration (planned)

```php
// config/pollora/ai.php
return [
    'gateway' => [
        'tiers' => [
            'small' => ['…'],
            'standard' => ['…'],
            'expert' => ['…'],
        ],
    ],
    'adi' => [
        'enabled' => true,
    ],
    'visibility' => [
        'enabled' => true,
    ],
];
```

## Contributing

This repository follows the [Pollora harness](https://github.com/Pollora/harness) (profile `integration`). Before opening a pull request:

```bash
composer install
composer qa:fast
```

Agents working in this repository read [AGENTS.md](AGENTS.md).

## License

MIT. See [LICENSE](LICENSE).
