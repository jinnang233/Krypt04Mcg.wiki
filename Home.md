# Krypt04Mcg Wiki

> 本 Wiki 按 **Krypt04Mcg 0.15.1** 的 `main` 源码重新整理，更新于 **2026-09-12**。内容以当前源码、`README.md`、`SECURITY_REVIEW.md` 和配置/命令实现为准。

> [!WARNING]
> **Krypt04Mcg 是实验性项目，不是经过独立安全审计的成熟通信工具。** 项目大量使用 AI 辅助开发，协议、密码学封装、密钥存储、网络行为和依赖配置都可能仍有缺陷。不要用它保护敏感、重要、生产、监管或高价值数据。

## Krypt04Mcg 是什么

Krypt04Mcg（Krypt04Msg，意为 “Crypto for Minecraft message”）是一个 **Fabric 客户端 Mod**。它把加密后的数据包编码成 Base64URL，再分成多个 Minecraft 消息片段进行传输。

当前版本主要提供：

- 普通 KEM 加密消息：`/k04m tell`
- 带后量子数字签名的 KEM 加密消息：`/k04m stell`
- 临时 KEM 会话交换：`/k04m exchange`
- 会话内 AEAD 消息：`/k04m etell`
- 本地群组与逐成员加密发送：`/k04m gtell`
- 公钥导入、导出、TOFU、人工指纹验证和不信任标记
- 自动分片、乱序重组、重复片段处理、超时清理和重放检测
- `CHAT`、`SERVER_COMMAND`、`CUSTOM_PAYLOAD` 三种传输模式
- 可选加密聊天 GUI，默认按 **K** 打开
- 可选本地会话历史
- `CUSTOM_PAYLOAD` 模式下的可选公钥分享和加密文件传输

## 当前目标环境

| 组件 | 当前配置 |
| --- | --- |
| Krypt04Mcg | `0.15.1` |
| Minecraft Java | `26.2` |
| Fabric Loader | `0.19.5`（Mod 元数据要求 `>=0.19.2`） |
| Fabric API | `0.160.0+26.2` |
| Java | `25` |
| Fabric Loom | `1.17.20` |
| Gradle Wrapper | `9.5.1` |
| Bouncy Castle | `1.85.2` |

Cloth Config 和 Mod Menu 都是可选依赖。没有 Cloth Config 时，Krypt04Mcg 仍能运行，但会使用代码中的默认配置，也没有 Mod Menu 配置界面。

## 最短使用流程

假设 Alice 和 Bob 都安装了 Krypt04Mcg：

1. 双方第一次启动后会生成自己的长期 KEM 和签名密钥。
2. Alice 执行 `/k04m key export`，Bob 也执行一次。
3. 双方通过可信的侧信道交换 `self-public.json` 和完整指纹。
4. Alice 执行 `/k04m key import Bob <文件路径>`；Bob 对 Alice 做同样操作。
5. 双方比较完整的 `KEM指纹:签名指纹`，然后执行：

```text
/k04m key verify Bob <kem-fingerprint>:<signature-fingerprint>
```

6. 发送带签名的加密消息：

```text
/k04m stell Bob 你好，这是加密消息
```

7. 如果希望建立临时会话：

```text
/k04m exchange Bob
/k04m etell Bob 这条消息走会话密钥
```

也可以按 **K** 打开加密聊天面板，在 GUI 中选择“交换 / 不签名 / 会话 / 发送”。

## 先理解四种消息

| 操作 | 加密方式 | 每条消息签名 | 典型用途 |
| --- | --- | --- | --- |
| `tell` | 对接收方长期 KEM 加密 | 否 | 有可信传输发送者身份时的简单加密 |
| `stell` | 对接收方长期 KEM 加密 | 是 | 更直接的端到端发送者认证 |
| `exchange` | 签名会话握手 + 一次性临时 KEM | 是 | 建立会话 |
| `etell` | 会话密钥 + AEAD + 序号 | 否 | 建立会话后的连续消息 |

`etell` 不为每条消息再做后量子签名。它依靠已经签名并绑定身份的会话交换，以及后续 AEAD、`sessionId` 和单调序号进行认证。

## 它保护什么，不保护什么

Krypt04Mcg 的目标是让普通 Minecraft 聊天不直接出现明文，并对篡改、错误接收方、部分重放、密钥替换等情况进行检查。但它 **不隐藏通信元数据**：服务器通常仍能知道谁在发送数据，某些模式下还能直接知道目标玩家；旁观者也可以看到或记录密文片段。

它也无法防止：

- 你的 Minecraft 客户端、Java 进程或操作系统本身已被攻陷
- 恶意服务器阻断、丢弃、限速或延迟你的消息
- 首次公钥交换时被中间人替换，而你又没有人工核对指纹
- 对协议实现中尚未发现的漏洞
- 通过消息长度、时序、频率等进行流量分析

因此它更适合作为 **实验性 Mod / 密码协议练习 / 朋友之间的加密玩法**，而不是现实中的高安全通信工具。

## Wiki 导航

- [安装](安装)
- [命令说明](命令说明)
- [密钥管理](密钥管理)
- [配置说明](配置说明)
- [协议](协议)
- [安全设计](安全设计)
- [故障排查](故障排查)
- [发布流程](发布流程)

## 相关源码入口

如果要审查实现，建议优先看这些类：

- `CryptoService`：KEM、签名、AEAD、HKDF 和密钥校验
- `PacketCodec`：协议二进制格式、AAD、签名输入
- `FragmentService` / `FragmentReassembler`：聊天分片与重组
- `ChatSendService` / `ChatReceiveHandler`：发送和接收主流程
- `SessionHandshakeService` / `SessionService`：会话交换和会话状态
- `KeyStoreService` / `KeyTrustService`：公钥与信任关系
- `SensitiveFileStore`：本地敏感数据加密
- `OptionalSharing` / `FileTransferCodec`：可选公钥、文件通道
