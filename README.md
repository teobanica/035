# Quantum isometry groups and ramifications

**T. Banica and C. Fable, December 2026**

We discuss the quantum isometry groups, in 4 directions: group duals, finite graphs, infinite graphs, and noncompact spaces of Lie type.

## Summary

Given a discrete group $`\Gamma`$, with a finite generating set $`S=S^{-1}`$, the quantum isometry group $`G^+(\widehat{\Gamma})`$ is the universal compact quantum group acting on the group algebra of $`\Gamma`$, by preserving the trace, and the linear span of $`S`$. By the work of Rollier and Vaes, its representation theory depends only on the Cayley graph. The main results are as follows:

* **Bridges.** The generators corresponding to the bridges of the Cayley graph are recognized by counting walks, and generate a free factor $`\Gamma_0=F_n*\mathbb Z_2^{*m}`$. With $`\Gamma=\Gamma_0*\Gamma'`$ we have $`G^+(\widehat{\Gamma})=H_{nm}^+\,\widehat{*}\,G^+(\widehat{\Gamma}')`$, where the coordinates of $`H_{nm}^+\subset U_{2n+m}^+`$ are partial isometries.

* **Blocks.** For a free product of groups whose Cayley graphs have no cut vertices, the pairs of generators belonging to the same free factor are recognized by counting walks. The quantum isometry group has a presentation in terms of a magic matrix permuting the free factors, and when the free factors of different types can be distinguished, it is a dual free product of free wreath products $`G^+(\widehat{\Lambda}_a)\wr_*S_{n_a}^+`$.

* **Plain groups.** The above applies to the free products of finite groups and copies of $`\mathbb Z`$. For the free products of cyclic groups we obtain the laws of the main characters, which are free convolutions of compound free Poisson laws, to be compared with the Kesten measure of the group.

* **Infinite graphs.** For a connected locally finite graph $`X`$, the quantum partial automorphisms commuting with the adjacency matrix form the one-point compactification of the quantum automorphism group $`G^+(X)`$ of Rollier and Vaes. We discuss as well the free versions of the totally disconnected groups, and the partial free wreath products.

* **Lie type.** The universal real linear quantum group acting affinely on the free real space $`\mathbb R^N_+`$, by preserving the distance, is a free Euclidean quantum group $`E_N^+`$, which is the stabilizer of a null vector in $`O_{N+1,1}^+`$. We discuss the local compactness of such quantum groups, with obstructions coming from the free products of nondiscrete groups, and with $`O_{11}^+`$ as an exception.

## Contents

* `035.pdf`, `035.tex`: the paper.
* `walks.py`, `planar.py`, `bridges.py`, `blocks.py`, `square.py`: the programs used in the paper.

## Programs

| File | Content | Section |
| --- | --- | --- |
| `square.py` | Checks, with exact arithmetic, that the duals of $`\mathbb Z_4`$ and of the Klein group, with their standard generators, are isomorphic, with the vectors $`\xi_k`$ corresponding to each other | 1 |
| `planar.py` | Computes the planar intertwiners $`E_{abcd}`$ coming from the walk counts, for the free products of cyclic groups, and checks if the projection onto the same-factor pairs of generators belongs to the algebra that they generate | 1, 4 |
| `bridges.py` | Computes the walk series of the generators, for the free products of cyclic groups, and checks the bridge formula and the same-factor formula | 3 |
| `blocks.py` | Checks the block theorem for free products of finite groups given by permutations: Klein group, $`S_3`$, quaternion group, with several generating sets | 3 |
| `walks.py` | Counts the walks on the Cayley graphs of the free products of cyclic groups, and checks the formula distinguishing the generators of smallest finite order | 4 |

## Running the code

The programs need Python 3, and `planar.py`, `blocks.py` need NumPy. Each program runs with no arguments, and prints its checks:

```
python3 square.py
python3 walks.py
python3 bridges.py
python3 planar.py
python3 blocks.py
```

The first 4 programs take a few seconds, and `blocks.py` takes about 2 minutes.
