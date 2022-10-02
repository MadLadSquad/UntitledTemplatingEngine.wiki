In this guide we will explain how to write a template

## Prerequisites
You don't need anything other than a file with some content to template as we don't need specific file extensions

## Simple text substitution
To substitute text simply use
```
{{ variable_name }}
```
if a variable is an array or map you can access elements like this
```
{{ array[0] }}
{{ map["key"] }}
```

## Literals and types
We support the following types of literals
1. Integer literals i.e. 1, 2, 3, -1
1. Float literals i.e. 1.5, 0.3, -15.4
1. Boolean literals i.e. true, false
1. String literals i.e. "string1", "string2"(for characters use a string literal)

## For loops
To iterate an array, we use the following syntax
```
{% for it : arr %}
    {{ it }}
{% endfor %}
```
to iterate a map, we use this syntax
```
{% for key, value : map %}
    {{ key }}
    {{ value }}
{% endfor %}
```
you can also iterate predefined ranges like this
```
{% for i : 100 %}
    {{ array[i] }}
{% endfor %}
```
all arguments get printed as a new line and the instructions get replaced with whitespace by default. If you don't want the whitespace you can
easily turn it off by using
```
{{% whitespace_replace false %}}
```
and enable it by setting the variable to `true`

## Control flow
We also have control flow statements

You can use `break` to break out of a loop like this
```
{% for i : arr %}
    {% break %}
{% endfor %}
```
You can use continue to skip to the next iteration in the same way
```
{% for i : arr %}
    {% continue %}
{% endfor %}
```

--- 

Finally you also have access to `goto` statements. First create a section in your file like this
```
{% section "section1" %}
```
and then use `goto` with the name of the section as an argument
```
{% goto "section1" %}
```

## If statements
You can make an if statement in the following way
```
{% if value == "test" %}
    {{ test_val }}
{% elif value == "example" %}
    {{ example_val }}
{% else %}
    {{ fallback_val }}
{% endif %}
```

## Escaping templates
To escape a template use the following syntax
```
{% raw %}
    <your escaped code here>
{ % endraw %}
```

## Calling custom functions
To call a custom function use the following syntax
```
{ % call "function name" "arguments" {{ value_argument }} %}
```

## Math
We also have some math operators you can use:
1. `+` - Addition
1. `-` - Subtraction
1. `/` - Division
1. `*` - Multiplication
1. `^` - Power
1. `%` - Mod
1. `//` - Integer division(performs the same division but casts to int)
1. `==` - Logical equal
1. `||` - Logical OR
1. `&&` - Logical AND
1. `!` - Logical NOT
1. `&` - Bitwise AND
1. `|` - Bitwise OR
1. `~` - Bitwise NOT
1. `^|` - Bitwise XOR
1. `>` - More than
1. `<` - Less than
1. `>=` - More or equal
1. `<=` - Less or equal

Additionally we also provide some math functions by default such as
1. `min`
1. `max`
1. `sqrt`
1. `abs`
1. `sin`
1. `cos`
1. `tan`
1. `acos`
1. `asin`
1. `atan`
1. `cosh`
1. `sinh`
1. `tanh`
1. `acosh`
1. `asinh`
1. `atanh`
1. `exp`
1. `frexp`
1. `ldexp`
1. `log`
1. `log10`
1. `exp2`
1. `ilogb`
1. `logb`
1. `scalbn`
1. `hypot`
1. `ceil`
1. `floor`
1. `fmod`
1. `round`
1. `trunc`

## Utility functions
### String functions
Strings and string literals have the following functions
1. `toUpper` - Converts the string to upper case
1. `toLower` - Converts the string to lower case
1. `find` - Finds a substring, returns the index of the first character if successful or -1 if not found, takes an optional index argument 
to start from a different index
1. `replace` - Finds and replaces an substring, takes an optional index argument to start from a different index, takes an optional number
argument to limit the number of replacements
1. `truncate` - Truncates a string, takes 2 arguments, the number of characters to truncate by and a bool that if true is for back truncation,
or front truncation if false

String truncation removes from the index down or up, for example
```
{ % call truncate "example" 2 true %}
```
results in the string `examp`, while if set to false, produces the string `ample`

Please do note that many of these functions will directly print the new string, to make it change the passed string, you can pass true as 
the last parameter, to make the function get the string as a reference. This will not print the new string

For functions such as `find` and replace `rfind` and `rreplace` exist that do the same operation but iterate the string in reverse

### Arrays
Since strings inherit from arrays these members are also available for strings
1. `front` - returns the first element
1. `back` - returns the last element
1. `size` - returns the size of the array, for strings returns the length and can be supplied with an additional argument of `true` for UTF-8
1. `find` - Finds a value and returns its index, or -1 if not found

### Other
You can use the `random` function to get a random integer
