Import numerical modules with `import name` or `tol name`. These examples and contracts describe the 0.15.5 APIs.

| Module | Use it for | Where to look |
| --- | --- | --- |
| `numc` | Float64 tensors, broadcasting, reductions, explicit matrix products, and dense solves. | [Array API overview](https://github.com/Saxermi/Arda#numc-dense-arrays-and-linear-algebra) · [Tensor example](https://github.com/Saxermi/Arda/blob/main/examples/tensors.arda) |
| `linalg` | Reusable dense LU, QR, and Cholesky factors, plus LAPACK-backed decompositions. | [Linear algebra contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/linear-algebra.md) · [Factorization example](https://github.com/Saxermi/Arda/blob/main/examples/factorizations.arda) |
| `sparse` | COO assembly, CSR algebra, Matrix Market I/O, and CG/PCG. | [Sparse contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/sparse-matrices.md) · [Sparse example](https://github.com/Saxermi/Arda/blob/main/examples/moria.arda) |
| `linop`, `complex` | Structured matrix operators and complex scalar arithmetic. | [Structured computing contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/structured-computing.md) · [Structured operators example](https://github.com/Saxermi/Arda/blob/main/examples/structured_computing.arda) |
| `special`, `numerics` | Real Gamma, Beta, Bessel and error functions, bracketed roots, adaptive integration, and interpolation. | [Mathematical library contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/mathematical-library.md) · [Numerical example](https://github.com/Saxermi/Arda/blob/main/examples/mathematical_library.arda) |
| `random`, `stats` | Seeded PCG32 sampling, descriptive statistics, streaming moments, and probability functions. | [Sampling and statistics contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/random-and-statistics.md) · [Sampling example](https://github.com/Saxermi/Arda/blob/main/examples/random_statistics.arda) |
| `calc`, `ode` | Sampled quadrature, FFT, Runge–Kutta integration, and optional LAPACK routines. | [Integration contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/integration-and-odes.md) · [Calculus example](https://github.com/Saxermi/Arda/blob/main/examples/calculus.arda) |
| `ad`, `opt` | Scalar reverse-mode differentiation, vector optimizer updates, and L-BFGS or derivative-free optimization. | [Differentiation and optimization contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/optimization-and-ad.md) · [Learning example](https://github.com/Saxermi/Arda/blob/main/examples/learning.arda) |
| `high` | Iterative solvers, matrix-free Cartesian Poisson, and selected tensor operations. | [Solver overview](https://github.com/Saxermi/Arda#high-structured-and-high-dimensional-numerical-methods) · [High-dimensional example](https://github.com/Saxermi/Arda/blob/main/examples/highdim.arda) |
| `mathdoc` | LaTeX, assumptions, algorithms, and shape-based costs for supported callables. | [AMDE guide](https://github.com/Saxermi/Arda/wiki/AMDE) · [Query contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/mathdoc.md) |

Utility modules include `math`, `text`, `time`, `collections`, and `io`. The `math` module exposes selected scalar builtins and `pi`. Use `special` for Gamma, Bessel, and related functions.

## Choose a build

The portable build supports dense LU, QR, and Cholesky, sparse operations, and the scalar numerical library. LAPACK enables `linalg.svd`, `pinv`, `rank`, `cond`, `eigh`, `eig`, and `rsvd`. CBLAS is separately selectable for dense matrix multiplication. Inspect `numc.backend()` and `calc.backend()` to confirm which backends your executable uses. [Build commands](https://github.com/Saxermi/Arda/wiki/Quickstart#optional-blas-and-lapack)
