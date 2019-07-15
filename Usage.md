### Quick start

1. [Annotate](#annotations-and-code-requirements) the entities in your code.
1. In each file with annotations, add `#include "<filename>.mirror.h"`, where `<filename>` is the filename without the extensions (so `#include "Component.mirror.h"` in `Component.h`).
1. Run `Reflector.exe <directories> <with> <your> <code>` **in the directory of your project in which you wish to create reflection data**.
    1. Preferably, add the above call as a pre-step of your build system.
    1. There are [command line options](#command-line-options) you might want to check out.
1. Your codebase can now use the [[injected reflection data|Reflection Data]], and external tools can ingest the reflection [[artifacts|Artifacts]] created.

### Annotations and code requirements
* Prefixes
* Unique method names
* `RBody()`
* Enum values
* Base class and constructors
### Command line options
TODO
### Working directory
TODO
### Timestamps and rebuilding
TODO
### Prefixes and customization
TODO
### Created files and injected methods
### Using as a library
See [[Roadmap]].