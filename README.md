# 家居整理技能的多语唤用语签发

桌面家居整理演练的多语言投稿、家庭配置、对象状态与历史判读确认。没有连接真实设备。

## 资料

`materials/` 保存本地合成资料，每行是一个 UTF-8 JSON 对象。业务记录编号只在所在文件中唯一。各来源文书保持原有措辞，便于按原文定位。

会话表中的家庭编号区分互不共享上下文的家居环境。动作名只适用于模拟。家庭离线资料记录的对象属性可随后续演练记录变化。

### actions.jsonl

字段为 `id`、`label`、`parameters`、`prerequisite`、`effect`。动作字典定义允许的模拟操作和参数角色。前提及作用只对应资料中的虚拟物品。

### homes.jsonl

字段为 `id`、`version`、`room`、`objects`、`resolved`。家庭配置及发布版本。objects 记录物件名与种类、位置、容量或可拿取状态。resolved 为此前由用户确认的语句、成立条件与动作选择。

### submissions.jsonl

字段为 `id`、`bundle`、`locale`、`skill`、`expression`、`example`、`note`。作者投稿原文及自报场景。skill 是投稿者建议归属，不能据此假定句义、等价关系或可发布性。

### dialogs.jsonl

字段为 `id`、`home`、`at`、`speaker`、`words`。已采集的模拟理解会话。speaker 为 user 或 desk，at 用于排序，用户回答可以指向之前实际出现的选择。

### updates.jsonl

字段为 `id`、`kind`、`ref`、`detail`。维护人与演练环境提供的后续记录，ref 关联实际作用对象。

## 资料核对

运行环境使用 Python 3.11.2 和标准库。进入项目目录运行以下命令，读取全部交接文件并核对字段、记录编号和资料引用。

```sh
python3 -m unittest discover -s tests -v
```
