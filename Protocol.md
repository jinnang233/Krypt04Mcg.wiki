# 协议设计

ObscuraLink-MC 不使用 Java Serializable，也不把 JSON 作为默认聊天传输结构。

消息流程：

```text
plaintext
 -> KEM + HKDF + AEAD
 -> compact binary packet
 -> Base64URL without padding
 -> chat fragments
```

## Packet 字段

二进制 packet 包含：

```text
u8   protocolVersion
u8   packetType
u8   flags
u16  senderLength
bytes senderUtf8
u16  receiverLength
bytes receiverUtf8
i64  timestampMillis
16   messageId
i16  aadFragmentIndex
i16  aadFragmentTotal
u16  kemAlgorithmLength
bytes kemAlgorithmUtf8
u16  signatureAlgorithmLength
bytes signatureAlgorithmUtf8
u16  aeadAlgorithmLength
bytes aeadAlgorithmUtf8
u16  hkdfAlgorithmLength
bytes hkdfAlgorithmUtf8
u16  nonceLength
bytes nonce
i32  kemCiphertextLength
bytes kemCiphertext
i32  ciphertextLength
bytes ciphertext
i32  signatureLength
bytes signature
```

## Packet 类型

```text
1 = KEM_MESSAGE
2 = SIGNED_KEM_MESSAGE
3 = SESSION_EXCHANGE
4 = SESSION_MESSAGE
```

## 聊天分片格式

发送到聊天框的文本格式为：

```text
[OBSCURA] <messageIdHex> <index> <total> <payload>
```

其中：

- `messageIdHex`: 128-bit message id 的 hex 表示，即 32 个 hex 字符。
- `index`: 当前分片序号，从 0 开始。
- `total`: 总分片数。
- `payload`: Base64URL 编码后的二进制 packet 片段。

