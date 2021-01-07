Functions in PRSE are formatted as follows:  

```cpp
function Name (param_1: type, ...): return_type {
    // Function body
}
```  
Where `...` represents 0 or more additional parameters. You may also define functions with no parameters listed.  

Each parameter defined in a function must have a type attached to it. For instance:  
```cpp
function foo (bar: int, baz: double): string {
    return "";
}
```  

You may alternatively use the keyword `func` in place of `function`.  

Function return types support all primitive types.