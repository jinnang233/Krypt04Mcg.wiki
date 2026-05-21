# 安全设计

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
