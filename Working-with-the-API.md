We have 2 APIs, the C++ and the C API. Both are explained in this page.

# C++ API
The C++ API is part of the `Generator.hpp` header. Most functionality is contained under the `UTTE::Generator` class, which is used to parse a document.

## Loading a document
To load a document, initialise the `UTTE::Generator` class using the default constructor, then call the `loadFromFile` or `loadFromString` functions like this:
```cpp
UTTE::Generator generator{};
generator.loadFromFile("test.tmpl", true, U'?');
```
The `loadFromFile` and `loadFromString` functions both have the same signature. They receive a string which will be the file location or the buffer to be used. They also take 2 default arguments:
1. bReplaceInvalidCharacters - Whether to replace invalid Unicode characters. Set to false by default
1. replaceInvalid - The character to replace invalid characters with. Set to `U'?'` by default

Both of these functions return an `InitialisationResult` struct, which looks like this:
```cpp
enum InitialisationResult
{
    UTTE_INITIALISATION_RESULT_SUCCESS = 0,
    UTTE_INITIALISATION_RESULT_INVALID_UTF8 = 1,
    UTTE_INITIALISATION_RESULT_INVALID_FILE = 2,
};
```
It is used to check if there were any errors when trying to initialise the generator.

## Parsing a document
Once a document is loaded, you can parse it with the `parse` member function. It returns a struct of type `ParseResult`, which looks like this:
```cpp
struct ParseResult
{
    ParseResultStatus status;
    const std::string* result;

    Variable _internalBuffer;
};
```
The resulting string is the `result` member, which is a pointer to an `std::string`. 

The `status` member is of type `ParseResultStatus`, which looks like this:
```cpp
enum ParseResultStatus
{
    UTTE_PARSE_STATUS_SUCCESS = 0,
    UTTE_PARSE_STATUS_OUT_OF_BOUNDS = 1,
    UTTE_PARSE_STATUS_INVALID_FUNCTION = 2,
    UTTE_PARSE_STATUS_EXPECTED_TERMINATION = 3,
};
```
It can be used to do error checking.

Finally, the `_internalBuffer` variable contains rubbish intermediate internal data. You should not use it.

## Adding additional variables and functions
You can add additional variables and functions by calling the `pushVariable` and `pushFunction` members, respectively.

### Variables
The `pushVariable` function takes a constant reference to a `Variable` struct and a name for the variable. The `Variable` struct looks like this:
```cpp
struct Variable
{
    std::string value;
    VariableTypeHint type = UTTE_VARIABLE_TYPE_HINT_NORMAL;
    bool _internalBoolComment = false;
};
```
Its members are the following:
1. `value` - The value of the variable
1. `VariableTypeHint` - A hint to the type of the variable
1. `_internalBoolComment` - Whether to treat the variable like a comment. Do not use

The `VariableTypeHint` enum looks like this:
```cpp
enum VariableTypeHint
{
    UTTE_VARIABLE_TYPE_HINT_NORMAL = 0,
    UTTE_VARIABLE_TYPE_HINT_ARRAY = 1,
    UTTE_VARIABLE_TYPE_HINT_MAP = 2,
    UTTE_VARIABLE_TYPE_HINT_FUNCTION = 3,
};
```
A variable set to `UTTE_VARIABLE_TYPE_HINT_NORMAL` is a simple string.

---

The `pushVariable` function also returns a reference to a `Function` struct, which was pushed to the function registry, as variables are treated as functions.

The `Function` struct looks like this:
```cpp
struct Function
{
    std::string name;
    std::function<Func> function = [](std::vector<Variable>&, UTTE::Generator*) -> Variable{ return {}; };
};
```
The `name` member is the name of the function, while the `function` member is the actual function pointer to be called. It is of type `std::function<Func>`, where `Func` is a type definition of `Variable(std::vector<Variable>&, UTTE::Generator*)`.

Tip: If you want to change the value of a variable from a custom function, use the `UTTE_VARIABLE_SET_NEW_VAL` macro like this:
```cpp
UTTE_VARIABLE_SET_NEW_VAL(key, a, a.first, UTTE_VARIABLE_TYPE_HINT_NORMAL);
```
In this example, the arguments are like this:
1. `key` - The `Function&` returned by `pushVariable`
1. `a` - A struct to pass to the internal lambda through the capture, in this case an `std::pair`
1. `a.first` - The new value of the variable
1. `UTTE_VARIABLE_TYPE_HINT_NORMAL` - The new type of the variable

### Functions
Functions can be added by calling the `pushFunction` function. It takes a constant reference to a `Function` struct and returns a reference to itself, but in the function registry.

## Updating arbitrary variables and functions
Generally, it's preferable to keep references to the values returned by `pushVariable` and `pushFunction`, but sometimes it's not possible. The `setVariable` and `setFunction` members of `Generator` can be used to update a function or variable from a name.

They both return void and their first argument is the name of the function or variable as a string. The second argument is a `const Variable&` or a `const std::function<Func>&`, for `setVariable` and `setFunction` respectively.

## Creating arrays and maps
To push array and map variables to the generator, use the `makeArray` and `makeMap` static member functions of the `Generator` class. They take a `const std::vector<std::string>&` and `const std::map<std::string, std::string>&` respectively and both return a `Variable` struct that can be used directly with `pushVariable`

# C API
Coming soon!