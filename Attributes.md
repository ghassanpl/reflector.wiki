## Class attributes

### `Abstract (bool)`
TODO
### `Singleton (bool)`
TODO

## Field attributes

### `Setter (bool)`
TODO
### `Getter (bool)`
TODO
### `Save (bool)`
TODO
### `Load (bool)`
TODO
### `Serialize (bool)`
TODO
### `OnChange (string)`
TODO
### `Editor (bool)` / `Edit (bool)` 
TODO
### `Private (bool)`
TODO

Implies Getter = false, Setter = false, Editor = false
### `ParentPointer (bool)`
TODO

Implies Editor = false, Setter = false
### `ChildVector<T>`
TODO

See [[artificial methods|Artificial Methods]]
### `Flags (string)` / `FlagGetters (string)`
TODO

## Method attributes

### `SetterFor (string)`
TODO
### `GetterFor (string)`
TODO
### `UniqueName (string)`
This does two things:
1. Enforces that it is the only method in this class with such a name.
1. The method will be exposed to scripts under this name.