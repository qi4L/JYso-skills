# `/Users/qi4l/lang/skills` 目录说明

## 1. 目录目的

`/Users/qi4l/lang/skills` 用于集中存放本地整理、编写与维护的 Codex skills。

这些 skills 主要服务于以下目标：

- 将零散的技术资料、项目文档与实战经验整理为可复用的技能入口
- 让后续同类任务可以通过统一的触发描述与工作流快速复用
- 将复杂主题拆分为稳定的主入口与专题参考文件，降低重复整理成本

当前该目录主要承载 **JYso 相关 skills**，其内容由 JYso wiki 蒸馏整理后形成。

---

## 2. 当前目录结构

当前与 JYso 相关的 skills 包括：

- `jyso/`
- `jyso-jndi-workflows/`
- `jyso-payload-crafting/`
- `jyso-format-output/`
- `jyso-exploit-entries/`
- `pentest-java-deser-jndi/`

其中：

- `jyso/` 为**推荐使用的总入口 skill**
- `pentest-java-deser-jndi/` 为**面向渗透流程的自动触发与测试 skill**
- 其余 4 个目录为**专题拆分版 skill**，用于按子主题维护或单独触发

---

## 3. 推荐总入口：`jyso/`

### 3.1 定位

`jyso/` 是当前 JYso 能力集合的统一入口，面向任何围绕 JYso 的常见任务。

其职责是：

- 统一接收与 JYso 相关的请求
- 根据任务类型将工作流分流到合适的参考文档
- 提供比 wiki 更适合 Codex 使用的结构化说明

### 3.2 覆盖范围

`jyso/` 当前整合了以下主题：

1. **JNDI 服务启动与路由构造**
   - LDAP / RMI / HTTP / LDAPS 启动参数
   - `/basic`、`/elprocessor`、`/groovy`、`/jdbc1`、`/snakeyaml`、`/xstream` 等路径选择
   - `setPathAlias`、`setRoute`、AES 路由隐藏

2. **ysoserial 模式载荷构造**
   - `-y -g -p` 基本流程
   - `TS`、`RC`、`WF`、`PB`、`SE`、`DL`、`HL`、`BC`、`JD`、`LF` 等参数前缀
   - `.ser` 输出、Base64、`LF-<class-file>` 自定义类加载

3. **marshalsec 风格多格式输出**
   - Hessian1 / Hessian2
   - XStream
   - Kryo
   - JYaml / JsonIO / YamlBeans / Castor / Jackson

4. **独立 exploit 入口**
   - `com.qi4l.JYso.exploit.*` 下的独立利用类
   - JRMP、JBoss、Jenkins、JMX、JSF、RMI 绑定类入口

5. **WAF / RASP 绕过与兼容性备注**
   - 脏数据填充
   - UTF-8 overlong 编码
   - `-o` 参数相关说明
   - 已删除 Echo / MemShell 模块的替代处理方式

### 3.3 主要文件

`jyso/` 目录中的核心文件如下：

- `jyso/SKILL.md`
- `jyso/references/jndi-workflows.md`
- `jyso/references/payload-crafting.md`
- `jyso/references/format-output.md`
- `jyso/references/exploit-entries.md`
- `jyso/references/evasion-and-notes.md`

这些文件共同构成该 skill 的主说明与分主题参考材料。

---

## 4. 专题拆分版 skills

为便于按主题维护，当前保留了 4 个拆分版 skill：

### 4.1 `jyso-jndi-workflows/`

聚焦以下内容：

- JNDI 服务启动
- LDAP / RMI 路由选择
- 本地工厂类利用
- HTTP / AES 路由隐藏

### 4.2 `jyso-payload-crafting/`

聚焦以下内容：

- ysoserial 模式 payload 构造
- gadget 参数设计
- `LF-` 自定义 class 文件装载
- WAF / RASP 绕过参数

### 4.3 `jyso-format-output/`

聚焦以下内容：

- marshalsec 风格多格式输出
- 各格式开关与已知样例
- 目标 sink 与格式选择关系

### 4.4 `jyso-exploit-entries/`

聚焦以下内容：

- `com.qi4l.JYso.exploit.*` 独立入口
- JRMPListener / JRMPClient 等入口样例
- 已删除模块的备注说明

### 4.5 与 `jyso/` 的关系

这些拆分版 skill 与总入口 skill 的关系如下：

- `jyso/`：面向整体使用场景的统一入口
- 拆分版 skills：面向专题维护、局部更新、细粒度复用

原则上：

- **日常使用优先 `jyso/`**
- **专题维护时再直接编辑对应拆分版 skill**

---

## 5. 推荐使用方式

### 5.1 日常调用

如无特殊原因，优先将 JYso 相关请求映射到：

- `jyso`

典型场景包括：

- “帮我启动一个 JYso JNDI 服务”
- “帮我生成一个 JYso payload”
- “这个 gadget 的参数应该怎么写”
- “帮我转成 Hessian / XStream / Jackson 格式”
- “帮我起一个 JRMPListener”


### 5.2 渗透自动测试入口

新增的 `pentest-java-deser-jndi/` 用于在 Java 渗透任务中，遇到以下信号时优先触发：

- 反序列化入口
- JNDI lookup / LDAP / RMI 线索
- XStream / SnakeYaml / Fastjson / JdbcRowSet 等高风险对象流
- 需要先做低影响探测，再升级到 JYso 利用测试

它的职责不是替代 `jyso/`，而是：

- 负责**自动分流与测试顺序**
- 在需要具体 JYso 路由、payload、格式输出时，再联动 `jyso/`

### 5.3 维护与扩展

如果仅需要调整某一类知识，可直接进入对应拆分版目录维护，例如：

- JNDI 相关：`jyso-jndi-workflows/`
- payload 相关：`jyso-payload-crafting/`
- 格式输出相关：`jyso-format-output/`
- exploit 入口相关：`jyso-exploit-entries/`

当拆分版内容发生较大变化时，建议同步回 `jyso/`，确保总入口与专题说明保持一致。

---

## 6. 内容来源

当前 JYso skills 的主要内容来源为：

- <https://github.com/qi4L/JYso/wiki>

整理过程中做了以下工程化处理：

- 按任务类型重新分组，而不是机械照抄 wiki 页面结构
- 合并重复说明，减少冗余
- 保留关键命令、参数、路径模式与决策规则
- 将已删除模块（如旧 Echo / MemShell）单独标注，避免误判当前能力
- 将适合 Codex 按需加载的细节下沉到 `references/`，保持 `SKILL.md` 简洁

---

## 7. 维护建议

后续如果 JYso wiki、源码实现或构建行为发生变化，建议按以下顺序检查：

1. `jyso/SKILL.md`
2. `jyso/references/*.md`
3. 对应拆分版 skill 的 `SKILL.md` 与 `references/*.md`

维护时建议遵循以下原则：

- 以当前源码与实际行为为准，不仅依赖历史 wiki 文档
- 对已删除、已废弃或版本敏感的能力单独标注
- 优先维护总入口 skill 的准确性，再决定是否同步拆分版 skill
- 若新增主题已足够独立，可新增一个拆分版 skill，再视情况并入 `jyso/`

---

## 8. 备注

本目录当前以 JYso 为主，后续若继续在 `lang/skills` 下沉淀其他项目或主题，可沿用同样结构：

- 一个总入口 skill
- 若干专题拆分版 skill
- 必要时补充目录级说明文档

这样可以在保持整体可读性的同时，兼顾扩展性与长期维护成本。
