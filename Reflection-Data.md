#### `ClassReflectionData`

```c++
struct ClassReflectionData {
	const char* Name = "";
	const char* ParentClassName = "";
	const char* Attributes = "{}";
	nlohmann::json AttributesJSON; /// Optional
	void* (*Constructor)(const ::Reflector::ClassReflectionData&) = {};
	std::vector<FieldReflectionData> Fields; /// This will change from vector to a better array. See [[TODO]]
	std::vector<MethodReflectionData> Methods;
	std::type_index TypeIndex;
};
```

TODO


#### `CompileTimeFieldData`

```c++
struct CompileTimeFieldData
{
	using type;
	using parent_type;
	static constexpr uint64_t flags;
	static constexpr const char* name;
	static constexpr PTR_TYPE pointer;

	static auto Getter(parent_type const* obj) -> type const&;
	template <typename VALUE>
	static auto GenericSetter(parent_type* obj, VALUE&& value) -> void;
	static auto CopySetter(parent_type* obj, type const& value) -> void;
	static auto MoveSetter(parent_type* obj, type&& value) -> void;

	static auto VoidGetter(void const* obj) -> void const*;
	static auto VoidSetter(void* obj, void const* value) -> void;
};
```

#### `FieldReflectionData`

```c++
struct FieldReflectionData {
	const char* Name = "";
	const char* FieldType = "";
	const char* Initializer = "";
	const char* Attributes = "{}";
	nlohmann::json AttributesJSON; /// Optional
	std::type_index FieldTypeIndex;
	ClassReflectionData const* ParentClass = nullptr;
};
```

TODO

#### `CompileTimeMethodData`

```c++
struct CompileTimeMethodData
{
	static constexpr uint64_t flags;
	static constexpr const char* name;
};
```

#### `MethodReflectionData`

```c++
struct MethodReflectionData {
	const char* Name = "";
	const char* ReturnType = "";
	const char* Parameters = "";
	const char* Attributes = "{}";
	nlohmann::json AttributesJSON; /// Optional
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
	const char* Attributes = "{}";
	std::vector<EnumeratorReflectionData> Enumerators; /// This will change from vector to a better array. See [[TODO]]
	std::type_index TypeIndex;
};
```

TODO