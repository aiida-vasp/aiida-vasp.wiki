## Exteral requirements
* ruby development libraries (for the travis config linter)
 - Linux: often called something like 'ruby-dev'
 - OSX: `hombrew install ruby`

## Set up
1. `cd` to the repo top level folder
1. Install the 'dev' requirements: `pip install -e .[dev]`
1. Install the pre-commit hook: `pre-commit install`

## Run tests
Pre-commit tests standardize coding style and do static code analysis ('linting'):
```
pre-commit run  # only staged files
pre-commit run --all-files  # all files, this gets run on CI
```

Quicker tests which depend on the local python environment:
```
pytest
```

Slower tests, with isolated environment and testing against multiple AiiDA versions:
```
tox  # caches isolated python environments
tox -r  # rebuild environments
```