---
name: quicker-action
description: 用 JSON 编写可导入 Quicker 的组合动作，1.x（1.45.x 等）与 2.x 双版本；内置双份模块参数目录（1.x 123 个 / 2.x 176 个）与静态校验器，保证模块 key、参数 key、枚举值和变量引用都对得上。
whenToUse: 用户要写、改、审一个 Quicker 动作/组合动作；把“选中文字搜一下”“批量打开网址”这类自动化需求变成可导入的动作文件；或排查动作 JSON 为什么导入失败、参数被回落成默认值、模块在旧版本上不存在。
---

# Quicker 组合动作编写

产出物是**一个 JSON 文件**，用户在 Windows 上的 Quicker 里导入即得到动作。

## 0. 先定版本（这一步决定后面所有写法）

| 客户端 | 走哪条路 | 产物 |
| --- | --- | --- |
| **1.4x（1.x 线，如 1.45.5）** | 1.x 方言 | `动作名.v1.json`（整动作文件，`ActionType: 24` + 字符串化 `Data`）或 `.qka` |
| 2.x（2.0 线，2.3.x） | ActionItem2 | `动作名.v2.json`（`OperationType: xAction` + `OperationPayload`） |

**两者互不兼容**：1.x 没有 ActionItem2 的读取路径；2.x 能读 1.x 文件但不是反过来。
不知道版本时先问一句，别默认。1.x 的完整规则见 `references/v1-145.md`。

## 1. 技能目录

**所有命令都用技能根目录作前缀**（就是 `SKILL.md` 所在目录）：

| 运行时 | 典型路径 |
| --- | --- |
| DSH | `~/.dsh/skills/quicker-action` |
| Claude Code | `~/.claude/skills/quicker-action` |
| Cursor | `~/.cursor/skills/quicker-action` |
| 项目内 | `<repo>/.agents/skills/quicker-action` |
| 任意 | `python3 scripts/install.py --dir <skills 根目录>` 装过去 |

```bash
QK=<SKILL.md 所在目录>     # 例：~/.dsh/skills/quicker-action
# 找法：读 SKILL.md 时的绝对路径取 dirname；各运行时的默认位置见上表
```

| 路径 | 内容 |
| --- | --- |
| `$QK/data/catalog-v1.json` | 1.x 模块参数表（123 个） |
| `$QK/data/catalog.json` | 2.x 模块参数表（176 个） |
| `$QK/data/v1-known-keys.json` | 105 个真实动作里出现过的 key + 次数 |
| `$QK/data/v1-observed.json` | 文档漏项、真实动作用过的参数与结构备注 |
| `$QK/scripts/qk.py` | 查目录 / 解释动作：categories · list · search · show · enum · diff · explain |
| `$QK/scripts/validate.py` | 静态校验：默认 2.x，`--v1` 校 1.x，`--strict` / `--all-warnings` |
| `$QK/scripts/check_corpus.py` | 106 个真实动作回归（含一个 507 步 / 12 子程序的大动作） |
| `$QK/scripts/to_v1.py` | 2.x 动作 → 1.x（整动作 / qka / steps） |
| `$QK/scripts/v1schema.py` | 1.x 构造器：`ACTION` / `VARIABLE` / `STEP` / `SUBPROGRAM` / `CALL` |
| `$QK/scripts/paste_steps.ps1` | Windows：读写 `quicker-action-steps` 剪贴板格式 |
| `$QK/scripts/install.py` | 安装到各 Agent 技能目录（装完自动自检） |
| `$QK/scripts/build_bundle.py` | 打包成可分发 zip |
| `$QK/templates/action.v1.json` · `action.v2.json` | 骨架，直接抄 |
| `$QK/examples/v1/`（7 个） · `examples/v2/`（3 个） | 通过校验的完整动作 |
| `$QK/tests/*.json.gz` | 回归语料 |
| `$QK/references/` | v1-145 · v1-menu-and-params · wire-format · values · modules · patterns · import-and-verify |

