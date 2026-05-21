# 安全设计

> [!WARNING]
> 此代码库是在 AI 辅助下生成的。在任何真实环境中使用之前，请仔细审查其实现，尤其是密码学部分、密钥存储、网络行为以及依赖项配置。

> [!WARNING]
> ObscuraLink-MC 属于实验性软件，尚未经过独立的安全审计。其协议、实现以及密码学设计可能存在漏洞或设计缺陷。请不要依赖此模组来保护高度敏感、重要或生产环境中的关键数据。如果您需要成熟且经过充分验证的端到端加密通信工具，请考虑使用 Signal 或 SimpleX 等已经广泛验证的成熟方案。

## 算法

当前默认算法：

- KEM: CMCE / Classic McEliece `mceliece348864`
- Signature: Falcon-512
- AEAD: AES-256-GCM
- KDF: HKDF-SHA256

## 禁止项

ObscuraLink-MC 不使用：

- AES/ECB
- Java ObjectOutputStream
- Java Serializable

## Nonce

每条消息使用 `SecureRandom` 生成 96-bit AES-GCM nonce。

## Message ID

每条消息使用 `SecureRandom` 生成 128-bit message id。

## HKDF

KEM shared secret 不会直接作为 AES key。

密钥派生流程：

```text
KEM shared secret + messageId salt + context info
 -> HKDF-SHA256
 -> AES-GCM key
```

## AEAD AAD

AAD 覆盖：

- protocol version
- packet type
- flags
- sender
- receiver
- message id
- fragment info
- algorithm identifiers

## 签名覆盖范围

签名不会只签明文。

签名输入覆盖：

- AAD
- timestamp
- nonce
- KEM encapsulation
- ciphertext

## 已知限制

- TOFU 不能替代强身份认证。
- Minecraft 服务器、代理或插件可能修改或过滤聊天内容。
- Classic McEliece 数据较大，短消息会产生较高协议开销。
- 当前 session packet 结构已预留，但 PSK-only session 消息尚未作为默认发送路径启用。
- 不适用于高安全性需求，代码未经审计。
