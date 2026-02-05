# Cell Problems for Periodic Homogenization (FreeFEM)

Solves the **cell problems** arising in the periodic homogenization of the diffusion equation with a heterogeneous microstructure.

## Mathematical Setting

Consider the diffusion equation with rapidly oscillating coefficients:

```
-div( a(x/eps) * grad(u_eps) ) = f   in Omega
```

where `a(y)` is Y-periodic with unit cell `Y = [0,1]^2`. As `eps -> 0`, the solution `u_eps` converges to the homogenized solution `u_0` satisfying:

```
-div( A* grad(u_0) ) = f   in Omega
```

The constant effective matrix `A*` is determined by solving **cell problems** on Y.

### Cell Problem (j = 1, 2)

Find `chi_j : Y -> R`, Y-periodic, with zero mean, such that:

```
-div_y( a(y) (grad_y(chi_j) + e_j) ) = 0   in Y
```

### Homogenized Coefficients

```
A*_ij = (1/|Y|) * int_Y a(y) (delta_ij + d(chi_j)/dy_i) dy
```

## Microstructure

The unit cell contains a **circular inclusion** of radius `R` centered at `(0.5, 0.5)`:

- **Matrix phase** (outside circle): diffusivity `aM = 1.0`
- **Inclusion phase** (inside circle): diffusivity `aI = 10.0`

## Files

| File | Description |
|------|-------------|
| `step1_mesh.edp` | Unit cell mesh generation and visualization |
| `step2_cell_problems.edp` | Formulation and solution of both cell problems |
| `step3_homogenized_coefficients.edp` | Computation of the homogenized matrix A* with bounds |
| `cell_problem_complete.edp` | Complete solver with parameter study over inclusion radius |

## Usage

Run any script with FreeFEM++:

```bash
FreeFem++ step1_mesh.edp
FreeFem++ step2_cell_problems.edp
FreeFem++ step3_homogenized_coefficients.edp
FreeFem++ cell_problem_complete.edp
```

The recommended approach is to study the step-by-step files first, then use `cell_problem_complete.edp` for production runs.

## Parameters

All scripts share these configurable parameters at the top:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `R` | 0.3 | Inclusion radius |
| `aM` | 1.0 | Matrix diffusivity |
| `aI` | 10.0 | Inclusion diffusivity |
| `nOuter` | 40 | Mesh points per outer edge |
| `nCircle` | 60 | Mesh points on the circle |

## Output

The complete script prints:
- Mesh statistics
- Cell corrector norms
- The full 2x2 homogenized matrix `A*`
- Symmetry check (`|A*_12 - A*_21|`)
- Voigt and Reuss bounds verification
- Parameter study table: `A*_11` vs radius `R`

## References

- Cioranescu, D. & Donato, P. *An Introduction to Homogenization*. Oxford University Press, 1999.
- Bensoussan, A., Lions, J.-L. & Papanicolaou, G. *Asymptotic Analysis for Periodic Structures*. AMS Chelsea, 2011.
- Allaire, G. *Shape Optimization by the Homogenization Method*. Springer, 2002.
- FreeFEM documentation: https://doc.freefem.org/
