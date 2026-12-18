# Macau Synthetic Distribution Network / 澳门合成配电网

[`case8504.m`](case8504.m) is a synthetic 11/0.4 kV distribution network in MATPOWER (case format v2).

[`case8504.m`](case8504.m) 是澳门 11/0.4 kV 中低压合成配电网算例，采用 MATPOWER v2 格式。

| Network data / 网络数据 | Value / 数值 |
| --- | ---: |
| Buses / 母线 | 8,504 |
| Sources / 电源 | 25 |
| Branches / 支路 | 8,631 |
| Distribution transformers / 配电变压器 | 1,616 |
| Normally open ties / 常开联络线 | 152 |
| Total active demand / 总有功负荷 | 914.927 MW |
| System base / 基准容量 | 10 MVA |

## Quick start / 快速运行

With MATPOWER installed, run the following in the folder containing `case8504.m`.

安装 MATPOWER 后，在 `case8504.m` 所在目录运行以下命令。

```matlab
[results, success] = runpf('case8504', mpoption('verbose', 0, 'out.all', 0));
disp(success)
```
