Arda uses indented blocks and dynamic types. Finish a block header with `:` and indent its body with spaces. Use `#` for comments. Use English keywords such as `let`, `def`, `for`, and `import`.

## Functions and loops

```arda
def sum_squares(n):
    let total = 0
    for i in range(n):
        total = total + i*i
    return total

print(sum_squares(5))
print([i for i in range(6, 0, -2)])
```

```text
30
[6, 4, 2]
```

The stop value of `range(start, stop, step)` is exclusive for either direction. `range(n)` starts at zero with step one. Ranges represent integer sequences lazily. Iterate over the range to avoid building a list. The list comprehension above materializes only the three values that it prints.

## Values and collections

Arda uses checked signed 64-bit integers and binary64 floating-point numbers. Decimal source literals use a locale-independent decimal point and round to nearest even. Use `text.format_float64` or `text.parse_float64` for machine-readable round trips. Strings are UTF-8 and index Unicode code points. Use lists for general collections, maps for string-keyed values, and `numc.array` for Float64 tensors. Indexing starts at zero.

```arda
let values = [2, 4, 8]
let run = {"samples": len(values), "first": values[0]}
print(run["samples"], run["first"])
```

This prints `3 2`.

## Precedence and errors

Word `not` binds below comparisons and above `and`. The symbolic `!` operator is tight. Use parentheses to disambiguate mixed boolean expressions. Express a comparison chain explicitly, for example `0 < x and x < 1`.

```arda
let x = 0.5
if 0 < x and x < 1:
    print("inside interval")
try:
    raise {"code": "domain", "message": "example input rejected"}
catch error:
    print(error["code"])
```

The output is `inside interval` followed by `domain`. Use `arda check FILE` to check source before execution. An error from a module initializer leaves that module failed in the current VM. A fresh VM can retry it.

## Imports

Use `import numc as nc` for a standard module or `import "helpers.arda" as helpers` for a local file. A local module path is resolved relative to the importing script. Access exports with a dot, for example `helpers.residual`. Bare names select standard modules before local files. Quoted `pkg:` imports refer to verified package snapshots. [Project imports and locks](https://github.com/Saxermi/Arda/blob/main/docs/IMLADRIS_TOOLS.md)

For closures, comprehensions and other language features, see the project examples. [Language overview](https://github.com/Saxermi/Arda#language-identity) · [Module guide](https://github.com/Saxermi/Arda/wiki/Modules)

## Easter egg

The interpreter also accepts Elvish-inspired keyword aliases. This tiny program prints `Hello, Arda!`.

```arda
pedo("Hello, Arda!")
```

For a longer illustration, see the [original greeting example](https://github.com/Saxermi/Arda/blob/main/examples/hello.arda).
