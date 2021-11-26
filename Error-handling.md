Error handling that has been implemented by @zhubonan is great. The summary of his work is found at https://github.com/aiida-vasp/aiida-vasp/pull/473. The key information is `run_status` returned from particular file parsers. Currently `run_status` definition seems not centralized. 

## How it works

### VaspParser
1. If `misc` node is going to be attached to outputs, `run_status` is registered to be collected because it is in the list of `NODES['misc']['quantities']` (`ParserSettings`). Since The `misc` node must be attached in our definition, `run_status` should be collected always.
2. Following `quantity_names_to_parse`, each particular parser (e.g., `vasprun.py`) collects values from the attributes of itself. Most of VASP raw values are stored in the particular parser class instance and accessible via the attributes. Those raw values are parsed by the corresponding parsevasp class. `DEFAULT_OPTIONS['quantities_to_parse']` in the particular parser module (i.e., `.py` file) seems not to be used in general.
3. Because of (2), each particular parser (e.g., `vasprun.py`) returns `run_status` dict as an attribute (via `get_quantity(quantity_key)`).
4. The `run_status` dict is put in the unstored `misc` node (by `node_composer.get_node_composer_inputs` and `self.out`) because `run_status` is in the list of `NODES['misc']['quantities']`.
5. The `misc` node is put in `self._outputs` dict of `Parser`.

### VaspCalculation
1. AiiDA invokes `Parser.parse` method through `CalcJob.parse` method.
2. `CalcJob` attaches the nodes returned from `Parser` to its output port. Therefore, `misc` is stored here.
3. Along with (2), `Parser.parse` returns an exit code to `CalcJob`, and then `CalcJob.parse` returns an exit code to AiiDA. Note that exit codes of `Parser` are the same as those defined in the particular `CalcJob`, i.e., mostly `VaspCalculation` for us.

### VaspWorkChain
1. `run_status` is obtained from `VaspCalculation`'s `outputs.misc` node.
2. `BaseRestartWorkChain.inspect_process` initiates process handlers to analyze `VaspCalculation`'s results (mainly `run_status`) and decides if next iteration will be performed. See the details about `process_handler` function in aiida-core.
2. Expose outputs of `VaspCalculation` to `VaspWorkChain`.