# fluent-python
A repository to try out the code in the book Fluent Python

## Prerequisites

- [mise](https://mise.jdx.dev) — manages Python and uv versions
- [uv](https://docs.astral.sh/uv) — installed automatically by mise

## Setup (one-time)

```bash
mise install
uv sync
```

## Running scripts

```bash
mise run python -- <path-to-script>
```

## Adding dependencies

```bash
uv add <package>
```
