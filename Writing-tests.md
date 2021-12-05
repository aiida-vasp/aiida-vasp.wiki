Tests are written using pytest.

### `fresh_aiida_env`

This is used like `@pytest.mark.usefixtures('fresh_aiida_env')`.

This fixture gets `aiida_profile` fixture by `fresh_aiida_env(aiida_profile)`, where the `aiida_profile` fixture is defined in aiida-core with `scope='session'`. `aiida_profile` is an instance of `TestManager` class in aiida-core. `aiida_profile` is usually invisible from aiida-vasp test users. `aiida_profile` is activated in `conftest.py` via `pytest_plugins` that imports aiida-core's `pytest_fixtures.py`. 

`fresh_aiida_env`'s job is simply resetting DB of `aiida_profile` after using it.