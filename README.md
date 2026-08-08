# verio

Verifiable distribution and synchronization layer for Web3 artifacts.

## Description

`verio` is a Python library that implements a verifiable distribution and synchronization layer for Web3/blockchain artifacts.

**Initial use case**: Blockchain snapshot synchronization (Ethereum, Polygon).

## Principles

- **Maximum predictability** before building
- **Small and stable Core** (doesn't know unnecessary details)
- **Security and verifiability** (verify independently)
- **Lightweight** (avoid premature complexity)
- **Low cost** (minimal infrastructure)
- **Incremental evolution** (expand without rewriting)
- **Automation** (CI/CD, tests, release)
- **Technological independence** (no vendor lock-in)

## Installation

```bash
# Clone repository
git clone https://github.com/rainnodex/verio.git
cd verio

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# or
.venv\Scripts\activate  # Windows

# Install dependencies
pip install -e ".[dev]"
```

## Usage

```bash
# Check version
verio --version

# Check help
verio --help

# (Future) Sync snapshot
# verio sync --source ethereum --block 18000000
```

## Structure
verio/
├── .github/ (CI/CD, CODEOWNERS, dependabot)
├── configs/ (configurations)
├── docs/ (technical documentation)
├── manifests/ (JSON schemas)
├── src/project/ (main code)
│ ├── core/ (Core: models, manifest, hash, signature, policy, sync, storage, dag, exceptions)
│ ├── adapters/ (adapters: local, HTTP, Web3)
│ ├── automation/ (automation: build, verify)
│ └── modules/ (optional modules)
├── tests/ (tests: unit, integration, security, fixtures)
├── scripts/ (scripts: build, verify_release)
├── .env.example (environment variables template)
├── .gitignore (ignore files)
├── 00_GUIA_COMPLETO.md (complete project guide)
├── pyproject.toml (dependencies, build system)
├── README.md (this file)
├── SECURITY.md (security policy)
└── LICENSE (MIT license)


### Security

- ✅ **Secret Scanning** (GitHub)
- ✅ **Push Protection** (GitHub)
- ✅ **Dependabot** (automatic updates)
- ✅ **CodeQL** (code analysis)
- ✅ **Branch protection** (main protected, PR required, CI required)

**Never** store credentials or sensitive data in code (keys, tokens, passwords). Use `.env.example` (template) and `.gitignore` (ignores real `.env`).

### Contributing

1. Fork the repository
2. Create a branch (`git checkout -b feature/my-feature`)
3. Commit changes (`git commit -m 'Add my feature'`)
4. Push to branch (`git push origin feature/my-feature`)
5. Open a Pull Request

### Testing

```bash
# Run tests
pytest

# Run tests with coverage
pytest --cov=src/project

# Run type check
mypy src/project

# Run lint
ruff check src/project
black --check src/project
```

### License

MIT. See `LICENSE` for details.

### Contact

- **Author**: Rain
- **GitHub**: https://github.com/rainnodex/verio
