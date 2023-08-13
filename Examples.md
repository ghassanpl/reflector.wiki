# JSON Serialization

<table>
<thead>
<tr><td> Running... </td> <td> Outputs... </td></tr>
</thead>
<tbody>
<tr>
<td>

```c++
	#include "example.h.mirror"

	RClass();
	struct SimpleStruct {
		RBody();

		RField();
		string Name;

		RField();
		int Age;

		RField();
		string Address;
	};

	void example() {
		json j = SimpleStruct { "Joe", 15, "Joe Street" };
		cout << j.dump();
	}

```

</td>

<td style="vertical-align: top">

```json
{
	"Name": "Joe",
	"Age": 15,
	"Address": "Joe Street"
}
```
</td>
</tr>
</tbody>
</table>

<!--

# This example was very outdated, removed it for now. Have some test code instead.

```c++
#pragma once

#include <string>

#include "tests.h.mirror"

namespace inns
{
	RClass(Namespace = inns);
	class ClassType : public Reflector::Reflectable
	{
		RBody();

		/// The following members are public:

		RField(Setter = false);
		int Test = 0;

		RField();
		std::string Test2 = "Hello";

		RField();
		static inline uint8_t StaticField = 5;

		RMethod();
		virtual void Whoop(std::string s0, int arg1, std::string& arg2) const { ; }
		RMethod();
		virtual void Whoop2(std::string s0, int arg1, std::string& arg2) const {}
		
		RMethod();
		int Overloaded() { return 0; }
		RMethod();
		int Overloaded(int a) { return a; }

		RMethod();
		static int WhoopWhoop()
		{
			return 6;
		}

	private:

		RField();
		int mPrivateField = 2;
	};

	RClass(Namespace = inns);
	struct StructType
	{
		RBody();

		RField();
		int Test = 0;

		RField();
		std::string Test2;
	};

	RClass(Namespace = inns);
	struct DeclaredStructType : public Reflector::Reflectable
	{
		RBody();
	};

	RClass(Namespace = inns);
	class DeclaredClassButNotClassType
	{
		RBody();
	};

	RClass(Namespace = inns);
	struct ClassTypeWithNoVirtualMethods : public Reflector::Reflectable
	{
		RBody();
	};
}

REnum();
enum class AnEnum
{
	Blah1 = 20,
	Blah2 = 0,
	Blah3,
	Blo4
};
```

-->