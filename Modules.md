Import numerical modules with `import name`. Use the module that matches your data layout and read the linked contract for supported types and any backend requirements.

| Module | Use it for | Where to look |
| --- | --- | --- |
| `numc` | Float64 tensors, broadcasting, reductions, explicit matrix products, and dense solves. | [Array API overview](https://github.com/Saxermi/Arda#numc-dense-arrays-and-linear-algebra) |
| `linalg` | Reusable dense LU, QR, and Cholesky factors, plus LAPACK-backed decompositions. | [Linear algebra contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/linear-algebra.md) |
| `sparse` | COO assembly, CSR algebra, Matrix Market I/O, and CG/PCG. | [Sparse contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/sparse-matrices.md) |
| `linop`, `complex` | Structured matrix operators and complex scalar arithmetic. | [Structured computing contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/structured-computing.md) |
| `special`, `numerics` | Real Gamma, Beta, Bessel and error functions, bracketed roots, adaptive integration, and interpolation. | [Mathematical library contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/mathematical-library.md) |
| `random`, `stats` | Seeded PCG32 sampling, descriptive statistics, streaming moments, and probability functions. | [Sampling and statistics contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/random-and-statistics.md) |
| `calc`, `ode` | Sampled quadrature, FFT, Runge–Kutta integration, and optional LAPACK routines. | [Integration contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/integration-and-odes.md) |
| `ad`, `opt` | Scalar reverse-mode differentiation, vector optimizer updates, and L-BFGS or derivative-free optimization. | [Differentiation and optimization contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/optimization-and-ad.md) |
| `high` | Iterative solvers, matrix-free Cartesian Poisson, and selected tensor operations. | [Solver overview](https://github.com/Saxermi/Arda#high-structured-and-high-dimensional-numerical-methods) |
| `tensor` | Typed tensors, strides and read-only mappings of tensor files. | [Typed tensor and file contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/typed-tensors.md) |
| `solver` | Krylov solvers and residual verification for documented explicit and structured operators. | [Solver contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/aule-solvers.md) |
| `pde` | Cartesian heat, wave, advection–diffusion and Poisson problems. | [PDE schemes and stability limits](https://github.com/Saxermi/Arda/blob/main/research/implemented/ulmo-simulation.md) |
| `compute`, `plot` | Budgeted plans, streaming file reductions, SVG plots and VTK export. | [File computation and visualization](https://github.com/Saxermi/Arda/blob/main/research/implemented/beyond-ram.md) |
| `nn`, `sciml` | CPU training, differentiable scientific layers and a small Poisson PINN. | [PINN example](https://github.com/Saxermi/Arda/blob/main/examples/poisson_pinn.arda) |
| `mpi`, `dist` | Optional single-host MPI, row-sharded vectors and CSR, distributed PCG and checkpoint restart. | [MPI scope and contracts](https://github.com/Saxermi/Arda/blob/main/docs/ANCALAGON_HPC.md) |
| `mathdoc` | LaTeX, assumptions, algorithms, and shape-based costs for supported callables. | [AMDE guide](https://github.com/Saxermi/Arda/wiki/AMDE) · [Query contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/mathdoc.md) |

Utility modules include `math`, `text`, `time`, `collections`, and `io`. The `math` module exposes selected scalar builtins and `pi`. Use `special` for Gamma, Bessel, and related functions.

## Choose a build

The portable build supports dense LU, QR, and Cholesky, sparse operations, and the scalar numerical library. LAPACK enables `linalg.svd`, `pinv`, `rank`, `cond`, `eigh`, `eig`, and `rsvd`. CBLAS is separately selectable for dense matrix multiplication. Inspect `numc.backend()` and `calc.backend()` to confirm which backends your executable uses. [Build commands](https://github.com/Saxermi/Arda/wiki/Developing-Arda#choose-local-checks)

## Choose a representation

- Use `numc.array` for small dense Float64 calculations and dense factorizations.
- Use canonical CSR for sparse matrices and structured `linop` operators when the structure avoids materializing a matrix.
- Use typed views or mapped tensors when an operation supports the layout. Check planner eligibility separately for strided and packed inputs.
- Use a file-aware operation and an explicit workspace budget for data larger than the intended in-memory working set. See the [measured workload sizes](https://github.com/Saxermi/Arda/blob/main/docs/reviews/evidence/results/release-validation.md).

Use [Quickstart](https://github.com/Saxermi/Arda/wiki/Quickstart) for complete runnable snippets and [Developing Arda](https://github.com/Saxermi/Arda/wiki/Developing-Arda) for build and test commands.
