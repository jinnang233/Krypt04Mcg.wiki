# 配置说明

ObscuraLink-MC 使用 Cloth AutoConfig。

配置项：

```text
showProgress
hideEncryptedRawMessage
verboseMessages
fragmentSize
sendDelayMs
receiveRegexMode
receiveRegex
kemAlgorithm
signatureAlgorithm
aeadAlgorithm
```

## showProgress

是否显示分片发送进度。

## hideEncryptedRawMessage

是否隐藏原始密文聊天消息。

建议保持开启。

## verboseMessages

是否显示更详细的调试提示。

## fragmentSize

每个 fragment 的 Base64URL payload 大小。

默认值：

```text
180
```

如果服务器聊天长度限制更严格，可以调小。

## sendDelayMs

每个分片之间的发送延迟。

服务器有反刷屏限制时建议调大。

## receiveRegexMode / receiveRegex

用于更严格地识别 ObscuraLink fragment。

默认前缀识别已经足够：

```text
[OBSCURA]
```

