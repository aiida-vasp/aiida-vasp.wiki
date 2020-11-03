# VaspParser
that instantiates the following classes:
* `node_assembler = NodeComposer(vasp_parser=self)`
* `self.quantities = ParsableQuantities(vasp_parser=self)`
* `self.parsersset = ParserManager(vasp_parser=self)`
* `self.settings = ParserSettings(settings, DEFAULT_OPTIONS)`

## get_quantity
`get_quantity` is a dynamically generated method that returns a container of methods and is a class instance of `Delegate` inherited from list. Methods are stored by
```
calc_parser_cls.get_quantity.append(self.get_quantity)  #  used in this way inside BaseFileParser
```
The stored methods are called by
```
result = self.get_quantity(quantity)
```

## Note for nodes:
`self.node` is AiiDA's Node class instance. But `ParserSettings.nodes` is a dictionary that contains datasets to be converted to AiiDA data types and then attached to AiiDA Node's.

# ParserManager
that accesses the `VaspParser` instance by
* `VaspParser.logger.warning()`
* `VaspParser.node.get_retrieve_temporary_list()`
* `VaspParser.node.get_retrieve_list()`
* `VaspParser.get_file()`

In `ParserManager._set_file_parser()`, `FileParser` is instantiated where `BaseFileParser` (or its inherited `FileParser`) gets the `VaspParser` instance as an input that is stored in `self._vasp_parser`. This `self._vasp_parser` in `FileParser` seems to be used only in `VasprunParser`.

# ParsableQuantities
that accesses the `VaspParser` instance by
* `VaspParser.retrieved_content.keys()`
* `VaspParser.settings.parser_definitions.items()`

# NodeComposer
that accesses the `VaspParser` instance by
* `VaspParser.get_inputs()`
* `VaspParser.quantities`

# ParserSettings
`self.parser_definitions` is read from `FILE_PARSER_SETS`. `self.nodes` is read from `NODES`.

# BaseFileParser
## get_quantity()
This method works as `VaspParser.get_quantity()`. The properties that will be parsed are written in `self.parsable_items` that is defined in each `FileParser` as the `PARSABLE_ITEMS` class variable. Then the data are parsed by calling `self._parse_file()` defined in each `FileParser`. For example in `VasprunParser`, `self._parse_file()` returns a dict such as `{'dos': getattr(self, 'dos')}`.