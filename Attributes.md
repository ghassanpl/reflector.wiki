## Class attributes

### `Abstract (bool)`
### `Singleton (bool)`

## Field attributes

### `Setter (bool)`
### `Getter (bool)`
### `OnChange (string)`
### `Editor (bool)` / `Edit (bool)` 
### `Private (bool)`
Implies Getter = false, Setter = false, Editor = false
### `ParentPointer (bool)`
Implies Editor = false, Setter = false
### `ChildVector<T>`
See [[artificial methods|Artificial Methods]]
### `Flags (string)` / `FlagGetters (string)`

## Method attributes

### `SetterFor (string)`
### `GetterFor (string)`
### `UniqueName (string)`
This does two things:
1. Enforces that it is the only method in this class with such a name.
1. The method will be exposed to scripts under this name.