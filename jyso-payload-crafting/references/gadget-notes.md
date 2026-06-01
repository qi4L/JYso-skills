# Gadget 备注

wiki 中的 gadget 列表很长，技能内不重复逐条抄写，使用时遵循下面规则：

## 选链顺序

1. 先按目标依赖选大类：`cc*`、`cb*`、`Spring*`、`Fastjson*`、`ROME*`、`C3P0*` 等。
2. 再看是否需要特殊利用语义：
   - JDBC / JNDI：优先 `C3P0JDBC`、`C3P0JNDI`、`cb_JDBC`、`cb_JNDI`
   - 探测：`URLDNS`
   - 短链或经典链：`cc1`、`cc6`、`cb192`
3. 不确定时，先运行 `-ga/--gadgets` 看当前构建实际支持的列表，而不是只相信 wiki。

## `LF-` / Echo / MemShell 备注

- wiki 说明：原回显类模块、原内存马模块已删除。
- 当前保留能力：你仍可把自定义 class 文件路径交给 `LF-...`，由目标侧 classloader 加载。
- 因此遇到“生成回显类/内存马类”需求时：
  - 不要假设 JYso 仓库里还内置这些模板。
  - 先让用户提供 class 文件，或在仓库外单独生成后再走 `LF-`。
