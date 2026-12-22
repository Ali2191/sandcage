# Contributing to Sandcage

Bug reports and small pull requests are welcome. For a larger change, open an issue first so we can agree on it.

## Set up

```sh
git clone https://github.com/Ali2191/sandcage.git
cd sandcage
uv sync --locked
(cd frontend && npm ci)
make sandbox-image
```

## Before you open a pull request

```sh
make check          # lint, strict types, unit tests, contract check
make panel-check    # if you touched frontend/
make test-docker    # if you touched the sandbox or the Docker proxy
```

A change to the gate, the rulebook or the sandbox needs a test that shows the bad action being refused.

Keep each pull request to one change, and say in plain words what it does and how you tested it. Never commit real keys, tokens or personal data, including in test files.

Found a way past the gate? Do not open an issue. See [SECURITY.md](SECURITY.md).
