# General
## Purpose of this document
This document describes the class which inspects a finished VaspCalculation and aims to provide end user level digested information about it, specifically about the results. This happens mostly by parsing the files found in the retrieved folder (output link name: `retrieved`). It will then procede to create database records for these qantities and attach them (through the existing `aiida.parsers.Parser` machinery) as output links to the calculation.

This document is meant as a base for discussing design changes, and is supposed to be updated along with changes on the implementation level.

## Terminology
* parser: A `aiida.parser.Parser` instance, which is intended to parse a finished `Calculation` node
* file parser: Any code entity designed to be called by the `VaspParser` through a common interface in order to parse quantities from an output file
* output file: Any file written or modified by VASP during the course of a simulation run
* quantity: A physical quantity which describes the system simulated using VASP. The goal of running VASP is always to calculate one or more quantities. VASP typically records the quantities it calculates in one or more output files

## Names
The default parser should be called `VaspParser`, it must be loadable using the AiiDA factory as follows: `ParserFactory(vasp.vasp)`.

## Inheritance
The `VaspParser` must be inherited from `aiida.parsers.Parser`. Currently It does so via `aiida_vasp.parsers.base.BaseParser`, which abstracts away some of the obvious tasks any custom parser would probably wish to do as well.

# Requirements
## Correctness
* In no way shall the default parser falsify or fabricate results
* The default parser will always strife to present results in an inambiguous fashion

## Extensibility
* It must be possible to add parsing capability for additional VASP output files or quantities from files already being parsed without touching the `VaspParser` classes source code. If at all possible without touching the file in which it is defined. Reason: low barrier to entry for contributors, avoid VCS conflicts.
 - Currently this is achieved by splitting off file parsers into separate classes and recording the file parsers and the quantities they can parse in a place outside of the `VaspParser` class.

## Customizability
* It must be possible to pass metadata to the `VaspCalculation`, which will control the parser in the following ways:
 - Tell the parser which output files are required, which optional
 - Record which quantities must be provided as an output of the calculation, which can be optionally provided, if the appropriate output files are retrieved and which shall not be provided (for required quantities the parser shall fail if the necessary output files are missing)
 - Tell the parser to parse certain quantities from another output file than the default one
 - This metadata shall be given as a dictionary in the `settings` input of the `VaspCalculation`.
* It must be easy to write another custom parser (by subclassing or by adhering to a method interface), which benefits from the existing file parsers.

## Compatibility

### With other plugins
* The default parser should wherever appropriate stick to the conventions set by the AiiDA-Quantumespresso  plugin in terms of names, content and type of output nodes.

### With BaseRestartWorkChain
* The default parser should record warnings about known types of VASP faillures in a special output node, analogous to the QE plugin, such that (future) error handlers can decide on a restart strategy.

## Efficiency
* When a quantity can be parsed from multiple output files, the default parser should always choose the most robust to parse file by default, if still multiple are possible, the smallest in size and then the most efficient to parse. The default must be overridable on a per `VaspCalculation` basis or in a custom parser
* Within the constraints given by the user the default parser must try to avoid long term storage of large output files

# Current implementation
The current implementation meets the requirements as defined above in the following ways:

## Extensibility

### Separate file parsers
The `VaspParser` does not contain any file parsing capabilities directly. Instead that functionality is split off into separate classes, one per output file type. These classes reside in the `aiida_vasp.io` module.

### File parser interface
In order to keep the `VaspParser` and the file parsers separated, the following items are required as interface for parsing quantities:
- `FileParser.PARSABLE_ITEMS`: a static dictionary with definitions for the quantities this file parser can parse. It will be gathered by the `VaspParser`.
- `FileParser.get_quantity(quantity, inputs)`: a method that can be subscribed to `VaspParser.get_quantity`.
- `VaspParser.get_quantity(quantity, inputs)`: a method with `@delegate` decorator to which the file parsers can subscribe. The `VaspParser` will call this method, when it wants to parse a quantity. All file parsers check, whether they can parse this quantity and if so return it. If none of the subscribed file parsers returns anything, the body of this method is called.
- `VaspParser.get_inputs(quantity)`: a method that can be called by the file parsers in order to obtain another quantity that would be required for parsing without interacting with the corresponding other file parser directly.

The file parsers side of the interface can be inherited from `io.parser.BaseFileParser`, which provides a `get_quantity` method and takes care of adding it to the `VaspParser`s delegate.


