# 配置说明

Krypt04Mcg 使用 Cloth AutoConfig。

---

## 基础配置

```text
showProgress
hideEncryptedRawMessage
verboseMessages
enableCompression
showReceiveProgress
fragmentSize
sendDelayMs
```

---

## Session 配置

```text
sessionTtlMinutes
maxMessagesPerSession
rotateAfterBytes
```

---

## 接收匹配配置

```text
receiveRegexMode
receiveRegex
shadowListenMode
shadowListenRegex
```

---

## 加密算法配置

```text
kemAlgorithm
signatureAlgorithm
aeadAlgorithm
```

---

# 配置项说明

## showProgress

是否显示发送分片进度。

默认值：

```text
true
```

---

## hideEncryptedRawMessage

是否隐藏原始密文聊天消息。

建议保持开启。

默认值：

```text
true
```

---

## verboseMessages

是否显示详细调试信息。

默认值：

```text
false
```

---

## enableCompression

是否在加密前启用压缩。

默认值：

```text
true
```

压缩可以减少聊天分片数量。

---

## showReceiveProgress

是否显示接收端分片接收进度。

默认值：

```text
true
```

---

## fragmentSize

每个 fragment 的 Base64URL payload 大小。

默认值：

```text
180
```

允许范围：

```text
64 - 200
```

如果服务器聊天长度限制较严格，可以适当减小。

---

## sendDelayMs

每个分片之间的发送延迟。

默认值：

```text
250
```

允许范围：

```text
0 - 5000
```

服务器有反刷屏限制时建议调大。

---

# Session 配置

## sessionTtlMinutes

Session 生存时间（分钟）。

默认值：

```text
60
```

允许范围：

```text
5 - 1440
```

超过该时间后 Session 会被视为过期。

---

## maxMessagesPerSession

单个 Session 最大消息数。

默认值：

```text
100
```

允许范围：

```text
1 - 10000
```

超过后需要重新交换 Session。

---

## rotateAfterBytes

单个 Session 最大累计数据量（字节）。

默认值：

```text
1048576
```

即：

```text
1 MiB
```

超过后 Session 会被视为需要轮换。

---

# 接收匹配配置

## receiveRegexMode

是否启用严格 Regex 模式识别密文消息。

默认值：

```text
false
```

---

## receiveRegex

用于识别 Krypt04Mcg fragment 的 Regex。

默认值：

```text
^\[KRYPT04MCG\] .+
```

---

## shadowListenMode

是否启用 Shadow Listen 模式。

默认值：

```text
false
```

启用后可以从普通聊天消息中被动解析加密片段。

---

## shadowListenRegex

用于从聊天中提取：

- player
- message

的 Regex。

默认值：

```text
^<(?<player>[^>]+)>\s*(?<message>.*)$
```

默认适配原版 Minecraft 聊天格式：

```text
<player> message
```

如果服务器修改了聊天格式，需要自行调整。

---

# 加密算法配置

## kemAlgorithm

KEM 算法。

默认值：

```text
CMCE/mceliece348864
```

---

## signatureAlgorithm

签名算法。

默认值：

```text
Falcon-512
```

---

## aeadAlgorithm

AEAD 算法。

默认值：

```text
AES-256-GCM
```