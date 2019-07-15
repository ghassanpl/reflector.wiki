#### `ClassReflectionData`

```c++
struct ClassReflectionData {
	const char* Name = "";
	const char* ParentClassName = "";
	const char* Properties = "{}";
	nlohmann::json PropertiesJSON; /// Optional
	void* (*Constructor)(const ::Reflector::ClassReflectionData&) = {};
	std::vector<FieldReflectionData> Fields; /// This will change from vector to a better array. See [[TODO]]
	std::vector<MethodReflectionData> Methods;
	std::type_index TypeIndex;
};
```

TODO

#### `FieldReflectionData`

```c++
struct FieldReflectionData {
	const char* Name = "";
	const char* FieldType = "";
	const char* Initializer = "";
	const char* Properties = "{}";
	nlohmann::json PropertiesJSON; /// Optional
	std::type_index FieldTypeIndex;
	ClassReflectionData const* ParentClass = nullptr;
};
```

TODO

#### `MethodReflectionData`

```c++
struct MethodReflectionData {
	const char* Name = "";
	const char* ReturnType = "";
	const char* Parameters = "";
	const char* Properties = "{}";
	nlohmann::json PropertiesJSON; /// Optional
	std::type_index ReturnTypeIndex;
	ClassReflectionData const* ParentClass = nullptr;
};
```

TODO

#### `EnumReflectionData`

```c++
struct EnumeratorReflectionData {
	const char* Name = "";
	int64_t Value;
};

struct EnumReflectionData {
	const char* Name = "";
	const char* Properties = "{}";
	std::vector<EnumeratorReflectionData> Enumerators; /// This will change from vector to a better array. See [[TODO]]
	std::type_index TypeIndex;
};
```

TODO