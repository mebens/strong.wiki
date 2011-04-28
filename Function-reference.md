This is the reference for functions that are added to the Lua string library. Note, that like anything else in the string library, these functions can be accessed via the `string.method(s, ...)` syntax, or the much more convenient `s:method(...)` syntax. The method signatures provided will not include the first implied string argument.

## bytes(all)

**Description**  
Iterate through or get all the character codes of the string.

**Parameters**  
`all` (false): Whether or not to return all the character codes in a table.

**Returns**  
If `all` is true, then all the character codes of the string will be returned in a table. Otherwise the function will return the necessary iterator information for a `for` loop.

**Example**  
``` lua
for b in s:bytes() do print(b) end
```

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

## chars()

**Description**  
Iterates through all the characters in the string.

**Returns**  
The necessary information for a `for` loop.

**Example**  
``` lua
s = ""
for c in ("Hello"):chars() do s = s .. c .. " " end
-- s == "H e l l o "
```

## chomp(sep)

## lines(sep, all)

## lines(all)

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