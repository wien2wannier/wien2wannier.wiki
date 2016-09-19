Here is the general work flow in Wien2k 14.2 with spin-orbit coupling and spin polarization.
```
$ prepare_w2wdir W
$ init_w2w -up
...
> findbands -so -up -all -1 1 (13:30:56)
# findbands: emin=  -1.000 eV emax=   1.000 eV efermi=  0.6024 Ry
# k-point first last #bands
     1     41    46     6
... 
Bloch bands in the interval
at all k:  41    40     0
at any k:  41    46     6
```
`findbands` should report “2 _N_” bands in the interval, i.e. twice as many as you would expect in the non-so case.  Here, the 6 bands 41-46 that have eigenvalues in the range [-1, 1] eV at any k-point will be our target bands.
```
> write_inwf -f W     (13:31:01)
...
> minimal and maximal band indices [Nmin Nmax]? 41 46
```
Name the 2 _N_ bands found above.  In the simplest case, you will have two identical blocks of _N_ projections each.  (Here: 2 × 3 t<sub>2g</sub> bands.)
```
> next proj. (6 to go; Ctrl-D if done)? 1:dt2g
added 3 projections: 2:dxy,dxz,dyz
> next proj. (3 to go; Ctrl-D if done)? 1:dt2g
added 3 projections: 2:dxy,dxz,dyz

--> 6 bands, 6 initial projections
```
Now run `lapw1`, `lapwso`, `w2w`, and `wannier90` with the appropriate options:
```
$ x lapw1 -up; x lapw1 -dn; x lapwso -up
$ x w2w -so -up; x w2w -so -dn
$ x wannier90 -so
```
This is assuming that the initial projections for the `up` and `dn` parts are identical. In 14.2, there is only one `case.inwf` file by default, so if you need `up` and `dn` to be different, you have to edit `{up,dn}w2w.def`.  The next version will have separate `case.inwf{up,dn}` by default; this is already in `master` at the time of writing.

---

Without sp, run only one `x lapw1` and leave out the `-up` options everywhere except for `w2w`.  Of course, you will still have “2 _N_” bands.
```
$ prepare_w2wdir W
$ init_w2w -up
...
> findbands -so -all -1 1 (13:30:56)
> write_inwf -f W     (13:31:01)
...
> minimal and maximal band indices [Nmin Nmax]? 41 46
> next proj. (6 to go; Ctrl-D if done)? 1:dt2g
added 3 projections: 2:dxy,dxz,dyz
> next proj. (3 to go; Ctrl-D if done)? 1:dt2g
added 3 projections: 2:dxy,dxz,dyz

--> 6 bands, 6 initial projections
...
$ x lapw1; x lapwso
$ x w2w -so -up; w2w -so -dn
$ x wannier90 -so
```