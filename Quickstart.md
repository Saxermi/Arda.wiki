## Build on Ubuntu or Debian

Install the C compiler, Make, Git, and Python. The build uses Python to generate embedded library sources. After building, run scripts with the standalone `arda` executable.

```sh
sudo apt install build-essential git python3
git clone https://github.com/Saxermi/Arda.git
cd Arda
make -j
./arda --version
./arda examples/hello.arda
```

## Solve a linear system

Save this as `solve.arda` in the repository root. The program solves $Ax=b$ and computes the residual $Ax-b$.

```arda
import numc as nc

let A = nc.array([[3, 2], [1, 2]])
let b = nc.array([7, 5])
let x = nc.solve(A, b)
print(nc.tolist(x))
print(nc.tolist(nc.matmul(A, nc.reshape(x, [2, 1])) - nc.reshape(b, [2, 1])))
```

```sh
./arda solve.arda
```

```text
[1, 2]
[[0], [0]]
```

`numc.solve` accepts a matrix and a vector. `numc.matmul` expects two rank-two arrays, so the residual calculation reshapes both vectors into columns. [Linear algebra contracts](https://github.com/Saxermi/Arda/blob/main/research/implemented/linear-algebra.md)

## Try the REPL

Run `./arda` without a filename. Use a blank line to finish a block and `:quit` to exit.

## Optional BLAS and LAPACK

The default build uses portable kernels. Enable both external backends for CBLAS matrix multiplication and LAPACK-backed SVD and eigensolvers.

```sh
sudo apt install libblas-dev liblapack-dev
make -j BLAS=1 LAPACK=1
./arda examples/eigenpairs.arda
```

Run `make -j` again to select the portable configuration. Each configuration has its own build directory. [Build options and local tests](https://github.com/Saxermi/Arda#quick-start-ubuntulinux)
