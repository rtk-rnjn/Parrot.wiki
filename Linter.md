# Linter

Parrot Bot's Linter feature provides you with various linting tools to help you maintain clean and consistent code in your Discord server.

## What is Linter?

Linter is a collection of linting tools that enable you to check your code for potential issues and enforce coding standards.

## Commands

- **bandit** `bandit <code>`
  - Run `bandit` linting tool on the provided code.

- **flake8** `flake8 <code>`
  - Run `flake8` linting tool on the provided code.

- **lintcode** `lintcode`
  - Main command for linting your code.

- **lintcode autopep8** `lintcode autopep8 <code>`
  - Format code using `autopep8`.

- **lintcode bandit** `lintcode bandit <flags>`
  - Lint code using `bandit` with specific flags.

- **lintcode black** `lintcode black <code>`
  - Format code using `black`.

- **lintcode black_isort** `lintcode black_isort <code>`
  - Format code using `black` and `isort`.

- **lintcode flake8** `lintcode flake8 <flags>`
  - Lint code using `flake8` with specific flags.

- **lintcode isort** `lintcode isort <code>`
  - Format code using `isort`.

- **lintcode mypy** `lintcode mypy <flags>`
  - Lint code using `mypy` with specific flags.

- **lintcode pylint** `lintcode pylint <flags>`
  - Lint code using `pylint` with specific flags.

- **lintcode pyright** `lintcode pyright <code>`
  - Lint code using `pyright`.

- **lintcode ruff** `lintcode ruff <flags>`
  - Lint code using `ruff` with specific flags.

- **lintcode yapf** `lintcode yapf <code>`
  - Format code using `yapf`.

- **pylint** `pylint <code>`
  - Run `pylint` linting tool on the provided code.

- **pyright** `pyright <code>`
  - Run `pyright` linting tool on the provided code.

- **ruff** `ruff <code>`
  - Run `ruff` linting tool on the provided code.

## Flags and Configurations

### Bandit Flags

| Flag Name     | Expected Value | Default Value |
|---------------|----------------|---------------|
| code          | Code to lint   |               |
| read          | bool/None      | None          |
| verbose       | bool/None      | None          |
| skip          | str/None       | None          |
| level         | 'low', 'medium', 'high' | None |
| confidence    | 'low', 'medium', 'high' | None |

### Flake8 Flags

| Flag Name         | Expected Value | Default Value |
|-------------------|----------------|---------------|
| code              | Code to lint   |               |
| ignore            | str/None       | None          |
| select            | str/None       | None          |
| max_line_length   | int/None       | None          |
| max_doc_length    | int/None       | None          |
| max_complexity    | int/None       | None          |
| statistics        | bool/None      | None          |
| doctests          | bool/None      | None          |
| color             | 'auto', 'always', 'never' | None |
| verbose           | bool/None      | None          |
| count             | bool/None      | None          |

### Ruff Flags

| Flag Name         | Expected Value | Default Value |
|-------------------|----------------|---------------|
| code              | Code to lint   |               |
| ignore            | str/None       | None          |
| select            | str/None       | None          |
| line_length       | int/None       | None          |
| max_doc_length    | int/None       | None          |
| max_complexity    | int/None       | None          |

### Pyright Flags

| Flag Name     | Expected Value | Default Value |
|---------------|----------------|---------------|
| code          | Code to lint   |               |

### PyLint Flags

| Flag Name     | Expected Value           | Default Value |
|---------------|--------------------------|---------------|
| code          | Code to lint             |               |
| confidence    | 'high', 'control_flow', 'inference_failure', 'undefined', 'inference' | 'high' |
| disable       | str/None                 | None          |
| enable        | str/None                 | None          |