只依赖 **Python 3.8+ 标准库**，没有第三方包、不联网也能跑（除了查文档时自己 `curl`）。

**没有 Python 的运行时也能用**：`templates/action.v1.json` 抄骨架、`references/v1-145.md` 查规则、
`data/catalog-v1.json` 直接 grep 模块参数，最后按 §7 清单人工核对。脚本只是把核对自动化，不是前置条件。

### 安装/升级到别的 Agent

```bash
python3 $QK/scripts/install.py --list                      # 看预置目标
python3 $QK/scripts/install.py --target claude             # Claude Code
python3 $QK/scripts/install.py --target agents --force     # 项目内 .agents/skills，覆盖旧版
python3 $QK/scripts/build_bundle.py --sign                 # 出 zip + SHA256SUMS 发给别人
```

- `--force` 会先把旧目录备份成 `quicker-action.bak-<时间戳>`
- Windows 上把 `python3` 换成 `py`
- 装完自动跑自检（examples + 语料），非 0 退出就别用

## 2. 工作流（1.x，默认口径）

**Step 1 拆需求**写成四段：

```text
触发：选中文字后运行
输入：当前窗口选中文本
处理：URL 编码 → 拼搜索地址
输出：默认浏览器打开；没选中就提示
```

**Step 2 查模块**（1.x 必须带 `--v1`）：

```bash
python3 $QK/scripts/qk.py search 剪贴板 --v1
python3 $QK/scripts/qk.py show sys:notify --v1        # 参数 key / 类型 / 默认值 / 枚举
python3 $QK/scripts/qk.py enum sys:notify style --v1
python3 $QK/scripts/qk.py diff sys:each               # 和 2.x 比，避免用错参数
python3 $QK/scripts/qk.py explain 现有动作.json        # 把已导出的动作读成步骤树
```

**Step 2.5 传参/菜单**：要让动作接收外部输入（右键菜单、搜索框、别的动作调用），看
`references/v1-menu-and-params.md`——1.x 的菜单参数走内置变量 **`quicker_in_param`**，菜单文本写在
动作编辑器的「选项」区域（`[图标]标题|参数值`，缩进表示子菜单）。

**Step 3 定变量表**：名字 + 类型号 + 谁写谁读。名字以字母/汉字开头，只含字母数字下划线汉字。

**Step 4 写 JSON**：复制 `templates/action.v1.json`。分支只挂 `sys:if`（`IfSteps`+`ElseSteps`）和
`sys:simpleIf`/`sys:each`/`sys:repeat`/`sys:group`（只有 `IfSteps`）。

**Step 5 校验**（必须 0 error）：

```bash
python3 $QK/scripts/validate.py --v1 动作名.v1.json
python3 $QK/scripts/validate.py --v1 --examples
python3 $QK/scripts/validate.py --v1 --all-warnings 动作.json   # 需要逐条看 warning 时
python3 $QK/scripts/check_corpus.py            # 106 个真实动作回归，确认没和真实动作脱节
```

三层可信度：**静态契约**（本步）→ **105 个真实动作回归**（`check_corpus.py`）→ **真机试跑**（只有你能做）。

**Step 6 交付**：文件路径 + 动作一句话说明 + 导入路径 + “未真机验证”的说明。

## 3. 1.x 骨架

```json
{
  "Row": 0,
  "Col": 0,
  "ActionType": 24,
  "Title": "动作名",
  "Description": "一句话说明",
  "Icon": "fa:Light_Bolt:#6aaded",
  "Data": "{\"LimitSingleInstance\":true,\"Steps\":[...],\"Variables\":[...],\"SubPrograms\":[]}",
  "Id": "11111111-1111-4111-8111-111111111111",
  "LastEditTimeUtc": "2026-12-03T10:00:00Z",
  "CreateTimeUtc": "2026-12-03T10:00:00Z"
}
```

