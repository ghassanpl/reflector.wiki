This is a list and description of files generated after a successful run of the reflector tool. All these files, except `.mirror` files, are generated in the target artifact directory (see [[Options]]).

## Always Generated

### `*.mirror`

One per annotated file; they will be generated next to the source file, and will be written only when anything in them changes, so you don't have to worry about unnecessary recompilations.

### `Database.reflect.cpp`

This file contains the definitions of most of the reflection-related functions and variables. It must be compiled as part of your project.

### `ReflectorClasses.h`

Contains declarations of all types that contain information about reflected entities. Include it in files in which you'd want to access the reflection information.

I would love to say that the types declared in this file are self-explanatory, but I'd be lying. A proper documentation of every type in there is forthcoming.

### `ReflectorUtils.h`

If you want additional functionality besides basic reflection information, include this file. It has functions and types that allow you to enumerate entities in different ways, and is necessary for extended functionality, like automatic JSON serialization.

### `Classes.reflect.h`
This file contains a list of every reflected type, formatted like so:

```c++
ReflectClass(Achievement, HOE::Achievement)
ReflectEnum(AchievementDifficulty, HOE::AchievementDifficulty)
ReflectEnum(AchievementFlags, HOE::AchievementFlags)
ReflectEnum(Key, HOE::Input::Key)
ReflectEnum(SocialOverlayPage, HOE::Social::SocialOverlayPage)
ReflectClass(Node, HOE::Node)
ReflectClass(Object, HOE::Object)
```

The first argument to `ReflectClass/ReflectEnum` is the local name of the type, while the second is a fully-qualified-name (i.e. `with::namespaces::prefixed`)

`#define`-ing your own `ReflectClass` macros and including this file will allow you to, for example, forward-declare all reflected types, or walk through each reflected type at compile-time.

### `Includes.reflect.h`
This file contains `#include "..."` directives for each annotated file. Including this file ensures that the declarations of all annotated entities are available.

> **NOTE**: This includes ALL annotated files, so it's not recommended to annotate `.cpp` files.

### `Reflector.h`

A primary mirror include file. It contains any defines needed by artifacts, usually specifying options set (e.g. `REFLECTOR_USES_JSON` if you requested JSON support); this file is included by every mirror file, so you don't need to include it yourself.

## Conditionally Generated

### `ReflectDatabase.json`

If you enable generation of this file, it will contain all the reflection information in the database, serialized as a JSON file. Its format pretty much mimics what's in `ReflectorClasses.h`, but a proper JSON schema of the format  is forthcoming.

### `ReflectorGC.h`

This file will be created if you request [[Garbage Collection]] functionality. It contains the `Reflector::Heap` class that represents the global garbage-collected heap and allows for creation and collection of GC-enabled classes. It needs to be included anywhere you want to to access that functionality. Spefically, it does NOT need to included in most annotated files, unless you are extending the GC system somehow.

### Documentation Files

If you request documentation generation, a directory with `.html` files will be generated. Right now, the `Types.html` file will contain a list of all the reflected types, linking to subpages documenting each entity.

> **NOTE**: Ideally, identical documentation could also be generated based on the contents of `ReflectDatabase.json`, but parity is not guaranteed at this point.