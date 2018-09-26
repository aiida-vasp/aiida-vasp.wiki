
### list.sort() changed

Replace the calls to `list.sort()`, which can be found in various `find` methods in `data.potcar`:
```
    @classmethod
    def find(cls, **kwargs):
        """Find nodes by POTCAR metadata attributes given in kwargs."""
        query_builder = cls.query_by_attrs(**kwargs)
        if not query_builder.count():
            raise NotExistent()
        results = [result[0] for result in query_builder.all()]
        results.sort(by_older)
        results.sort(by_user)
        return results
```
with something like:
```
import functools 
cmp = functools.cmp_to_key(by_older)
results.sort(key=cmp)
```

### `print` statements

Track down all remaining `print` statements. They are mostly hiding in `utils.fixtures`.

### incompatible requirements

Update the package requirements with python 3 compatible packages. E.g. the current requirement aiida_core 0.12 is not python 3 compatible.