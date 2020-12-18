Parsing starts with `VaspParser`.

# AiiDA Parser
* `node`: An instance of `CalcJobNode`.
* `exit_codes`: That of an instance of a class inherited from `CalcJob`.
* `retrieved`: Retrieved FolderData of `self.node`.
* `outputs`: A dict-like instance
* `out(self, link_label, node)`: `self._outputs[link_label] = node`

# VaspParser <- BaseParser <- Parser
This is instantiated via `CalcJob.parse()`. `CalcJobNode` instance (`self.node`) is passed to this instance.

This instantiates the following classes:
* `node_assembler = NodeComposer(vasp_parser=self)`
* `self.quantities = ParsableQuantities(vasp_parser=self)`
* `self.parsersset = ParserManager(vasp_parser=self)`
* `self.settings = ParserSettings(settings, DEFAULT_OPTIONS)`

## get_quantity
`get_quantity` is a class instance of `Delegate` inherited from list and also works like a dynamically generated method by the trick of `__call__`. Methods can be stored by
```
calc_parser_cls.get_quantity.append(self.get_quantity)  #  inside BaseFileParser
```
The first valid result of returned values of the stored methods is obtained by
```
result = self.get_quantity(quantity)
```

`get_quantity` is dynamically defined in `NodeComposer` independently from that in `VaspParser`.

# ParserManager
that accesses the `VaspParser` instance by
* `VaspParser.logger.warning()` (`Parser.logger`)
* `VaspParser.node.get_retrieve_temporary_list()` (`Parser.node`)
* `VaspParser.node.get_retrieve_list()` (`Parser.node`)
* `VaspParser.get_file()` (`BaseParser.get_file()`)

In `ParserManager._set_file_parser()`, `FileParser` is instantiated where `BaseFileParser` (or its inherited `FileParser`) gets the `VaspParser` instance as an input that is stored in `self._vasp_parser`. This `self._vasp_parser` in `FileParser` seems to be used only in `VasprunParser`.

# ParsableQuantities
that accesses the `VaspParser` instance by
* `VaspParser.retrieved_content.keys()` (`BaseParser.retrieved_content`)
* `VaspParser.settings.parser_definitions.items()`

# NodeComposer
1. `compose(node_type)` returns an unstored AiiDA node of the `node_type`. This is called in `VaspParser.parse()`.
2. `compose(note_type)` calls `_compose_node_type(node_type, inputs)`, where `inputs (1)` is a dict that contains `self.get_quantity(quantity_name)[quantity_name]`. This `get_quantity` is delegated by `BaseFileParser.get_quantity`. This delegation should be removed at some point because it's unnecessarily complicated. See https://github.com/aiida-vasp/aiida-vasp/wiki/Memo-on-parser#get_quantity.
3. The `get_quantity` returns a dict `{quantity: self._parsed_data.get(quantity)}` but again `BaseFileParser._parsed_data` is a dict, which contains the result of `SomeFileParser._parse_file(inputs)`. Here we arrive at a specific file parser.
4. For example, `VasprunParser._parse_file(inputs)` returns a dict (`result`). This `inputs (2)` is not the same as `inputs (1)` above, and often empty, but that can be created in `get_quantity` by `inputs.update(self._vasp_parser.get_inputs(inp))`. Here, too much complication as shown next.
5. This step can be understood on demand. This should not be written in this way. `VaspParser.get_inputs(quantity)` is the circular reference, which should be fixed. This `get_inputs(quantity)` returns `self._output_nodes` that contains result of `SomeFileParser.get_quantity(quantity)` see https://github.com/aiida-vasp/aiida-vasp/wiki/Memo-on-parser#get_quantity-1. Then `self._output_nodes.update(self.get_quantity(quantity))`).
6. In `VasprunParser._parse_file(inputs={})`, what will be parsed are stored in `quantities_to_parse` that usually comes from `ParserSettings.quantities_to_parse()`, which means `aiida_vasp.parsers.settings.NODES['quantities']` (see below) that is a list. Then the `quantities_to_parse` triggers the method with the item name, `result[quantity] = getattr(self, quantity)`.
7. For example, `VasprunParser.getattr('energies')` returns a dict.

```
[in VasprunParser._parse_file()]

        for quantity in quantities_to_parse:
            if quantity in self.parsable_items:    <-- VasprunParser.PARSABLE_ITEMS
                result[quantity] = getattr(self, quantity)
```
```
NODES = {
    ...
    'energies': {      <-- node_name (e.g. from 'add_node_name')
        'link_name': 'energies',
        'type': 'array',
        'quantities': ['energies'],      <-- quantities_to_parse
    },
    ...
}
```

`NodeComposer` accesses the `VaspParser` instance by
* `VaspParser.get_inputs()`
* `VaspParser.quantities`

# ParserSettings
`self.parser_definitions` is read from `FILE_PARSER_SETS`. `self.nodes` is read from `NODES`.

## Variable name of node and nodes
Everywhere `self.node` is usually used to store an AiiDA Node class instance. `ParserSettings.nodes` is a dictionary that contains datasets **to be converted** to AiiDA data types and finally attached to AiiDA Node's.

# BaseFileParser
## get_quantity()
This method works as `VaspParser.get_quantity()`. The properties that will be parsed are written in `self.parsable_items` that is defined in each `FileParser` as the `PARSABLE_ITEMS` class variable. Then the data are parsed by calling `self._parse_file()` defined in each `FileParser`. For example in `VasprunParser`, `self._parse_file()` returns a dict such as `{'dos': getattr(self, 'dos')}`.