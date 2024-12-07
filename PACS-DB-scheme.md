# PACS DB scheme
In comparison to classic PACS DB, this scheme:
- concatenates patient and study in the E table
- stores encapsulated objects (xml, pdf, ...) at series level
- diferenciates each frame of an instance
- registers stacks, GSPS and KOS as groups of frames related to the series

## Tables
* E patient study
* S series
* I instance
* F frame
* G group within the series
* M frame membership within a group

## Relations

```
E
^
S < G
^
I   ^
^
F < M
```
* E<S: seriesof
* I<S: instanceof
* F<I: frameof
* S<G: substack
* F<M: selected
* G<M: memberof