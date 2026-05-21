# 故障排查

## GitHub Actions 找不到 Mojang 或 remapped 依赖

确保不要在 `settings.gradle` 中使用：

```gradle
RepositoriesMode.FAIL_ON_PROJECT_REPOS
```

Fabric Loom 需要注入自己的 Minecraft、Mojang 和 remapped 仓库。

## CMCEParameterSpec 找不到 mceliece348864r3

Bouncy Castle JCA `CMCEParameterSpec` 使用：

```java
CMCEParameterSpec.mceliece348864
```

`mceliece348864r3` 是轻量级 `CMCEParameters` API 中的名字。

## 收不到或解不开消息

检查：

- 是否已经导入对方公钥。
- receiver 名称是否和密钥记录一致。
- 服务器是否截断聊天消息。
- `fragmentSize` 是否过大。
- 是否有聊天过滤插件修改 Unicode、Base64URL 或空格。

## 验签失败

可能原因：

- 发送方签名公钥不匹配。
- 公钥被替换。
- 聊天内容被服务器或插件修改。
- 分片拼接数据损坏。

## 发送太慢或刷屏

调节：

```text
sendDelayMs
fragmentSize
```

Classic McEliece 和 Falcon 的数据较大，签名短消息也可能产生多个聊天分片。

