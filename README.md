# Macao Synthetic Distribution Network

[`case8504.m`](case8504.m) is a synthetic 11/0.4 kV distribution network in MATPOWER (case format v2).

| Network data | Value |
| --- | ---: |
| Buses | 8,504 |
| Sources | 25 |
| Branches | 8,631 |
| Distribution transformers | 1,616 |
| Normally open ties | 152 |
| Total active demand | 914.927 MW |
| System base | 10 MVA |

## Quick start

With MATPOWER installed, run the following in the folder containing `case8504.m`.

```matlab
[results, success] = runpf('case8504', mpoption('verbose', 0, 'out.all', 0));
disp(success)
```