# 贡献指南

## 改校验规则或模块目录时

1. 改完先跑：

   ```bash
   python scripts/validate.py --v1 --examples
   python scripts/validate.py --examples
   python scripts/check_corpus.py      # 必须 106/106
   ```

2. 语料里出现新的“真实现象但规则不认”，**先判断是谁错**：
   - 客户端确实这么写 → 放宽规则，并把现象写进 `data/v1-observed.json`
   - 只是文档镜像缺项 → 补目录或加 observed，不要改严格度
3. 新增/修改校验行为，同步更新 `references/` 对应章节。
4. 升 `VERSION`，在 `CHANGELOG.md` 写一行。

## 新增示例动作

放进 `examples/v1/` 或 `examples/v2/`，命名 `NN-短横线名字.v1.json`，
必须 `0 error`（warning 尽量清零），并且覆盖一个之前没覆盖的写法
（菜单、设置表单、子程序、循环、容错……）。

## 不要提交

`dist/`、`__pycache__/`、`*.bak-*`、任何真实用户的个人路径/凭据。
