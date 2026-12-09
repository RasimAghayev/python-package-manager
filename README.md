# python-package-manager

A Python package manager utility for managing dependencies, virtual environments, and package distribution.

## Features

- Dependency resolution and management
- Virtual environment handling
- Package publishing utilities
- Cross-platform compatibility

## Installation

```bash
pip install -r requirements.txt
```

Or install in development mode:

```bash
pip install -e .
```

## Usage

```python
from package_manager import PackageManager

pm = PackageManager()
pm.install("requests")
pm.list_installed()
```

## Development

### Prerequisites

- Python 3.11+
- pip
- pytest (for testing)

### Setup

```bash
git clone https://github.com/RasimAghayev/python-package-manager.git
cd python-package-manager
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install -e .
```

### Running Tests

```bash
pytest
```

### Linting

```bash
flake8 .
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.