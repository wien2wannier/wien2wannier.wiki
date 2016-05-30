In the interactive
interface of `write_inwf`, try tab completion:
```
> next proj. (10 to go; Ctrl-D if done)?  [TAB]
1 …    A1 …    Zx …    all    …
```
The first block names all sites (also symmetry-equivalent ones) by
number. The second (`A` + number) names inequivalent atoms by number.
The atomic numbers (`Z` + number) refer to all sites of that
species. `All` simply means all sites. Then come atomic symbols,
either as species (e.g. `O`) or (inequivalent) atoms (e.g. `O1`).  Note that all input is case insensitive.
```
> next proj. (10 to go; Ctrl-D if done)? 1 :  [TAB]
dx^2-y^2 fx(x^2-3y^2) fz(x^2-y^2) s     sp2-3 sp3d-1 sp3d2-1 sp3d2-6
dxy      fxyz         fz^3        sp-1  sp3-1 sp3d-2 sp3d2-2
dxz      fxz^2        px          sp-2  sp3-2 sp3d-3 sp3d2-3
dyz      fy(3x^2-y^2) py          sp2-1 sp3-3 sp3d-4 sp3d2-4
dz^2     fyz^2        pz          sp2-2 sp3-4 sp3d-5 sp3d2-5
```
This lists all the orbital groups the program knows. Note that they
have aliases to account for different “spelling”, e.g.
```
> next proj. (10 to go; Ctrl-D if done)? 1 : d-  [TAB]
d-eg d-t2g d-x2-y2 d-x2y2 d-x^2-y^2 d-xy d-xz d-yz d-z2 d-z^2
```
So `d-x^2-y^2`, `d-x2-y2`, `d-x2y2`, `d-x^2-y^2` (and the same with
just `d` instead of `d-`) all have the same meaning.

For the last two parts (the basis rotation), there is no tab
completion. The first is the new _z_-axis, the second the new _x_-axis,
which is chosen in some way orthogonally to _z'_ if unspecified. Each
must be a comma-separated triple of floats and need not be normalized,
e.g.
```
> next proj. (10 to go; Ctrl-D if done)? 1 : px : 1,1,0
added 1 projection: 1:px:z=0.707,0.707,0.000:x=0.707,-0.707,0.000
```
Note how _z'_ has been normalized and _x'_ chosen orthogonal to it.

If you give `write_inwf` the `-verbose` option, it will additionally
tell you the whole new basis:
```
x'=[[ 0.70710678 -0.70710678 0. ]]
y'=[[ 0. 0. -1.]]
z'=[[ 0.70710678 0.70710678 0. ]]
```
If you give both _z'_ and _x'_, it checks for orthogonality; beneath some
threshold, non-orthogonality is repaired, above it there is an error:
```
> next proj. (10 to go; Ctrl-D if done)? 1 : px : 1,1,0:1,0,0
didn't catch that: supplied z- and x-axes are not orthogonal z=[ 0.70710678 0.70710678 0. ], x=[ 1. 0. 0.]
```
Finally, the expression you enter is written to `case.inwf` as a
“comment” to the blocks it generates, e.g., if we had asked for all of
`p` above instead of just `px`:
```
2       # 1 : p : 1,1,0 -> 1:px
1 1 -1  0.50000000 0.50000000 # iat, l, m, Re(coeff), Im(coeff)
1 1  1 -0.50000000 0.50000000
1       # 1 : p : 1,1,0 -> 1:py
1 1  0  1.00000000 0.00000000
2       # 1 : p : 1,1,0 -> 1:pz
1 1 -1  0.50000000 -0.50000000
1 1  1 -0.50000000 -0.50000000
```