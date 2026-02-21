# Contributing

## Development Setup

### Prerequisites

- Python 3.12+
- Git

### Clone and Install

```bash
git clone https://github.com/serbanb11/bosch-homecom-hass.git
cd bosch-homecom-hass
pip install -r requirements.test.txt
```

### Running Tests

```bash
# Run all tests with coverage
pytest --cov=custom_components --cov-report=term-missing tests

# Run a specific test file
pytest tests/test_config_flow.py

# Run with verbose output
pytest -v tests/
```

### Using Tox

```bash
# Run all environments
tox

# Tests only
tox -e py312

# Linting only
tox -e lint

# Type checking only
tox -e type
```

## Code Style

### Formatting

- **Line length:** 88 characters
- **Formatter:** Black
- **Import sorting:** isort

```bash
# Check formatting
black --check custom_components tests
isort --check-only --diff custom_components tests

# Auto-format
black custom_components tests
isort custom_components tests
```

### Linting

- **Linter:** Flake8
- Ignored rules: E501, W503, E203, D202, W504

```bash
flake8 custom_components
```

### Type Checking

- **Tool:** mypy
- Target: Python 3.13

```bash
mypy custom_components tests
```

## Code Conventions

### Imports

```python
from __future__ import annotations          # Always first

import logging                              # Standard library
from datetime import timedelta

from homecom_alt import HomeComK40          # Third-party
from homeassistant.core import HomeAssistant

from .const import DOMAIN                   # Local
from .coordinator import BoschComModuleCoordinatorK40
```

### Entity Classes

- Inherit from `CoordinatorEntity` + the platform entity class
- Set `_attr_has_entity_name = True` and `_attr_should_poll = False`
- Use `_attr_translation_key` for entity naming
- Implement `set_attr()` for state extraction from coordinator data
- Implement `_handle_coordinator_update()` with `@callback` decorator
- All control methods: call API → call `async_request_refresh()`

### Type Hints

- Use `from __future__ import annotations` for modern syntax
- Use `str | None` instead of `Optional[str]`
- Type all function signatures

### Logging

```python
_LOGGER = logging.getLogger(__name__)

_LOGGER.debug("Token refreshed for %s", device_id)
_LOGGER.warning("Firmware request timed out")
_LOGGER.error("Coordinator not found for entity %s", entity)
```

## Testing Conventions

### Fixtures

Tests use `pytest-homeassistant-custom-component` for the HA test infrastructure. Key fixtures:

- `auto_enable_custom_integrations` -- Automatically enables custom integrations (autouse)
- `mock_config_flow` -- Provides a mock `BoschHomecomConfigFlow` instance
- `whitelist_pycares_shutdown_thread` -- Avoids test warnings from pycares

### Test Patterns

```python
async def test_example(hass):
    """Test description."""
    # Arrange: set up mocks and test data

    # Act: trigger the code under test

    # Assert: verify results
```

- `asyncio_mode = auto` -- No need for `@pytest.mark.asyncio` decorators
- Mock the `homecom_alt` library classes for unit tests
- Use `hass` fixture from pytest-homeassistant-custom-component

## Project Structure Reference

| Directory | Purpose |
|-----------|---------|
| `custom_components/bosch_homecom/` | Integration source code |
| `tests/` | Test suite |
| `tests/fixtures/` | Test data fixtures |
| `.github/workflows/` | CI/CD pipelines |

## Filing Issues

When reporting bugs:

1. Include your device type (RAC, K30, K40, ICOM, RRC2, WDDW2)
2. Download and attach [[Diagnostics]] data
3. Include relevant log entries (enable debug logging first)
4. Describe what you expected vs. what happened
5. Include your Home Assistant version and integration version
