# 命令说明

所有命令都以 `/enc` 开头。

## 加密发送

```text
/enc tell <receiver> <message>
```

使用 receiver 的公钥进行 KEM 加密并发送消息。

## 加密并签名发送

```text
/enc stell <receiver> <message>
```

使用 receiver 的公钥加密，并使用自己的 Falcon 私钥签名。

接收方验签成功后会显示：

```text
[Encrypted][sender][VALID]: message
```

## 建立会话

```text
/enc exchange <receiver>
```

生成本地会话材料，并通过签名加密消息发送给对方。

当前版本已经保留会话结构，但普通 `/enc etell` 仍走签名 KEM envelope。后续可以切换为真正的 PSK AEAD session packet。

## 会话发送

```text
/enc etell <receiver> <message>
```

发送会话消息。当前实现仍使用签名 KEM envelope。

## 显示算法

```text
/enc showalgs
```

显示当前配置中的 KEM、签名和 AEAD 算法。

## 密钥命令

```text
/enc key list
/enc key fingerprint <player>
/enc key export
/enc key import <player> <data-or-file>
```

- `list`: 列出本地保存的公钥。
- `fingerprint`: 显示某玩家公钥指纹。
- `export`: 导出自己的公钥数据。
- `import`: 导入其他玩家的公钥数据或文件。

