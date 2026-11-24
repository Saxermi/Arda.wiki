Arda uses indented blocks and dynamic types. Finish a block header with `:` and indent its body with spaces. Use `#` for comments. You can mix English and Elvish-inspired keyword spellings in the same program.

| Purpose | English spelling | Arda spelling |
| --- | --- | --- |
| Declare a name | `let` | `esta` |
| Define and return from a function | `def` or `fn`, `return` | `caro`, `nan` |
| Branch | `if`, `else` | `qui`, `ai` |
| Loop | `for`, `while` | `an`, `tenna` |
| Import and print | `import`, `print` | `tol`, `pedo` |
| Booleans and null | `true`, `false`, `nil` | `nae`, `law`, `mun` |
| Define a class | `class` | `nost` |

## Functions and loops

```arda
def sum_squares(n):
    let total = 0
    for i in range(n):
        total = total + i*i
    return total

print(sum_squares(5))
print(range(6, 0, -2))
```

```text
30
[6, 4, 2]
```

The stop value of `range(start, stop, step)` is exclusive for either direction. `range(n)` starts at zero with step one. The builtin creates a list and permits up to one million elements.

## Values and collections

Arda uses checked signed 64-bit integers and double-precision floating-point numbers. Strings are UTF-8 and index Unicode code points. Use lists for general collections, maps for string-keyed values, and `numc.array` for Float64 tensors. Indexing starts at zero.

```arda
let values = [2, 4, 8]
let run = {"samples": len(values), "first": values[0]}
print(run["samples"], run["first"])
```

This prints `3 2`.

## Imports

Use `import numc as nc` for a standard module or `import "helpers.arda" as helpers` for a local file. A local module path is resolved relative to the importing script. Access exports with a dot, for example `helpers.residual`.

For closures, comprehensions and other language features, see the project examples. [Language overview](https://github.com/Saxermi/Arda#language-identity) · [Language and numerical examples](https://github.com/Saxermi/Arda/tree/main/examples) · [Module guide](https://github.com/Saxermi/Arda/wiki/Modules)
