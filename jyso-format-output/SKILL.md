---
name: jyso-format-output
description: JYso 的 marshalsec 风格多格式输出技能，覆盖 Hessian1/Hessian2/XStream/Kryo/JYaml/JsonIO/YamlBeans/Castor/Jackson 等文本化 payload 生成方式。用于需要把 JYso gadget 输出成特定序列化框架格式，而不是标准 Java `.ser` 字节流时。
---

# JYso Format Output

这组格式化输出依赖 `-y -g <gadget> -p <payload>`，再叠加某个格式开关。

## 选择流程

1. 先确认目标反序列化框架：Hessian、XStream、Kryo、Jackson、YamlBeans 等。
2. 再确认 gadget 是否在该格式下有示例或已知支持。
3. 最后给出完整命令，并明确 `-p` 里装的是命令、本地 class、HTTP URL 还是 LDAP URL。

## 格式选择提示

- Hessian1 / Hessian2：优先用于已有 Hessian sink 的场景。
- XStream / Jackson：适合文本化 XML/JSON sink。
- Kryo：wiki 只列了部分支持 gadget，先核对再给建议。
- JYaml / YamlBeans / Castor / JsonIO：更偏向框架定向利用，若没明确 sink，不要强推。

## 交付要求

- 显式写出格式开关，如 `-he1`、`-xs`、`-jk`
- 标出 payload 类型：命令 / JNDI URL / 远程 class URL
- 如果示例只覆盖部分 gadget，要说明“wiki 已验证的仅这些链”

## References

- `references/format-matrix.md`：格式开关与支持范围
- `references/examples.md`：wiki 样例按格式归类
