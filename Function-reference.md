This is the reference for functions that are added to the Lua string library. Note, that like anything else in the string library, these functions can be accessed via the `string.method(s, ...)` syntax, or the much more convenient `s:method(...)` syntax. The method signatures provided will not include the first implied string argument.

## bytes(func)

**Description**  
Iterate through or get all the character codes of the string.

**Parameters**  
`func` (nil): A function that will receive the character codes as its first parameter.

**Returns**  
If `func` is nil, then all the character codes of the string will be returned in a table.

## capitalize()

**Description**  
Makes sure the first character is upper case, and the rest is lower case.

**Returns**  
The capitalised string.

**Example**  
``` lua
("hello world"):capitalize() -- "Hello world"
("HELLO WORLD"):capitalize() -- "Hello world"
```