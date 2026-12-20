# Cluster global optimization

Stochastic and population-based searches for the lowest-energy structures of small atomic clusters, with energies from Gaussian 09 DFT calculations. The codes were written for structure searches on boron (B5) and aluminium (Al4²⁻) clusters and for microsolvated ions.

| Folder | Method | Language | Test system in the code |
|---|---|---|---|
| [`pso/`](pso) | Particle swarm optimization, serial and parallel, plus a random starting-structure generator | C++ | B5, doublet, B3LYP/6-311+G(d,p) |
| [`simulated_annealing/`](simulated_annealing) | Simulated annealing with an adaptive Metropolis criterion | Python | B5, doublet, B3LYP/6-311+G(d,p) |
| [`firefly/`](firefly) | Firefly algorithm, planar and three-dimensional search | Python | Al4²⁻, singlet, B3LYP/6-311+G* |
| [`kick/`](kick) | Stochastic "kick" generation of cluster or solvated-cluster geometries | C | example: F⁻(H2O)2 |
| [`tools/`](tools) | AWK parser for SCF, HOMO and LUMO energies in Gaussian output | AWK | – |

## Requirements

- Gaussian 09 (`g09`) on the `PATH`. All searches call it for every energy evaluation.
- `g++` (C++11) for `pso/`, `gcc` for `kick/`.
- Python 3 with NumPy for `simulated_annealing/` and `firefly/`.

## Usage

**Particle swarm optimization (`pso/`)**

```bash
g++ -std=c++11 -O2 -o genRand genRandStrucInit_B5.cpp
./genRand                      # writes str1.txt ... str15.txt (random B5 geometries, coordinates in [-3, 3] Å)
g++ -std=c++11 -O2 -o pso_serial pso_serial_B5.cpp
./pso_serial > pso.out         # 14 particles; reads str1.txt ... str14.txt
```

`pso_parallel_B5.cpp` runs the 14 Gaussian jobs of each iteration simultaneously in the background (`g09 ... &`) and waits for all log files before the swarm update. The inertia weight decreases linearly from 0.9 to 0.4, and c1 = c2 = 2.

**Simulated annealing (`simulated_annealing/`)**

```bash
python sa.py str1              # reads str1.txt (5 lines: x y z)
```

There are 30 cooling cycles of 20 trial moves. The temperature follows a geometric schedule set by acceptance probabilities of 0.7 at the start and 0.001 at the end, and energy changes are scaled by their running average.

**Firefly algorithm (`firefly/`)**

```bash
python firefly_Al4_planar.py   # atoms confined to the xy plane
python firefly_Al4_3D.py       # unconstrained three-dimensional search
```

Four fireflies (trial Al4²⁻ structures) are run for up to 1000 iterations. A run stops after 100 iterations without improvement and can be restarted from `PresentValues.txt`. Results are written to `valueAl_N/`. The last line of each script starts a new run of `FireflyAl.py` in the background; rename the script to `FireflyAl.py` to chain runs, or delete that line to run once.

**Kick (`kick/`)**

```bash
gcc -O2 -o kick kick.c -lm
./kick                         # reads the input file INS in the working directory
```

`INS` sets the title, box size, population, memory and processors, the fragments, and the Gaussian route section. The example `INS` builds 20 F⁻(H2O)2 starting structures in a 30 × 30 × 30 Å box for B3LYP/6-311++G** optimization. Kick writes one Gaussian input (`<title><n>.com`) per structure.

**Gaussian output parser (`tools/`)**

```bash
awk -f gaussian_scf_homo_lumo.awk job.log
```

## Notes

- The energy (in hartree) is read from the `E(UB3LYP)` or `E(` line of each Gaussian log. A failed Gaussian job is read as 0.0 (PSO) or 9999 (`sa.py`), so the structure is treated as very high in energy and skipped by the search. Check the logs if many jobs fail.
- The level of theory, charge, multiplicity and number of atoms are set in the source files and must be edited for other systems.
- The simulated-annealing schedule is adapted from the APMonitor simulated-annealing example. `kick.c` is version 2.0 (2009) of a Kick structure generator; its source does not name an author. The Kick approach was introduced by M. Saunders, *J. Comput. Chem.* **2004**, *25*, 621–626.

## Methods

- Particle swarm optimization: J. Kennedy, R. Eberhart, *Proc. IEEE Int. Conf. Neural Networks* **1995**, 1942–1948.
- Simulated annealing: S. Kirkpatrick, C. D. Gelatt, M. P. Vecchi, *Science* **1983**, *220*, 671–680.
- Firefly algorithm: X.-S. Yang, *Nature-Inspired Metaheuristic Algorithms*, Luniver Press, 2008.

## Author

Gourhari Jana ([Google Scholar](https://scholar.google.co.in/citations?user=f8ndQd8AAAAJ&hl=en)).
