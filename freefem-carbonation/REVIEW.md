# Code Review: FreeFEM++ Cell Problems for Concrete Carbonation

## Overview

Three FreeFEM++ scripts implement periodic homogenization cell problems for a
three-phase concrete carbonation model (solid/water/air). This review identifies
bugs, physics issues, and design improvements. Corrected versions are provided
alongside the originals.

---

## Critical Bugs

### 1. Invalid FreeFEM++ function syntax (cell_domain.edp) -- WON'T COMPILE

The original uses C++-style function definitions:

```cpp
func real rr(real xx, real yy) { return sqrt((xx-cx)^2 + (yy-cy)^2); }
func real isSolid(real xx, real yy) { ... }
```

FreeFEM++ does **not** support user-defined functions with typed arguments.
The valid syntax uses implicit `(x, y)`:

```cpp
func rr = sqrt((x - cx)^2 + (y - cy)^2);
func isSolid = (rr <= Rsolid) ? 1.0 : 0.0;
```

Or macros for parameterized expressions:

```cpp
macro rr(xx, yy) (sqrt((xx-cx)^2 + (yy-cy)^2)) //
```

**Fix:** Rewrote all functions as `func` expressions using implicit `(x, y)`.

### 2. Filename mismatch causes include failure

- The header says `cell_domain.edp`
- The closing comment says `cell_domain2.edp`
- The solver does `include "cell_domain2.edp"`

If the file is saved as `cell_domain.edp`, the include fails at runtime.

**Fix:** Unified all names to `cell_domain.edp`.

### 3. Double-include in run_all_simulations.edp -- RUNTIME ERROR

```cpp
include "cell_domain2.edp"       // First include
include "cell_problems_solver.edp"  // This also includes cell_domain2.edp
```

This causes all variables (mesh, FE spaces, etc.) to be defined twice, producing
redefinition errors.

**Fix:** Removed the redundant include. Only the solver is included from the
runner script.

### 4. Silent volume fraction corruption on Rwater fallback

When `Rwater > 0.5`, the original silently sets `Rwater = 0.48`, which changes
the water and air volume fractions without updating any targets or warnings.

**Fix:** Changed to `assert(Rwater <= 0.5)` with an error message. If the
geometry can't fit, the user must adjust the volume fractions explicitly.

---

## Physics Issue: Henry's Law Coupling Not Implemented

The original comments and variable names claim Cell Problem 2 models "CO2 in
pore water coupled to air via Henry's law." However, the actual variational form
is structurally identical to the other cell problems -- just with a different
diffusion coefficient restricted to the water phase. There is **no interface
coupling term**.

True Henry's law homogenization requires an interface condition at the air-water
boundary:

```
c_water(interface) = H * c_air(interface)
```

where H is the dimensionless Henry constant. This could be implemented via:

1. A single cell problem defined on both air and water regions simultaneously,
   with a transmission/jump condition at the interface (requires interface mesh
   markers and penalty or Lagrange multiplier terms).

2. An iterative scheme alternating between air and water subproblems with
   interface data exchange.

The corrected scripts honestly label Cell Problem 2 as "independent" and include
a prominent note about the missing coupling.

---

## Design Improvements in Corrected Scripts

| Issue | Original | Corrected |
|-------|----------|-----------|
| Function syntax | `func real f(real x, real y)` (invalid) | `func f = ...` (valid FreeFEM++) |
| Filename consistency | Mixed `cell_domain.edp` / `cell_domain2.edp` | Unified to `cell_domain.edp` |
| Double include | `cell_domain2.edp` included twice | Included once via solver |
| Rwater fallback | Silent `Rwater = 0.48` | Hard `assert` with error message |
| Diffusion coeff FE space | P1 in domain, P0 in solver (inconsistent) | P0 everywhere (correct for discontinuous coefficients) |
| `wait=true` in plots | Blocks in batch/headless mode | `wait=false` for batch compatibility |
| Output format | Human-readable only | Added `cell_results.csv` for downstream parsing |
| Henry's law claim | Claimed but not implemented | Honestly labeled as independent |
| Epsilon tolerance `epsR` | Added to radius comparisons (unnecessary) | Removed; strict inequalities used |
| Verbose output | Excessive redundant prints | Streamlined; key information preserved |

---

## Mesh Resolution Concern

The water annulus width is `Rwater - Rsolid ≈ 0.033`. With `Ncell = 120` the
mesh spacing is `h = 1/120 ≈ 0.0083`, giving only ~4 elements across the water
film. This is marginal for P1 accuracy. Consider:

- Increasing `Ncell` to 200+ (gives ~6-7 elements across the film)
- Using adaptive mesh refinement near the phase interfaces
- Using P2 elements for better accuracy at the same mesh density

---

## File Inventory

| File | Purpose |
|------|---------|
| `cell_domain.edp` | Domain definition, mesh, phase indicators, parameters |
| `cell_problems_solver.edp` | Solves 3 cell problems, computes A* tensors, outputs results |
| `run_all_simulations.edp` | Entry point (includes solver only, no redundant includes) |
| `REVIEW.md` | This review document |
