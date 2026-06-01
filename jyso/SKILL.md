---
name: jyso
description: JYso 总入口技能，整合 JNDI 服务启动与路由构造、`-y`/ysoserial 载荷生成、marshalsec 风格多格式输出、以及 `com.qi4l.JYso.exploit.*` 独立利用入口。用于处理任何围绕 JYso 的启动、路由选型、gadget 参数设计、WAF/RASP 绕过、格式转换或 exploit 入口调用的任务。
---

# JYso

把 JYso 任务先归到 4 类，再进入对应 reference：

1. **JNDI 服务与路由**：启动 LDAP/RMI/HTTP/LDAPS、选择 `/basic` `/elprocessor` `/groovy` `/jdbc1` `/snakeyaml` `/xstream` 等路径。
2. **ysoserial 载荷构造**：`-y -g -p`、前缀语义、`LF-` 自定义 class、脏数据 / UTF-8 overlong / RASP 绕过。
3. **多格式输出**：把 gadget 输出成 Hessian / XStream / Kryo / Jackson / YAML 等格式。
4. **独立 exploit 入口**：直接运行 `com.qi4l.JYso.exploit.*` 里的 JRMP / JBoss / Jenkins / JSF / RMI 相关类。

## 总工作流

### 1. 先判断任务类型

- 用户要“起服务、给 LDAP/RMI URL、做 JNDI 路由” → 看 `references/jndi-workflows.md`
- 用户要“生成 payload / `.ser` / gadget 参数 / LF 自定义 class” → 看 `references/payload-crafting.md`
- 用户要“输出 Hessian/XStream/Jackson/Kryo 等格式” → 看 `references/format-output.md`
- 用户要“直接跑 JRMPListener / JRMPClient / JBoss 等 exploit 类” → 看 `references/exploit-entries.md`

### 2. 再决定是否要绕过

若用户提到这些约束，追加 `references/evasion-and-notes.md`：

- 路由过长
- 路由关键字被拦
- 流量层 WAF
- Java 层 RASP
- 需要隐藏回溯痕迹

### 3. 最后交付可复现命令

输出时优先给：

- 完整命令
- 明确的监听 IP / 端口 / URL
- gadget 名与 `-p` 参数语义
- 是否 Base64
- 是否用了 `-dt/-dl/-utf/-o/-i/-f/-ak`
- 若涉及自定义 class，写清楚 `LF-<path>` 的文件来源

## 高优先级判断规则

- **先看当前 runtime / 当前构建支持什么**，再信 wiki；尤其是 gadget 列表与 exploit 参数。
- **不要假设回显类或内存马模板仍内置**。wiki 已说明原模块删除，只保留通过 `LF-<class-file>` 之类方式装载自定义 class 的思路。
- **遇到长度或关键字限制，优先缩路径，再谈换链**。JYso 已提供 HTTP alias、HTTP route、AES 路由隐藏、脏数据、UTF-8 overlong 等策略。
- **多格式输出只在目标 sink 明确时使用**。否则默认还是先用标准 `-y` 工作流。

## References

- `references/jndi-workflows.md`：JNDI 启动、LDAP/RMI 路由、HTTP/AES 隐藏
- `references/payload-crafting.md`：`-y` 模式、前缀语义、`LF-`、输出参数
- `references/format-output.md`：marshalsec 风格格式开关与样例
- `references/exploit-entries.md`：独立 exploit 入口与 JRMP 示例
- `references/evasion-and-notes.md`：WAF/RASP 绕过、已删模块备注
