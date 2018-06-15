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

### Example file parser

### Adding and registering a file parser