# Ataraxia CI Action

Run your [Ataraxia](https://getataraxia.io) tests directly from your GitHub Actions pipeline.

## Usage

```yaml
name: Tests
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: ataraxia-lab/ci-action@v1
        with:
          api-key: ${{ secrets.ATARAXIA_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `api-key` | Yes | — | Your Ataraxia API key (starts with `atx_`) |
| `base-url` | No | `https://backend.getataraxia.io` | Ataraxia API base URL |
| `poll-interval` | No | `10` | Seconds between status checks |
| `timeout` | No | `3600` | Max seconds to wait for completion |

## Outputs

| Output | Description |
|--------|-------------|
| `test-run-id` | The test run ID |
| `status` | Final status: `passed`, `failed`, `cancelled`, or `timeout` |
| `summary` | JSON summary with `total`, `passed`, `failed`, `skipped` counts |

## How it works

1. Triggers a test run via the Ataraxia API
2. Polls for completion every `poll-interval` seconds
3. Reports results — the step passes if all tests pass, fails otherwise
4. On failure, prints the names and error messages of each failed flow

## License

MIT
