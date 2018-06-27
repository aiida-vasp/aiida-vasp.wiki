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

## Advanced test running
pytest has some options (`-k / -m`) which can be used to run only specific tests. Consult the pytest docs or run `pytest --help | less` to find out more.

This can be done also when running tox, example:
```
tox -e aiida_dev -- -k doscar_io --no-cov
```
This runs only the `aiida_dev` tox environment and inside that only tests that have `doscar_io` in their name, switching off coverage reporting. This can be helpful when working on a specific area and to avoid coverage reports cluttering the test output.