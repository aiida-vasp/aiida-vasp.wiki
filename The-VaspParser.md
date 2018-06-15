The job of the VaspParser is to convert VASP files to Aiida data nodes, where both the VASP files and the aiida data nodes can contain one or more abstract quantities. 

**Example 1:** CONTCAR is a VASP file, that contains the abstract quantity 'structure' representing the final structure after a VASP calculation. The corresponding Aiida node would be 'output_structure' of type 'StructureData'.

**Example 2:** All of the files POSCAR, CONTCAR, vasprun.xml can contain an abstract quantity 'structure' that could be assigned to the Aiida 'output_structure' node. All three of these 'structure' quantities are equivalent as far as they physical content is concerned. They are inequivalent as data objects, because they have a different origin. Therefore all three of them should have a unique 'label'.

**Example 3:** The 'output_parameters' node of type 'ParameterData' can contain a number of abstract quantities, that may come from different VASP files. E.g. the quantity 'input_parameters' from INCAR or OUTCAR, the quantity 'total_energies' from OUTCAR or vasprun.xml, the quantity 'forces' from OUTCAR or vasprun.xml.

**Remark 1:** The VaspParser could be generalised by allowing not only VASP files as input, but also Aiida nodes.

**Remark 2:** The 'quantities' are pairs of a 'label' or 'ID' and its value.

**Definition 1:** In order for the VaspParser to identify and assign quantities correctly their 'labels' or 'IDs' must be unique (see Example 2). 

The actual conversion of abstract quantities to VASP files/Aiida nodes or VASP files/Aiida nodes to abstract quantities will be done by dedicated FileParsers. A FileParser consists of the following things.

**FileParser:**
- A set of specifications for quantities it can parse.
- The data object it is operating on, so either a VASP file or an Aiida node.
- A container 'parsed_data' for quantities that have been parsed, so that the actual parsing will happen only once.
- A method to get the quantities from 'parsed_data'
- A method to fill 'parsed_data'
- A method to write a VASP file

The FileParsers will be a bit more generic than the VaspParser itself in the sense, that they are able to parse both directions. The intention for this is making them reusable for tasks outside the VaspParser like e.g. writing input files or in the VaspImmigrant, for which it should also be possible to instantiate them without a VaspParser.

**Remark 3:** The specification for a quantity is an entry in a dictionary with the quantity's label as key and a dictionary as value. It is required for the VaspParser to setup its 'ParsableQuantities'. The value dictionary can currently contain the following keywords:
- 'inputs': a list of 'labels' for quantities that serve as input for parsing this quantity.
- 'parser': a list of 'labels' for FileParsers that are required for parsing this quantity. 'parsers' is a relict of a previous version of the VaspParser and at the moment takes more the role of 'files' from which this quantity can be parsed. If the naming convention is taken seriously, this would not be required anymore and should be moved to the specification of a FileParser.
- 'nodeName': the name of the node this quantity should be attached to. For consistency this should be renamed to 'node_name' or something similar in the future.
- 'prerequisites': a list of 'labels' for quantities without which parsing the current quantity will fail. It has some overlap with 'inputs' but is more strict. Might be unnecessary.
- 'alternatives': a list of 'labels' for equivalent quantities. (OPTIONAL)
- 'is_alternative': a label for another quantity this quantity is an alternative to. (OPTIONAL)

**Remark 4:**
Here are some remarks about the current implementation as in the parsevasp branch, which is a bit ahead of the current develop branch:
- The naming for all of the above described things could be reconsidered, because it is technically not only a FileParser anymore and 'parse_file' might parse an Aiida node instead.
- The `__init__` method will delegate all of it's `KWARGS` to other init methods by using the `delegate_with_kwargs` decorator. This allows them to be initialised with a VASP file or an Aiida data node.
- The method 'parse_file' is the current way of filling 'parsed_data'. This should depend on whether the FileParser is initialised with an Aiida_node or a VASP file.
- the method 'get_quantity' will be called by the VaspParser in order to get a quantity from the 'parsed_data'. The FileParser first checks whether it can parse that quantity based on its 'self._parsable_items'. Then it checks whether the quantity is already in 'parsed_data'. If not it will request all quantities required as input to parse this particular quantity and then call 'parse_file'
- The 'write' method will write a VASP file based on what 'data_obj' is. If 'data_obj' is already a file, it will simply copy the file. If 'data_obj' is an Aiida node it will write a VASP file from that. This is based on an internal parsing process either by using the parsevasp classes and using their 'write' method or by using the 'SingleFile' class. 'SingleFile' could also be called 'DummyParser' because all it does is providing a 'write' method to the Aiida_node. 


The VASP Parser will do the conversion when `VaspParser.parse_with_retrieved({'retrieved': retrieved})` is called. This behaviour is fixed by the base class from Aiida-core. What can be modified is the way how exactly the VaspParser converts VASP files into Aiida nodes. For this the general specifications are:

