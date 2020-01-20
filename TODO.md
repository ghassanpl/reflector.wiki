* Reading options from json file instead of command line (the only thing read from the command line should be the options filename)
* Better dependency model
* Storing file timestamps in sqlite database instead of in mirror file
* Structs that actually work
* Better namespace support
* Better error reporting
* Make `ReflectionData` classes use gsl::span or just pointers+sizes for arrays
* Saving the hash of Options with TIMESTAMP
* Saving timestamp in Reflector.h
* Better format for attributes (Wilson?)
* Maybe use a single visitor for Fields and Properties? (differentiate properties with a null member pointer, and a compile time flag, add getter and setter pointer to visitor for fields)
* Artificial methods for vector/list/map-like types, with the ability to make them readonly
* Better customization
* Reading prefix options from command line
* Reading file names from command line
* Reading file extensions from command line
* Base types for Enums
* Non-integer enumerators for Enums
* Move to std/fmt::format for cleaner output code