Tests are written using pytest.

## How it is working

### Automatic set-up of a temporary aiida-profile.

`aiida_profile` fixture is defined in aiida-core with `scope='session'` and returns an instance of `TestManager` class in aiida-core. `aiida_profile` is usually invisible from aiida-vasp test users, but automatically activated by `@pytest.fixture(scope='session', autouse=True)`. In aiida-vasp, `aiida_profile` is activated in `conftest.py` via `pytest_plugins` that imports aiida-core's `pytest_fixtures.py` (see `conftest.py`).

## Pytest fixtures

### `fresh_aiida_env`

This is used like `@pytest.mark.usefixtures('fresh_aiida_env')`. This fixture gets `aiida_profile` fixture by `fresh_aiida_env(aiida_profile)`. `fresh_aiida_env`'s job is to reset DB of `aiida_profile` after using it.