- `Data` 必须是**字符串化的 JSON**（写成对象导不进），`ActionType` 固定 `24`。
- 真实导出有 **34 个外层字段**（`Data2/Data3`、`Children`、`ContextMenuData`、`Association`、`TemplateId`、
  `UserLimitation` …），**别只写最小的那几个**——缺字段会让编辑器回落默认值。抄 `templates/action.v1.json`，
  或用 `scripts/v1schema.py` 的 `ACTION()/VARIABLE()/STEP()` 生成。
- 右键菜单文本放 `ContextMenuData`（编辑器「选项」区就是它），点击时参数进 `quicker_in_param`。
- 时间戳 ISO 8601，真实导出是带时区 + 7 位小数（`2024-05-11T09:36:23.4245778+08:00`）。
- `Data` 里的单个步骤：

```json
{
  "StepRunnerKey": "sys:notify",
  "InputParams": { "type": { "VarKey": null, "Value": "Success" },
                   "style": { "VarKey": null, "Value": "Default" },
                   "msg": { "VarKey": null, "Value": "$$你好，{name}" } },
  "OutputParams": { "errMessage": null },
  "IfSteps": null, "ElseSteps": null,
  "Note": "", "Disabled": false, "Collapsed": false, "DelayMs": 0
}
```

变量（1.x 完整字段）：

```json
{ "Key": "text", "Type": 0, "Desc": "说明", "DefaultValue": "", "SaveState": false,
  "IsInput": false, "IsOutput": false, "ParamName": "", "InputParamInfo": null,
  "OutputParamInfo": null, "TableDef": null, "CustomType": null, "Group": "" }
```

## 4. 值怎么写（两版通用，只有布尔不同）

| 想要 | 写法 |
| --- | --- |
| 把变量原样交给模块（列表/图片/对象） | `{"VarKey": "listVar", "Value": null}` |
| 固定文本/数字/枚举 | `{"VarKey": null, "Value": "普通文本"}`、`{"Value": "300"}`、`{"Value": "BottomCenter"}` |
| 布尔 | 1.x：`"1"` / `"0"`；2.x：`"true"` / `"false"` |
| 拼文本 | `{"Value": "$$你好，{name}！"}` |
| 比较、计算 | `{"Value": "$= {count} > 0 && !string.IsNullOrEmpty({name})"}` |

- `{name}` 单独出现不是插值，只是普通文本；`$$` / `$=` 必须写在整段最前面。
- 枚举用 `value`（`Success`）而不是显示名（`成功`）。
- **1.x 不要用 `{变量.UrlEncode()}` 这类方法链**（2.x 特性）；编码走 `sys:stringProcess` 的 `urlEncode`/`base64Encode`。

## 5. 变量类型号

`0 文本`、`1 数字`、`2 布尔`、`3 图片`、`4 列表`、`6 日期时间`、`10 词典`、`12 整数`、`13 表格`、`98 动态对象`、`99 任意`。
所有 `{xxx}`、`VarKey`、输出目标都必须先在 `Variables` 里声明。

## 6. 1.x 与 2.x 的三个致命差异

| 项 | 1.x | 2.x |
| --- | --- | --- |
| 布尔 | `"1"/"0"` | `"true"/"false"` |
| 提示消息位置 | `style`：`Default`(底部) / `Style2`(右侧) | `placement`：`BottomCenter` / `TopRight` … |
| 外层格式 | `ActionType:24` + `Data` 字符串 | `OperationType:"xAction"` + `OperationPayload` |

其余参数差异用 `qk.py diff <key>` 现查，别凭印象。2.x 独有的 56 个模块（如 `sys:screenCapturePro`、
`sys:aiChat`、`sys:reactui`、`sys:tableoperation`、各种 `*control`）在 1.x 上不存在。

## 7. 交付前清单

