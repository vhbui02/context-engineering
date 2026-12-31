# context-engineering

Auto fetch 3rd-party tool docs in parallel and pack them into clean LLM-feedable Markdown via [Repomix](https://repomix.com/).

```sh
$ git clone --depth=1 https://github.com/vhbui02/context-engineering.git
```

## Prerequisites

System packages & Node.js (`npm`, used to auto-install `repomix` globally if missing):

```sh
$ sudo apt install -y git rsync python3 python3-venv
```

Populate local `vars.yml` (proxy settings if needed):

```sh
$ cp host_vars/localhost/vars.yml.example host_vars/localhost/vars.yml
```

Set up Python environment and Ansible tools:

```sh
$ python -m venv .venv
$ .venv/bin/pip install ansible-dev-tools
```

Install Ansible collection dependencies:

```sh
$ .venv/bin/ansible-galaxy collection install -r requirements.yml
```

## Configuration

- `config.yml` — Declarative repository catalog keyed by unique repository ID, with top-level `defaults`, optional `versions` or `version_source`, strictly declarative `sources` (`src`, `dest`, `extensions`, `includes`, `excludes`), and optional per-repo `repomix` overrides.
- `config.schema.json` — JSON Schema (Draft 2020-12) providing VS Code autocomplete/linting and fail-fast pre-run validation in `extractor.yml`.
- `repomix.config.json` — Shared Repomix defaults (`markdown` style, `parsableStyle`, `truncateBase64`, security check disabled for public docs).
- `ansible.cfg` — Controls parallel concurrency via `forks` (default: `8`).

## Usage

Extract documentation for all configured repositories (runs in parallel):

```sh
$ .venv/bin/ansible-playbook extractor.yml
```

Extract documentation for specific repositories by ID:

```sh
$ .venv/bin/ansible-playbook extractor.yml --tags axios
$ .venv/bin/ansible-playbook extractor.yml --tags axios,pydantic
```

Extract all versions or a specific pinned version of a multi-version repository:

```sh
$ .venv/bin/ansible-playbook extractor.yml --tags fish
$ .venv/bin/ansible-playbook extractor.yml --tags fish-3.3.1
```

Override parallel concurrency if needed:

```sh
$ .venv/bin/ansible-playbook extractor.yml -f 4
```

Verify playbooks and tasks with `ansible-lint`:

```sh
$ .venv/bin/ansible-lint
```

## Output

Generated documentation files are stored in `build/` as single Repomix-packed Markdown files named `build/<YYYY-MM-DD>-<repo_id>-<version>.md`. Temporary clone and staging directories are cleaned up automatically.
