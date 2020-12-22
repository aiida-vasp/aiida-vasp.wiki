# Overall parsing workflow:

(AiiDA core responsibility)
1. `CalcJob` is finished.
2. `parse` method in the set parser is called. One can set the parser by specifying the `metadata.options.parser_name` as a `Str` input of the `CalcJob`.

(Responsibility is now handed over to the plugin)

3. Before we can execute the `parse` function on the plugin side, the parsing class which houses this function (`VaspParser` in this case) need to be initialized. This involves the following steps: 
    1. We first map a function `get_quantity` to a `Delegate()` class. The goal when constructing the parser was to be as general as possible such that we could configure the parser to compose a quantity that was dependent on for instance different file parsers. The other option would be to manually add all combinations, but since this would introduce code duplication the `Delegate()` approach was chosen. In addition, we wanted these quantities to be easy to extend and configure. The idea being that users could add custom file parsers and not touch the core parser code. Then the composition is configured with the parser settings. For the isolated VASP case this is certainly overkill, but makes it possible to reuse this parser for other plugins and maybe more importantly yields the possibility to parse results of auxiliary codes such as Wannier90 with the same core engine. In fact, the parser was initially constructed with the aim of making a general parser for AiiDA. Notice that even though the `Delegate()` approach was chosen, there are other ways to archive similar functionality. 
    2. The `settings` are initialized using the `ParserSettings` class. This will contain all relevant settings, including for instance which file parser are associated with physical files, if some files are critical etc. In addition it will house which quantities end up on which output nodes and their respective keys.
    3. Then the `quantities` are initialized using the class `ParsableQuantities`. This will contain which quantities we can parse, if files are missing to parse the requested quantities, and also important, alternative parsers. E.g. if one typically fetches a parameter from `fileA` one can specify that one alternatively can parse it from `filaB`. If say `fileA` then is not present or there is some other issue with its file parsing, it parses it from `fileB` and so on. It is only initialized at this point. When `parse` is executed, this will call `quantities.somemethods` that handle and set these properties.
    4. The file `parsers` are initialized using the `ParserManager` class. This basically sets which file parsers class to physical file mapping and checks that the file is there etc. It is again only initialized and later calls to `parses.somemethods` are performed after the `parse` is executed to actually perform these tasks.
4. The `parse` in `VaspParser` is executed and the actual parsing starts.
5. First a few checks of missing critical files are performed. If a critical file is not found an exit code is returned.
6. Then `quantities.setup` is executed, which 

Parsing starts with `VaspParser`. The parsing from AiiDA is triggered by calling the `parse` method in `VaspParser`. This intrinsic AiiDA functionality. When `parse` completes, the parsing should be completed and 

# AiiDA Parser
* `node`: An instance of `CalcJobNode`.
* `exit_codes`: That of an instance of a class inherited from `CalcJob`.
* `retrieved`: Retrieved `FolderData` of `self.node`.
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
7. For example, `VasprunParser.getattr('energies')` returns a dict. Parsevasp returns `energies` that is a list of float (`nosc=True`) or a list of arrays (`nosc=False`). If `etype='energy_no_entropy'` (currently this is the choice.), the returned dict is `{'energy_no_entropy': np.asarray(enregies))`.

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

```
self._xml.get_energies(status='all', etype='energy_no_entropy', nosc=True)
[-43.31210622, -43.31210622]
```

```
self._xml.get_energies(status='all', etype='energy_no_entropy', nosc=False)
[array([163.37398579,  14.26925896, -23.05190509, -34.91615104,
       -40.20080347, -42.18390876, -42.97469852, -43.31556073,
       -43.60169068, -43.61723125, -43.61871511, -43.61879751,
       -43.12548175, -42.90647187, -42.91031846, -42.91099027,
       -42.91111107, -42.91113348]), array([-43.34236449, -43.31102002, -43.27768275, -43.27791002,
       -43.27761357, -43.27757545]), array([-43.40320524, -43.38084022, -43.36835045, -43.36666248,
       -43.36666583, -43.36649036, -43.36648855]), array([-43.37749056, -43.37749102, -43.37734414, -43.37734069]), array([-43.38117265, -43.38082881, -43.38063293, -43.38062479]), array([-43.38337336, -43.38334165]), array([-43.38778922, -43.38766017, -43.38752953, -43.38753003]), array([-43.38714489, -43.38708193]), array([-43.38640951, -43.38641449]), array([-43.3874799 , -43.3871553 , -43.38701949, -43.38701639]), array([-43.38790942, -43.38727062, -43.38700335, -43.38699488]), array([-43.38774394, -43.38773717]), array([-43.38984942, -43.3899134 , -43.38988315]), array([-43.38988117, -43.3898822 ]), array([-43.39032165, -43.39017866, -43.39011239]), array([-43.39021044, -43.39020751]), array([-43.39034135, -43.39034244]), array([-43.39044466, -43.39044584]), array([-43.39084354, -43.39088709, -43.39087657])]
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