- [ ] `validate.py`（1.x 加 `--v1`）退出码 0，无 error
- [ ] 改过校验规则时，`check_corpus.py` 仍是 1.x 105/105
- [ ] 每个 `StepRunnerKey`、参数 key、输出 key 都在对应版本目录里
- [ ] 布尔值符合该版本方言（1/0 或 true/false）
- [ ] 枚举值全部是候选里的 `value`
- [ ] 所有 `{变量}` / `VarKey` / 输出目标都已声明
- [ ] `IfSteps`/`ElseSteps` 只出现在 If/Loop 模块
- [ ] `Title`、`Icon`、`Description` 都有值；1.x 的 `Data` 是字符串、时间戳是 ISO
- [ ] 失败路径有兜底（`stopIfFail: 0` + 判断 `isSuccess`）
- [ ] 声明为 `IsInput` 的变量在动作里真的被引用了（否则用户填了不生效）
- [ ] 外层 34 个字段齐全（模板或 `v1schema.ACTION()` 生成），菜单文本在 `ContextMenuData`
- [ ] 有菜单就必须在动作里判断 `quicker_in_param`（校验器会 warn）
- [ ] 调子程序：名字在 `SubPrograms` 里，`var:` 入参/出参与其 `IsInput`/`IsOutput` 变量一致
- [ ] 没有写死本机绝对路径、账号、token
- [ ] 交付话术含导入路径与“未真机验证”

## 8. 需求 → 模块速配

| 需求 | 模块 |
| --- | --- |
| 拿选中文字 / 剪贴板 | `sys:getSelectedText` / `sys:getClipboardText` |
| 文本变换、编码、截取 | `sys:stringProcess`、`sys:strReplace`、`sys:regexExtract` |
| 拼长文本 | `sys:formatString` |
| 正则 / JSON 取值 | `sys:regexExtract`、`sys:jsonExtract` |
| 提示 / 确认 / 输入 / 表单 | `sys:notify`、`sys:MsgBox`、`sys:userInput`、`sys:form` |
| 让用户从列表选 | `sys:select`、`sys:showmenu` |
| 打开网址 / 跑程序 | `sys:openUrl`、`sys:run` |
| 键鼠 / 控件自动化 | `sys:sendKeys`、`sys:keyInput`、`sys:mouse`、`sys:uiautomation` |
| 文件读写 / 批量改名 | `sys:readFile`、`sys:WriteTextFile`、`sys:fileOperation`、`sys:pathExtraction` |
| 网络请求 / 下载 | `sys:http`、`sys:download` |
| 记住设置 | `sys:stateStorage` |
| 循环 / 分支 / 容错 | `sys:each`、`sys:repeat`、`sys:if`、`sys:simpleIf`、`sys:group(skipErr)` |
| 复杂算法 | `sys:csscript`（最后手段） |

## 9. 不在本技能范围

- 脚本动作（`OperationType` 非 `xAction` 的纯 C# 动作）。
- 触发器、动作页/场景、右键菜单配置——动作文件只含正文。
- 真机运行与界面截图核对。
- 1.x 的 `.qka` 在专业版功能受限时的替代流程：直接用整动作文件导入。

## 10. 参考索引

| 文件 | 内容 |
| --- | --- |
| `references/v1-145.md` | **1.45.5 专用**：整动作文件字段、1.x 方言差分、三条导入路径、目录覆盖范围 |
| `references/wire-format.md` | 2.x ActionItem2 全字段、参数模式、子程序、校验边界 |
| `references/v1-menu-and-params.md` | **1.x 传参**：`quicker_in_param`、右键菜单文本语法、`text` 约定、状态存取 |
| `references/values.md` | `$$` / `$=` 规则、执行顺序、常见坑、拼接选型 |
| `references/modules.md` | 2.x 176 模块速查 + 常用模块参数表（1.x 请用 `--v1` 查） |
| `references/patterns.md` | 13 组可抄写法（**1.x 方言**，逐条过校验；2.x 差异写在页首） |
| `references/import-and-verify.md` | 导入路径、导入行为、试跑调试、报错对照表 |
| `examples/v1/` · `examples/v2/` | 双版本完整动作样例（v1 含 Chrome替换） |
