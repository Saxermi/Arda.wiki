## Build the portable executable

On Ubuntu or Debian, install a C compiler, Make, Git and Python 3.11 or newer. Python is used by the tools and source generators. The built executable runs a standalone Arda script directly. These commands were checked at `ae6be1d` on the public branch.

```sh
sudo apt install build-essential git python3
git clone https://github.com/Saxermi/Arda.git
cd Arda
python3 --version
make -j2
./arda --version
printf '%s\n' 'print("Hello, Arda!")' > hello.arda
./arda hello.arda
```

The portable build works without a GPU, BLAS or MPI. Use `make -j1` to reduce peak build load if needed. Run trusted scripts only. The standalone runtime lets scripts access files with the process's permissions. [Build and runtime notes](https://github.com/Saxermi/Arda#quick-start-ubuntulinux)

## Solve and verify a linear system

Save this as `solve.arda`. The solver computes a candidate for `Ax=b`. The verifier independently checks its residual against the stated tolerance.

```arda
import numc as n
import solver as s

let a = n.array([[3, 2], [1, 2]])
let b = n.array([7, 5])
let x = n.solve(a, b)
let checked = s.verify(a, b, x, {"tol": 1e-12})["verification"]

print("Solution:", n.tolist(x))
if checked["verified"]:
    print("Verification passed")
else:
    raise {"code": "verification", "message": "residual exceeded tolerance"}
```

```sh
./arda check solve.arda
./arda solve.arda
```

Expect `Solution: [1, 2]` and `Verification passed`. `check` compiles the script without running it or resolving imports. The second command runs it.

## Simulate and plot heat diffusion

Save this as `diffusion.arda` and execute it from a scratch directory. The interior temperature starts as a sine mode. Both boundaries are held at zero. The program checks the final state against the analytic solution and exports the final profile with Arda's own plotter.

```arda
import ad
import numc as n
import pde
import plot
import tensor as t

let pi = 3.141592653589793
let dx = 1.0 / 64
let initial = n.sin(pi * n.linspace(dx, 1 - dx, 63))
let grid = pde.grid([63], dx, "dirichlet")
let result = pde.heat(grid, initial, 0.05, 0.5, 1.0 / 1024)
let reference = ad.exp(-0.05 * pi * pi * 0.5) * initial
let relative_error = n.norm(result["solution"] - reference) / n.norm(reference)
if relative_error > 0.001:
    raise {"code":"verification", "message":"diffusion error exceeded 0.001"}

print("CFL:", result["cfl"], "relative L2 error:", relative_error)
t.save("temperature.atn", t.array(n.tolist(result["solution"]), "float64"))
plot.svg("line", "temperature.atn", "temperature.svg")
```

```sh
repo=$PWD
scratch=$(mktemp -d)
(cd "$scratch" && "$repo/arda" "$repo/diffusion.arda")
printf 'Open %s/temperature.svg\n' "$scratch"
```

The CFL value is `0.4`. The x-axis of the SVG shows interior node indices starting at zero. The example writes both files in the scratch directory. [PDE methods](https://github.com/Saxermi/Arda/blob/main/research/implemented/ulmo-simulation.md) · [SVG options](https://github.com/Saxermi/Arda/blob/main/research/implemented/beyond-ram.md#0213--svg-and-vtk-exports)

## Explore and install

Run `./arda repl` for an interactive session. Enter `:quit` to exit. Then try the [MathDoc guide](https://github.com/Saxermi/Arda/wiki/AMDE) or the [Developer guide](https://github.com/Saxermi/Arda/wiki/Developing-Arda) for optional backends and a relocatable installation.
