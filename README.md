# jaz-marketplace

A personal Claude Code plugin marketplace.

## Plugins

| Plugin | Description |
|--------|-------------|
| [go-hexagonal](./go-hexagonal) | Opinionated guide for hexagonal architecture in Go |
| [agentic-practices](./agentic-practices) | Apply engineering practices tailored to optimizing AI comprehension in your code. |

## Installation

Add this marketplace to Claude Code:

```
claude plugins:add-marketplace /path/to/jaz-marketplace
```

Then install individual plugins:

```
claude plugins:install go-hexagonal@jaz-marketplace
claude plugins:install agentic-practices@jaz-marketplace
```
