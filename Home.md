# Krypt04Mcg Wiki

> 本 Wiki 按 **Krypt04Mcg 0.19.0** 的 `main` 源码重新整理，更新于 **2026-09-27**。内容以当前源码、`README.md`、`SECURITY_REVIEW.md`、配置、命令和公开 API 实现为准。

> [!WARNING]
> **Krypt04Mcg 是实验性项目，不是经过独立安全审计的成熟通信工具。** 项目大量使用 AI 辅助开发，协议、密码学封装、密钥存储、网络行为、跨 Loader 兼容和依赖配置都可能仍有缺陷。不要用它保护敏感、重要、生产、监管或高价值数据。

## Krypt04Mcg 是什么

Krypt04Mcg（Krypt04Msg，意为 “Crypto for Minecraft message”）现在同时提供 **Fabric 与 NeoForge 客户端构建**。核心协议、密码学和本地存储代码共享；普通聊天传输不要求服务器安装 Mod。

当前版本主要提供：

- 普通 KEM 加密消息：`/k04m tell`
- 带后量子数字签名的 KEM 加密消息：`/k04m stell`
- 临时 KEM 会话交换：`/k04m exchange`
- 会话内 AEAD 消息：`/k04m etell`
- 本地群组与逐成员加密发送：`/k04m gtell`
- 公钥导入、导出、TOFU、人工指纹验证和不信任标记
- 自动分片、乱序重组、重复片段处理、超时清理和重放检测
- `CHAT`、`SERVER_COMMAND`、`CUSTOM_PAYLOAD` 三种聊天传输模式
- 可选加密聊天 GUI，默认按 **K** 打开
- 可选本地会话历史
- `CUSTOM_PAYLOAD` 下的可选公钥分享和加密文件传输
- **0.18.0 起**：供其他客户端 Mod 使用的 Reliable Data API
- **0.19.0 起**：自动建立/复用认证会话的 Session API
- **0.19.0 当前源码**：基于 Session API 的 `KryptSocket` 有序全双工字节流

## 当前目标环境

| 组件 | 当前配置 |
| --- | --- |
| Krypt04Mcg | `0.19.0` |
| Minecraft Java | `26.3` |
| Fabric Loader | `0.19.5` |
| Fabric API | `0.161.0+26.3` |
| NeoForge | `26.3.0.16-beta` |
| Java | `25` |
| Fabric Loom | `1.17.20` |
| Gradle | `9.5.1`（CI / wrapper 目标） |
| Bouncy Castle | `1.85.2` |

Fabric 与 NeoForge 的 Cloth Config 都是可选集成；没有 Cloth Config 时 Mod 仍能启动，但使用代码默认配置。Fabric 侧还可配合 Mod Menu 打开设置界面。

## 最短聊天使用流程

假设 Alice 和 Bob 都安装了 Krypt04Mcg：

1. 双方第一次启动后生成自己的长期 KEM 和签名密钥。
2. Alice 执行 `/k04m key export`，Bob 也执行一次。
3. 双方通过可信侧信道交换导出的公钥 JSON 和完整指纹。
4. Alice 执行 `/k04m key import Bob <文件路径>`；Bob 对 Alice 做同样操作。
5. 双方比较完整的 `KEM指纹:签名指纹`，再执行：

```text
/k04m key verify Bob <kem-fingerprint>:<signature-fingerprint>
```

6. 发送带签名的加密消息：

```text
/k04m stell Bob 你好，这是加密消息
```

7. 如果希望建立会话：

```text
/k04m exchange Bob
/k04m etell Bob 这条消息走会话密钥
```

也可以按 **K** 打开加密聊天面板。

## 聊天消息的四种核心路径

| 操作 | 加密方式 | 每条消息签名 | 典型用途 |
| --- | --- | --- | --- |
| `tell` | 对接收方长期 KEM 加密 | 否 | 有可信传输 sender 时的简单加密 |
| `stell` | 对接收方长期 KEM 加密 | 是 | 端到端发送者认证 |
| `exchange` | 签名握手 + 一次性临时 KEM | 是 | 建立认证会话 |
| `etell` | Session secret + AEAD + 序号 | 否 | 已建立会话后的连续消息 |

`etell` 不为每条消息重新做后量子签名；身份来自已签名的会话交换，后续由 AEAD、`sessionId` 和单调序号保护。

## 0.18 / 0.19：从聊天扩展为 Mod 间数据通道

Reliable Data API 使用服务器转发的：

```text
krypt04mcg:data
```

它与 `chatSendMode`、文件分享开关相互独立，默认通过 `enableDataApi=false` 关闭。其他 Mod 可以注册应用级 channel，然后发送任意 `byte[]`，并获得 `DELIVERED / REJECTED / TIMEOUT / ...` 结果。

0.19.0 的 Session API 可以复用已有 `/exchange` Session，或自动通过 Reliable Data transport 发起同一套认证交换；后续 DATA 与 ACK/NACK 可以走 `SESSION_MESSAGE`，避免每条 API 数据都重新做 KEM。

`KryptSocket` 再在 Session API 上提供 `InputStream` / `OutputStream` 风格的有序全双工字节流。详细限制与线程规则见 [Mod API](API)。

## 它保护什么，不保护什么

Krypt04Mcg 的目标是让 Minecraft 传输层不直接承载应用明文，并检查篡改、错误接收方、部分重放和密钥替换等情况。但它 **不隐藏通信元数据**：服务器通常仍能知道通信双方、时间、数据量和使用的 payload 通道；旁观者在聊天模式下还可能看到密文片段。

它也无法防止：

- Minecraft 客户端、Java 进程或操作系统本身已被攻陷
- 恶意服务器阻断、丢弃、限速、重排或延迟通信
- 首次公钥交换被中间人替换且用户没有人工核对指纹
- Mod、Relay、依赖或密码协议实现中的未知漏洞
- 通过长度、时序、频率进行流量分析
- 上层 API 使用者自己造成的逻辑、持久化或事务一致性问题

因此它更适合作为 **实验性 Mod / 密码协议练习 / Mod 间安全传输实验**，而不是现实中的高安全通信工具。

## Wiki 导航

- [安装](安装)
- [命令说明](命令说明)
- [密钥管理](密钥管理)
- [配置说明](配置说明)
- [协议](协议)
- [Mod API](API)
- [安全设计](安全设计)
- [故障排查](故障排查)
- [发布流程](发布流程)

## 相关源码入口

如果要审查当前实现，建议优先看：

- `CryptoService`：KEM、签名、AEAD、HKDF 和密钥校验
- `PacketCodec`：协议二进制格式、AAD、签名输入
- `FragmentService` / `FragmentReassembler`：聊天分片与重组
- `SessionHandshakeService` / `SessionService`：会话交换和会话状态
- `KeyStoreService` / `KeyTrustService`：公钥与信任关系
- `SensitiveFileStore`：本地敏感数据加密
- `DataTransferService` / `DataTransferCodec`：Reliable Data API、ACK/NACK、重试与 Session Data
- `Krypt04McgApi` / `KryptSession`：公开 API 入口
- `KryptSocket` / `KryptStreamRegistry`：Stream API 与流级帧
- Fabric 与 NeoForge 各自的 `Krypt04McgMod` / `OptionalSharing`：Loader 集成与 payload 注册
