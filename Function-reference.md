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

## chars(func)

**Description**  
Iterates through all the characters in the string, passing each one to `func`.

**Parameters**  
`func`: A function that will receive each character.

**Example**  
``` lua
s = ""
("Hello"):chars(function(c) s = s .. c .. " " end)
-- s == "H e l l o "
```

## chomp(sep)

## eachLine(func)

## eachLine(sep, func)

## endWith(suffix)

## includes(pat)

## insert(index, other)

## isLower()

## isUpper()

## ljust(int, padstr)

## lstrip()

## next()

## rjust(int, padstr)

## rstrip()

## split(pat, plain)

## squeeze(other)

## startsWith(prefix)

## strip()

## swapcase()