---
name: jyso-payload-crafting
description: JYso 的 `-y` / ysoserial 模式载荷构造技能，覆盖 gadget 选择、参数前缀语义、`LF-` 自定义类加载、脏数据/UTF-8 overlong/RASP 绕过参数与落盘输出。用于需要生成 `.ser`、设计命令参数、缩短 payload、或把 gadget 路由嵌入 JNDI 场景时。
---

# JYso Payload Crafting

先定 gadget，再定参数前缀，最后决定是否要加绕过选项或落盘。

## 最短工作流

1. 用 `-g <gadget>` 选链；不确定时先列 gadget 或对照依赖。
2. 用 `-p <parameters>` 决定执行原语：命令执行、DNS/HTTP 探测、JNDI lookup、BCEL、自定义 class 等。
3. 需要文件输出时加 `-f <file>`；需要编码时看 `references/flags-and-bypass.md`。
4. 需要把 payload 嵌到 LDAP `Deserialization` 路由时，回填到 `jyso-jndi-workflows`。

## 参数设计规则

- `PB`、`WF`、`SE` 这几类前缀需要对实际命令或写入内容做 Base64。
- `LF-<path>` 表示本地 class 文件路径，可为绝对或相对路径。
- 需要极短 payload 时，优先少开额外选项；需要绕过时再逐步加 `-dt`、`-utf`、`-o`。
- 低版本 JDK / 某些 `TemplatesImpl` 场景下，可考虑 `-i` 让 payload 继承 `AbstractTranslet`。

## 交付模板

给用户时尽量写成：

- 命令行
- gadget 名
- 参数前缀解释
- 是否 Base64
- 是否用了 `-dt/-dl/-utf/-o/-i/-f`
- 若是 JNDI 二次利用，补上对应 LDAP URL

## References

- `references/payload-primitives.md`：`TS/RC/WF/PB/SE/DL/HL/BC/JD/LF` 语义与例子
- `references/flags-and-bypass.md`：`-b64/-f/-dt/-dl/-utf/-o/-i/...` 参数和推荐组合
- `references/gadget-notes.md`：wiki 中的 gadget 观察点与用法边界
