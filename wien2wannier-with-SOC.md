Here is the general work flow in Wien2k 14.2 with spin-orbit coupling and spin polarization.
```
$ prepare_w2wdir W
$ init_w2w -up
...
> findbands -so -up -all -1 1 (13:30:56)
```
`findbands` should report “2 _N_” bands in the interval, i.e. twice as many as you would expect in the non-so case.
```
> write_inwf -f W     (13:31:01)
...
> minimal and maximal band indices [Nmin Nmax]?
```
Name the 2 _N_ bands found above.
```
> next proj. (6 to go; Ctrl-D if done)? 1:dt2g
```
In the simplest case, you will have two identical blocks of _N_ projections each.
```
added 3 projections: 2:dxy,dxz,dyz
> next proj. (3 to go; Ctrl-D if done)? 1:dt2g
added 3 projections: 2:dxy,dxz,dyz

--> 6 bands, 6 initial projections
...
$ x lapw1 -up; x lapw1 -dn; x lapwso -up
$ x w2w -so -up; x w2w -so -dn
$ x wannier90 -so
```
This is assuming that the initial projections for the `up` and `dn` parts are identical. In 14.2, there is only one `case.inwf` file by default, so if you need `up` and `dn` to be different, you have to edit `{up,dn}w2w.def`.  The next version will have separate `case.inwf{up,dn}` by default; this is already in `master` at the time of writing.

Without sp, run only one `x lapw1` and leave out the `-up` options everywhere except for `w2w`:
```
$ prepare_w2wdir W
$ init_w2w -up
...
> findbands -so -all -1 1 (13:30:56)
> write_inwf -f W     (13:31:01)
...
> minimal and maximal band indices [Nmin Nmax]?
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