# quicker-action

给 AI Agent 用的 **Quicker 组合动作编写技能**：把「帮我做个 XXX 的 Quicker 动作」变成
**可导入的 `*.v1.json` / `*.v2.json`**，并在交付前跑静态校验 + 真实动作回归。

- 双版本：**1.x 线（1.4x，如 1.45.5）** 与 **2.x 线（2.3.x）**，格式互不兼容，技能内置两套目录
- 离线可用：只依赖 Python 3.8+ 标准库，不联网、不装包
- 有回归语料：105 个动作库真实动作 + 1 个 507 步 / 12 子程序的大动作，改规则必须 106/106 不被打破

## 安装

```bash
# 预置目标
python3 scripts/install.py --list
python3 scripts/install.py --target dsh      # ~/.dsh/skills/quicker-action
python3 scripts/install.py --target claude   # ~/.claude/skills/quicker-action
python3 scripts/install.py --target cursor   # ~/.cursor/skills/quicker-action
python3 scripts/install.py --target codex    # ~/.codex/skills/quicker-action
python3 scripts/install.py --target agents   # <repo>/.agents/skills/quicker-action

# 任意 skills 根目录 / 升级覆盖
python3 scripts/install.py --dir /path/to/skills
python3 scripts/install.py --target claude --force
```

装完会自动跑三件事：`examples/v1` 7 个动作、`examples/v2` 3 个动作、106 个真实动作回归。
任何一项失败都会以非 0 退出，别忽略。`--force` 会先把旧目录备份成 `quicker-action.bak-<时间戳>`。

> Windows 上把 `python3` 换成 `py`（或 `python`）即可，脚本本身跨平台；
> 只有 `scripts/paste_steps.ps1` 是 Windows 专用的剪贴板工具。

## 分发给别人

```bash
python3 scripts/build_bundle.py --sign
# → dist/quicker-action-v1.0.0.zip（约 250 KB）+ SHA256SUMS
```

对方 `unzip` 到自己的 skills 根目录即可（zip 内固定是 `quicker-action/` 前缀）。

## 兼容性说明

- 遵循 Agent Skills 的 `SKILL.md` + 资源目录约定：`name` / `description` 是标准字段，
  `whenToUse` 是 DSH 的扩展（其它运行时忽略即可，不影响加载）
- 脚本只依赖 Python 3.8+ 标准库；`data/*.json` 都是 UTF-8（带/不带 BOM 均可读）
- 若运行时只读 `AGENTS.md`，加一行 `见 quicker-action/SKILL.md` 指向即可

## 用它

```bash
QK=<这个目录>
python3 $QK/scripts/qk.py search 剪贴板 --v1        # 按名字/说明找模块
python3 $QK/scripts/qk.py show sys:notify --v1      # 参数表 + 枚举 + 输出
python3 $QK/scripts/qk.py diff sys:notify           # 1.x vs 2.x 差异
python3 $QK/scripts/qk.py explain 动作.v1.json      # 340KB 的动作读成步骤树
python3 $QK/scripts/validate.py --v1 动作.v1.json   # 交付前必须 0 error
python3 $QK/scripts/check_corpus.py                 # 改过规则就跑，应 106/106
```

写动作：

- 抄 `templates/action.v1.json`（34 个外层字段一个都别省），或用 `scripts/v1schema.py` 的
  `ACTION()/VARIABLE()/STEP()/SUBPROGRAM()/CALL()` 生成
- 2.x 现成动作要落到 1.x：`python3 scripts/to_v1.py 动作.v2.json --menu "[fa:Light_Cog]设置|settings"`
- Windows 上想直接粘贴步骤到编辑器：`scripts/paste_steps.ps1`（先 `-Dump` 校准字节）

## 目录

```
SKILL.md                 主手册（Agent 读这个）
VERSION / manifest.json  版本与清单
data/                    1.x 123 模块、2.x 176 模块、真实动作 key 表、文档漏项备注
scripts/                 qk / validate / check_corpus / to_v1 / v1schema / install / build_bundle / paste_steps.ps1
templates/               action.v1.json（1.x 完整外层）、action.v2.json
examples/v1/ examples/v2/ 10 个通过校验的完整动作
references/              v1-145（1.x 全规则）、v1-menu-and-params、wire-format、values、modules、patterns、import-and-verify
tests/                   回归语料（gzip）
```

## 边界

- 不生成**触发器、动作页/场景、右键菜单之外的关联配置**——这些不在动作定义里
- 不验证**真机运行**：静态校验只保证契约（模块 key、参数 key、枚举、变量引用、子程序签名）；
  参数语义（正则、路径、网络、权限）要在 Quicker 里 `F6` 跑
- 1.x 目录来自社区文档镜像，已知漏项记在 `data/v1-observed.json`，遇到新漏项就往里加
- 10 个模块（`enc`/`audioControl`/`translation`/`ai`/`websocket`/`httpserver`/`mathocr`/三个 CAD 控制）
  参数未收录，只能按模块文档人工核

## 数据来源与许可

代码是 MIT；`data/`、`tests/` 里的**数据**版权归原出处，本仓库只做互操作与测试用途：

| 文件 | 来源 |
| --- | --- |
| `data/catalog.json` | [QuickerOrg/docs.getquicker.net](https://github.com/QuickerOrg/docs.getquicker.net) 的模块目录快照（2.x） |
| `data/catalog-v1.json` | [PassWordE/QuickerModuleDoc](https://github.com/PassWordE/QuickerModuleDoc) 的 1.x 模块文档镜像 |
| `data/v1-known-keys.json`、`data/v1-observed.json` | 由上述目录 + 动作库真实动作统计得出 |
| `tests/real-actions.json.gz` | [getquicker.net](https://getquicker.net/Share) 动作库公开分享的 105 个动作快照 |
| `tests/real-action-big.json.gz` | 动作库公开分享的一个 507 步 / 12 子程序的动作（仅回归用） |

如果你是要移除其中某份快照的作者，开个 issue 即可。

## 版本

见 `VERSION`。改校验规则或目录时，请同时跑 `check_corpus.py`（106/106）与 `validate.py --examples`。
