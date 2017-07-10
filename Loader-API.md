## Overview
* Linux implementation uses `dlsym`; RTEMS and VxWorks have their own OS-specific parsing utilities

## Methods
* `OS_SymbolLookup`
    * Takes: symbol name
    * Gives: address of symbol with given name
    * Docs note that some OSes don't need this

* `OS_SystemTableDump`
    * Dumps table to a file
    * I feel like this is not really important

* `OS_ModuleLoad`
    * Takes: a module (ELF object) file
    * Has parameter `OptLoadAddress`: optionally tell cFE the addresses of text, data, and BSS segments

* `OS_ModuleInfo`
    * Loads information into a struct with fields
    * code address / size
    * data address / size
    * BSS address / size

## Requirements
* Parse given object file at runtime to find unresolved symbols
* Find addresses of said symbols in the COS symbol table and link them
* Enter the object's symbols into the system table

## Approaches
Our current approach is to run the object through `cos_linker` and then parse it rather than dealing with ELF itself.
