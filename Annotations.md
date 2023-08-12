In order for reflection to work, entities you want reflected need to be annotated (prefixed) with special macros. The names of the macros match the type of entity you want to reflect (with a customizable prefix, `R` by default): `RClass`, `RField`, etc.

The syntax for this annotation is:

```c++
/// optional documentation comments, multiple lines supported
<prefix><entitytype>([optional, attributes]);
<declaration>
```

So, for example, a class is anottated thusly:

```c++
/// This class does some cool things.
RClass(DisplayName = "CoolClass");
class cool_class {
```

> &#8505;&#65039; The `;` after the annotation is optional, but helps with auto-formatting code.

A few rules apply to all annotations, unless specified otherwise:
* The annotation must be immediately followed, in the next line, by the declaration header of the entity, so you can't do:
    ```c++
    ❌	RClass();
	❌	
    ❌	struct ThisWillTriggerAnError {
    ```
* Doc-comment lines (i.e. starting with `///`) preceding the annotation, with no empty lines between, will be treated as if they comment the entity, and will be included in its documentation:
    ```c++
    /// Doc comment for the following class
    RClass();
	struct ble
	{
		/// Some comment not related to the field below
	
		RField();
		int ThisFieldWillNotHaveDocCommentsDueToBlankLineBeforeIt;

		/// But this field will have this comment attached
		RField();
		int Hello;
	};
    ```
* In most cases, the only thing on the line following an annotation can be the declaration of a single entity, without the method/class/enum body, so the following is invalid:
    ```c++
    ❌	RClass();
    ❌	struct blah { int field; };
    ```
* Any code on the same line following an annotation will be ignored by the parser
    ```c++
    ❌	RField(); int Field = 5; /// `Field` will not be reflected
    ```

## Important Limitations

As C++ is practically unparsable, the parser that parses your code was written specifically for this tool, and therefore has many [[limitations|Limitations]].

Specifically, looking for annotations and analyzing entities is done primarily in a **line-by-line** fashion, so if you have any issues with annotations not working properly, make sure you **do not put more than one entity** (type declaration, variable, method, enumerator) **on a single line**.

This goes the same for access specifiers (`public:`, etc.). Put them on their own lines or bad things will happen.

```c++
❌	decl; public: blah; /// DO NOT DO THIS
```

This also means that parts of the code disabled with `/* */` comments or `#if/#endif` blocks will not be treated as disabled, **and will still be scanned for annotations!**
If you want to disable annotations, use `//` comments.

```c++
❌	RClass();
❌	struct SomeClass {
❌		/*
❌		RField();
❌		int ThisFieldWillStillBeReflected = ohno;
❌		*/
❌		#if 0
❌		RMethod();
❌		void AndSoWillThisMethod(sad face);
❌		#endif
❌	};
```

## Attributes

Inside the `()` parentheses of annotations, you can include [[attributes|Attributes]]. These can modify the behavior of the tool, change the output of reflection and documentation, and do many other things.

Attributes have a name and an optional value. If no value is explictly given, it is implied to be `true`. The syntax of these values is a non-strict variant of JSON (specifically, quotes are mostly optional, `=` can be used instead of `:`), for example

```c++
RClass(DefaultFieldAttributes = { Setter = false, Getter = false });
RField(Required, Setter = false, OnChange = 'Validate();');
```

All attributes will be interpreted, if possible, and available as valid JSON to the reflection system.

## List of Annotations

### `RClass();`

Used to annotate both `class`es and `struct`s. If you annotate a type with this annotation, you **must** also place a `RBody();` annotation in the body of that type.

```c++
RClass();
struct Component : public BaseComponent {
```

#### TODO: Namespaces

> ⚠️ Due to the limitations of the code parser, following an `RClass` annotation, until the next type annotation or the end of the file, every `Field` and `Method` annotation will be treated as belonging to this class.
> ```c++
> ❌	RClass();
> ❌	struct SomeClass { 
> ❌	   ...
> ❌	};
> ❌	RField();
> ❌	int NonField = 5; /// < will be treated as belonging to SomeClass, which will cause errors
> ```

See [[Classes]] for information on the requirements for reflected classes.

### `RBody();`

This a special annotation. It does not follow any of the rules specified above; instead, it needs to be placed in the body of a `RClass();`-annotated type, and nowhere else.

Place it as close to the beginning of the body as possible. ⚠️ **The declarations after this annotation will be `public:` by default, so follow it with your prefered access specifier if you want to change that!** ⚠️

This macro will introduce reflection-related types and methods into your class.

```c++
RClass();
struct Component : public BaseComponent {
    RBody();

    ...
};
```

### `RField();`

Used to annotate fields (member variables).

Both public and non-public fields can be annotated. If you use prefixes for field names, use at the `Names` [[option object|Options#names]] to specify how to interpret them for code generation and documentation.


```c++
RField();
int SomeField = 5;
```

### `RMethod();`

Used to annotate methods (member functions). 

**Cannot** be used on:
* ❌ constructors or destructors
* ❌ operators **(for now)**

Static, virtual and inline methods are supported, as are trailing return types.

```c++
RMethod();
void RegularMethod();
RMethod();
static auto StaticFunc(string q, int a = 5) -> std::vector<int>;
```

> ⚠️ Deduced (`auto`) return types presently not supported.
> ```c++
> ❌	RMethod();
> ❌	auto ThisWillCauseAnError() {
> ```

### `REnum();`

### `REnumerator();`
