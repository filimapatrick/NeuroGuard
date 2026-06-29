# Contributing to NeuroGuard

Thank you for choosing to contribute to NeuroGuard! We welcome contributions from developers, researchers, neuroscientists, and data stewards alike.

---

## Code of Conduct
By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## How to Contribute

### 1. Reporting Bugs
- Search existing issues to ensure the bug hasn't been reported.
- Create a new issue including details on your environment, operating system, package versions, and a minimal reproducible example.

### 2. Suggesting Enhancements
- Open an issue describing the proposed feature, why it is needed, and any alternative implementations.

### 3. Pull Requests (PRs)
- Fork the repository.
- Create a feature branch off `main` (e.g., `feature/validation-edge-case`).
- Ensure all tests pass.
- Write clear, concise commit messages.
- Submit a Pull Request with a detailed description of the changes and link to any relevant issues.

---

## Development Setup

### Installation
Clone the repository and install developer dependencies:
```bash
git clone https://github.com/yourusername/NeuroGuard.git
cd NeuroGuard
pip install -e .[dev]
```

### Running Tests
Run our test suite using `pytest`:
```bash
pytest tests/
```

### Formatting Code
We use `ruff` to format and lint our code. Run it before submitting a PR:
```bash
ruff format .
ruff check .
```
