In no particular order:

* Multithreading
* Library form
* Split into three parts: the parser, the builder, and the CLI tool
  * The parser will parse headers and output a JSON file (or, in library form, C++ structures)
  * The builder (based on a plugin architecture) will take the parsed data and actually output mirror files, and potentially other files (e.g. documentation)
  * The CLI tool will use the above to do what `reflector` does now
* Add options to disable the generation of `ReflectionData` objects, and to create `constexpr` functions instead