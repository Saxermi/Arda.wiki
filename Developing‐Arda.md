Start with the [Quickstart](https://github.com/Saxermi/Arda/wiki/Quickstart). This page covers local development, numerical regressions and embedding. Commands assume you are at the source checkout root. Keep tests local under the [contribution policy](https://github.com/Saxermi/Arda/blob/main/CONTRIBUTING.md).

## Find the code

| Area | Entry points |
| --- | --- |
| Source and bytecode | [Lexer, parser, compiler and VM](https://github.com/Saxermi/Arda/tree/main/src) |
| Standard modules | [Arda library sources](https://github.com/Saxermi/Arda/tree/main/lib) and [native module implementation](https://github.com/Saxermi/Arda/tree/main/src) |
| Numerical contracts | [Implemented research notes](https://github.com/Saxermi/Arda/tree/main/research/implemented) and [API inventory](https://github.com/Saxermi/Arda/blob/main/docs/reviews/STABLE_API_0.29.md) |
| Consumers and tests | [Public C header](https://github.com/Saxermi/Arda/blob/main/include/arda.h), [Python adapter](https://github.com/Saxermi/Arda/tree/main/python), [tests](https://github.com/Saxermi/Arda/tree/main/tests) and [examples](https://github.com/Saxermi/Arda/tree/main/examples) |

## Choose local checks

```sh
make -j2
make test check-generated
make test-host test-install
make sanitize
```

The relocatable install check exercises CLI, C and Python consumers outside the source checkout. For numerical references, use a Python environment with the [optional dependencies](https://github.com/Saxermi/Arda/blob/main/requirements-dev.txt) and run `make test-reference`. The test output identifies checks that require an optional provider. If you change an embedded module, edit its source under `lib/` and rebuild before running `make check-generated`.

Optional build configurations use separate build directories:

```sh
make -j2 OPENMP=1 test
make -j2 BLAS=1 LAPACK=1 test
make -j2 MPI=1 test-mpi
```

BLAS/LAPACK require matching headers and libraries. MPI needs a working `mpicc` and launcher such as `mpirun`. Existing MPI qualification covers selected single-host runs. Use plain `make -j2 arda` to select the portable executable again.

## Diagnose a script

Save this as `sample.arda`.

```arda
def square(x):
    return x * x

print(square(3))
```

```sh
./arda check --json sample.arda
./arda fmt --check sample.arda
./arda doc sample.arda
./arda profile --json sample.arda
./arda debug sample.arda
```

`check` and `doc` are static. `fmt --check` reports formatting differences through its exit status. `profile` runs the program. The interactive debugger can stop at entry or at a line supplied with `--break`. See the [CLI, debugger and project guide](https://github.com/Saxermi/Arda/blob/main/docs/IMLADRIS_TOOLS.md).

For a numerical regression, record the Arda version, backend, worker setting, input shape and dtype, tolerance and observed error. Reduce the case to a small reproducer and compare it with an analytic result, NumPy, or SciPy where appropriate. Use `--gc-stress` for ownership and lifetime cases. For performance comparisons, record matched numerical accuracy and separate setup time, kernel time and process RSS.

## Install and embed

```sh
prefix=$(mktemp -d)
make install PREFIX="$prefix"
"$prefix/bin/arda" --version
```

The prefix includes the CLI, C header, static and shared libraries, Python adapter and companion tools. Use the same install prefix for a runtime and its tools. The C ABI uses version 1. Serialize calls per VM, check status and retain or release handles according to ownership. The C host opts in to file I/O when it needs it. Consult the [embedding guide](https://github.com/Saxermi/Arda/blob/main/docs/EARENDIL_INTEROP.md) for buffer leases and callbacks. The standalone CLI runs with the caller's permissions.

## Before a release

Build from a clean archive. Check the runtime version, matching headers and tools, the advertised install prefix, and the exported ABI. Record archive and artifact checksums for the exact revision. The [release gate](https://github.com/Saxermi/Arda/blob/main/docs/reviews/RELEASE_GATE.md) records the scope and outstanding qualification.
