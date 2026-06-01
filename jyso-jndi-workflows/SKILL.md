---
name: jyso-jndi-workflows
description: JYso 的 JNDI 服务启动、LDAP/RMI 路由构造、本地工厂利用、远程类加载与路由隐藏工作流。用于需要启动 `-j` 模式、选择 `/basic` `/elprocessor` `/groovy` `/jdbc1` `/snakeyaml` `/xstream` 等路径、压缩超长 payload、或通过 HTTP/AES 隐藏 LDAP/RMI 路由时。
---

# JYso JNDI Workflows

按下面顺序工作：先确认服务监听与认证要求，再选路由类型，最后决定是否需要隐藏路由。

## 快速决策

1. 需要启动 JNDI 基础设施时，先看 `references/startup-and-hiding.md`。
2. 需要为目标栈挑选 LDAP/RMI 路由时，先看 `references/routes.md`。
3. 需要缩短、改写、加密路径以绕过长度/关键字限制时，回到 `references/startup-and-hiding.md` 的隐藏章节。

## 启动流程

- 默认入口：`java -jar JYso-<version>.jar -j`
- 常用补充：`-i` 绑定 IP，`-lP`/`-rP`/`-hP` 调整 LDAP/RMI/HTTP 端口。
- 需要认证时，加 `-u` 与 `-p`。
- 需要 LDAPS/TLS 代理时，加 `-t -cF <jks> -kP <password>`。
- 需要 AES 路由隐藏时，启动时固定 `-ak <16-byte-key>`，并确保后续所有路由都按同一 key 处理。

## 选路由时的判断原则

- 目标允许远程类加载时，优先 `/basic/<class>`。
- 目标存在本地工厂类时，优先 `/elprocessor`、`/groovy`、`/snakeyaml`、`/xstream`、`/memoryxxe` 这类本地 gadget/factory 路由。
- 需要把 LDAP 请求转成 RMI 语义时，用 `/ldap2rmi/...`。
- 需要自定义 JDBC URL 时，先确认 JDK `< 20`，再看 `/jdbc1/...` 模板。
- 需要把反序列化字节直接塞进 `javaSerializedData` 时，用 `Deserialization` 路由并与 `jyso-payload-crafting` 配合。

## 路由隐藏原则

- 只是请求过长：优先 `setPathAlias`。
- 路由关键字会被拦：优先 `setRoute`，让 LDAP 侧路径尽量短。
- 既想缩短又想减轻回溯：使用 `-ak` + AES 路由。
- 需要从 HTTP 处带参数时，先发 HTTP 设置请求，再触发 JNDI lookup。

## 交付时要显式写出

- 启动命令
- 监听地址与端口
- 选中的具体 LDAP/RMI URL
- 是否依赖目标本地库
- 是否用了 `setPathAlias` / `setRoute` / AES key

## References

- `references/routes.md`：按利用原语归纳的 LDAP/RMI 路由清单
- `references/startup-and-hiding.md`：启动参数、认证、TLS、HTTP/AES 隐藏技巧