### Example file parser
The intention of the `BaseFileParser` class as base class for file parsers is to allow implementing a new file parser with as little work as possible. Below is an example for a minimal setup. The two important things that have to be overridden are what quantities can be parsed by the `ExampleFileParser.PARSABLE_ITEMS` and how those quantities will be parsed from the file by `ExampleFileParser.parse_file()`.
```
import re

import py

from aiida_vasp.utils.aiida_utils import get_data_class
from aiida_vasp.io.parser import BaseFileParser

ExampleFileParser(BaseFileParser):

    PARSABLE_ITEMS = {
        # The name of a quantity as key. It should be unique among all of the FileParsers.
        'item1': { 
            # This quantity will be parsed first and made available in time if possible
            'inputs': ['required_quantity'],  
            # During setup the VaspParser will check, whether ExampleFile has been
            # retrieved and initialise the corresponding parser, if this quantity is 
            # requested by setting any of the 'parser_settings['add_OutputNode'] = True'.
            'parsers': ['ExampleFile'], 
            # The quantity will be added to the 'output_examples' output node
            'nodeName': ['examples'], 
            # This prohibits the parser from trying to parse item1 without the
            # ``required_quantity``.
            'prerequisites: ['required_quantity'],  
            # (Optional) If a quantity can be parsed from more than one file, a list of 
            # alternative quantities can be provided here.
            'alternatives': ['alternative_quantity1', ... ] 
            # (Optional) If this quantity is an alternative to another_quantity set this
            # flag. The VaspParser will automatically add this quantity to 
            # ``another_quantities`` alternatives.
            'is_alternative': another_quantity 
        }
        'item2': {
            'inputs': [],
            'parsers': ['ExampleFile'],
            'nodeName': ['examples'],
            'prerequisites': [],
        },
        # An example for a quantity representing an ``output_node``, that should be 
        # attached to the VaspCalculation. At the moment quantities with ``name`` == 
        # ``nodeName`` are considered as representing output_nodes.
        'examples': {
            'inputs': [item1, item2],
            'parsers': ['ExampleFile'],
            'nodeName': ['examples'],
            'prerequisites': [],
        }
    }

    def __init__(self, *args, **kwargs):
        super(ExampleFileParser, self).__init__(*args, **kwargs)
        self.init_with_kwargs(**kwargs)

    def _parse_file(self, inputs):

        # self._data_obj will be set during init.
        example_file = py.path.local(self._data_obj.path) 
 
        data = example_file.read()

        # extract item 1
        item1 = int(re.findall(r'item1 is: (\d+)', data)[0]) * inputs['required_quantity']
        # extract list of item2 
        item2 = [int(i) for i in re.findall(r'item2: (\d+)', data)]  

        # construct ParameterData node
        output_node = get_data_class('parameter')(dict={ 
            'item1': item1,
            'item2': item2
            }

        # each of the ``PARSABLE_ITEMS``s from above must be a key in the returned dict
        return {'examples': output_node}  
```
If the `write()` method of the `ExampleFileParser` should be used and the `ExampleFileParser` has been initialised with Aiida data other than `SingleFileData`, `_init_with_data()` and `_parsed_obj` have to be overridden as well.  

### Adding and registering a file parser
File Parsers can be added or replaced at runtime by using the interface `VaspParser.add_file_parser(file_name, parser_definition)`,
where `file_name` is the name of the output file this parser is supposed to be operating on and `parser_definition` must contain the following keys:
- `parser_cls` the reference for the file parser class that the `VaspParser` should instantiate.
- `is_critical` bool that controls whether the parsing should be aborted with an error message if the file corresponding to the file parser has not been retrieved. 

### Dealing with equivalent quantities
Some quantities can be parsed from more than one output file and the `VaspParser` will have to decide on which quantity to parse based on user input and priorities. In order to keep the process of adding and replacing file parsers as well as quantities simple the priority system must be flexible. This is achieved by 
- Requiring that the names of quantities are unique, so that the `VaspParser` can easily decide which out of all available quantities to parse, if a quantity from a specific file is requested. A proposed naming convention would be `fileName_quantity`.
- Defining one of the equivalent quantities as the main quantity by setting the `'alternatives'` list in the definition of that quantity. The `VaspParser` then checks which of all of the alternative quantities can be parsed based on the available files. This is intended as a flexible way of assigning a priority to each individual quantity.
- Quantities that are an alternative to another quantity can be marked as such by setting `'is_alternative': another_quantity` in the definition of a quantity. The quantity will then be automatically added to another_quantiies `'alternatives'` list. If another_quantity does not exist, a dummy quantity will be created, that can not be parsed. This is intended as a way to update the priority order of a certain quantity without modifying the source code of the originally defining file parser for another_quantity.

## Customisability

