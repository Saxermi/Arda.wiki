The Arda Mathematical Documentation Engine (AMDE) answers static queries about supported functions. Copy a snippet into a `.arda` file and run it with `./arda`. The query returns a LaTeX fragment you can place inside math delimiters.

| Level | What `getTex(level)` describes |
| --- | --- |
| `0` (default) | A mathematical definition or compact formula. |
| `1` | Intermediate relations, such as the recurrence of a supported loop. |
| `2` | Known assumptions and shape or domain information. |
| `3` | Available native algorithm steps or source-level steps of a user function. |

Missing fields return `mun`. Support depends on the callable and the query.

## Native function

```arda
import numc as nc

print(nc.solve.getTex())
print(nc.solve.getTex(3))
let cost = nc.matmul.getCost({"shape": [3, 2, 4]})
print(cost["flops"], cost["output_bytes"], cost["estimated"])
```

The first line is `Ax=b`. The second describes pivoted LU and triangular solves. The last line is `48 96 nae`. The shape specifies a $3\times2$ times $2\times4$ Float64 product and a $3\times4$ output. The estimate counts arithmetic and modeled buffers from shape metadata. Wall time and process memory require a measurement. [Native queries and cost models](https://github.com/Saxermi/Arda/blob/main/research/implemented/mathdoc.md#shape-based-estimates)

## Straight-line function

```arda
def energy(m, v):
    let speed_squared = v*v
    return 0.5*m*speed_squared

print(energy.getTex(0))
print(energy.getTex(1))
print(energy.getComplexity(), energy.getCost({}))
```

Level 0 expands `speed_squared`; level 1 shows it as an intermediate step. For this function, the current build reports `mun` for complexity and estimates three scalar operations. Other callables can expose fewer fields. Queries do not execute `energy` or supply numerical arguments. [User-function contract](https://github.com/Saxermi/Arda/blob/main/research/implemented/mathdoc.md#user-defined-functions)

## A single range loop

```arda
def square_sum(stop):
    let total = 0
    for i in range(6, stop, -2):
        total = total + i*i
    return total

print(square_sum.getTex(0))
print(square_sum.getTex(1))
print(square_sum.getTex(2))
print(square_sum.getTex(3))
print(square_sum(2), square_sum(6))
```

Level 0 displays a sum. Level 1 describes the accumulator update at each index. Level 2 states the range and numeric assumptions. Level 3 shows the source-level operations. The explicit execution on the last line prints `52 0`. With stop `2`, the indexes are `6` and `4`; with stop `6`, the range is empty and the accumulator retains its initial value.

For the supported pattern, initialize a local scalar accumulator, apply one arithmetic update per iteration, and return that accumulator. Use the native `range` with recognizable bounds and either the default step or a nonzero literal step. AMDE displays products and simple recurrences as well as sums. A mathematical sum can round differently from sequential floating-point updates. Nested loops, dynamic calls within the model, and nonliteral steps yield `mun`. [Range-loop contract and limits](https://github.com/Saxermi/Arda/blob/main/research/implemented/mathdoc.md#single-range-loops)

Compact metadata is collected by default. With `--mathdoc=none`, native descriptors stay available and user-function queries return `mun`. Both modes execute the same program.

## Export a report with a numerical receipt

Use `getTex()` to inspect the mathematical expression before execution.
Use `solver.verify` after execution to recompute the residual criterion.
The report records static documentation and observed numerical metadata
in separate sections.

```arda
import mathdoc as m
import numc as n
import solver as s

let a = n.array([[3, 2], [1, 2]])
let b = n.array([7, 5])
let x = n.solve(a, b)
let receipt = s.verify(a, b, x, {"tol": 1e-12, "bind_problem": true})["verification"]
m.export(n.solve, "solve-report.html", "html",
         {"title":"Verified linear solve","verification":receipt,"require_verified":true})
print(receipt["residual_upper_bound"], receipt["verified"], receipt["schema"])
```

Run in a scratch directory and open `solve-report.html`. The last line
shows the residual upper bound, `nae` for a passing verification, and
schema `2`. The optional schema-2 receipt binds the checked solution to
a supported explicit linear problem. Use a fresh reference when changing
Arda versions. [Report and replay contracts](https://github.com/Saxermi/Arda/blob/main/docs/IMLADRIS_TOOLS.md#versioned-scientific-replay-records)

For project code, `arda doc --json FILE` exposes formulas and metadata
without evaluating the program. `getPlan()` describes a supported plan
and `getCost()` uses the applicable cost model. Report wall time and
process memory from a separate measurement.
