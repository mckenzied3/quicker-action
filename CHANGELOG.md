# 变更记录

## 1.0.0

首个可分发版本。

- 双版本支持：1.x（1.4x）整动作文件 + 2.x ActionItem2
- 目录：1.x 123 个模块（DocLite 镜像）、2.x 176 个模块（官方 catalog 快照）、
  105 个真实动作里出现过的 key、文档漏项清单 `v1-observed.json`
- 校验器：模块/参数/枚举/变量引用/子程序签名；`--v1`、`--strict`、`--all-warnings`
- 回归语料：105 个库动作 + 1 个 507 步 / 12 子程序的大动作 → 106/106
- 工具：`qk.py`（含 `explain` 动作树、`diff` 双版本参数差异）、`to_v1.py`、
  `v1schema.py`（含 `SUBPROGRAM`/`CALL`）、`install.py`、`build_bundle.py`、`paste_steps.ps1`
- 文档：SKILL.md + 7 篇 references（1.x 全规则、菜单与传参、线格式、取值、模块、写法、导入）
