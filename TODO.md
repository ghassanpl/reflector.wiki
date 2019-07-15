* Structs that actually work
* Better namespace support
* Better error reporting
* Make `ReflectionData` classes use const char* for strings, and gsl::span or just pointers+sizes for arrays
* Better format for attributes (Wilson?)
* Maybe use a single visitor for Fields and Properties? (differentiate properties with a null member pointer, and a compile time flag, add getter and setter pointer to visitor for fields)
* Some field [[artificial methods| Artificial Methods]] are currently not generated
* Better customization
* Reading prefix options from command line
* Reading file names from command line
* Reading file extensions from command line
* Base types for Enums
* Non-integer enumerators for Enums