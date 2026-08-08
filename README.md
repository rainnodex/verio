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