- Reasonable Defaults: There should be a set of defaults for what nodes to add, what quantities to attach to those nodes, and what FileParsers to use for inexperienced users.
- Customisable: At the same time Users should be able to override those defaults and specify, which Aiida nodes will be generated and what quantities will be attached to those nodes. The latter implicitly includes from which file the abstract quantity will be parsed by the unique label of the quantity.
- Modular: The VaspParser should decide by itself, which FileParsers it needs in order to get the specified quantities. There should be a way to add or replace specific FileParsers without having to touch the source code of Aiida_vasp, which will prevent interfering with and potentially breaking other parts of the code.
- User friendly: Both of the above stated things should have an interface that does not require knowledge of the Aiida_vasp source code, because users might not be familiar with python and/or a database of dictionaries. In particular that interface should be explainable within reasonable space in the documentation. An example would be providing a list strings giving the labels for all the quantities that should be parsed.

**Example 4:** A user ran 1140 VaspCalculations that all produced a vasprun.xml of ~5 GB in size. Since retrieving 5 TB of data from the remote server to his laptop might be difficult and the user actually only needs the 'output_structure' node, the user should be able to not retrieve vasprun.xml and instead get the structure from 'contcar-structure'.

**Example 5:** A user has his own compiled version of VASP with a non standard feature, that produces a VASP file containing abstract quantities that are unknown to Aiida_vasp. Instead of writing a new plugin for this VASP executable, there should be a way to add the custom file to the retrieved files and add a custom FileParser, that knows how to obtain the custom quantity to the VaspParser from a python script or from within a WorkChain.

**Example 6:** The default for getting a PDOS node is by getting the 'vasprun-pdos' quantity and attaching it to the node. 'vasprun-pdos' however has been broadened with a gaussian with a FWHM given by SIGMA from INCAR internally in VASP. Since SIGMA does not really have a physical meaning and depends on the applied smearing scheme, a user would prefer to get the projections required for a PDOS from PROCAR and broaden that with a supplied broadening factor. 

Based on the above specifications the VaspParser should have the following properties:

**VaspParser:**
- A folder with all the retrieved files.
- A set of specifications for the Aiida nodes it can generate.
- A modular set of FileParsers it can load.
- A modular list of all the 'quantities' it can request and add to an Aiida node.
- A dynamic list of 'quantities' it will actually request from the FileParsers.

Then the structure of the parsing process will be:
- Load FileParsers for the available VaspFiles/Aiida nodes.
- Get the specifications for all the quantities it can request from the loaded FileParsers and setup the 'ParsableQuantity' objects based on these specifications.
- Decide which quantities to request and add to an Aiida node based on user input, defaults and available 'ParsableQuantities'.
- Get all the quantities from the FileParsers and assign them to the corresponding node. 
- Add the 'output_nodes' to the VaspCalculation.

**Remark 5:**
Here are some remarks regarding the current implementation:
- Currently the VaspParser will load one set of FileParsers from the file_parser_definitions. This could be optimised by letting it load only FileParsers for files that actually have been retrieved. This would significantly simplify the setup of the 'ParsableQuantities', because checking whether all required files have been retrieved would be unnecessary.
- When Setting up the 'ParsableQuantities' the VaspParser will decide whether this quantity is a node based on whether the quantities 'label' and 'nodeName' are the same. This is a relict of a previous version of the FileParser and should be changed as soon as possible. Better would be to check, whether 'nodeName' is in 'LINKNAME_DICT' where the latter at the moment is the specifications for the Aiida nodes the VaspParser can create.
- The 'alternatives' list of each quantity will be updated based on whether another quantity specifies 'is_alternative' for the current quantity. In that a quantity 'is_alternative' for another quantity that has not been loaded, a dummy quantity that can not be parsed will be created.
- When deciding which quantities to request, the VaspParser will go through all the quantities it can parse and check whether that quantity can be added to an output_node. When it finds a quantity that can be attached it will check for the quantity and all its alternatives for which of them all files are available and then add it to the quantities to parse list.
- The priority of which particular quantity to parse within a set of physically equivalent quantities is determined by the order in the 'alternatives' list of the 'main' quantity. The main quantity of such a set is the one having the 'alternatives' list. The purpose for this is to provide a relatively easy to maintain way of assigning priorities to all quantities while still maintaining customisability.
- In order to get a specific quantity from the FileParsers the VaspParser will call its 'get_quantity' delegate, which in turn calls all of the FileParsers get_quantity methods subscribed to it. If one of those FileParsers can parse that quantity it will return it. If none of them can parse it the quantity will be returned as None. The idea behind this is to save code for the VaspParser to decide which of the FileParsers to call. In fact the VaspParser does not even need to know anymore which FileParsers are actually there, which makes it more easy to keep it modular.
- When all of the quantities to parse have been parsed, the VaspParser will go through all of the quantities it has gotten from the FileParsers (this can be quantities for output_nodes, quantities required as input for other quantities or any other quantity) and check whether the quantity can be added to a node.