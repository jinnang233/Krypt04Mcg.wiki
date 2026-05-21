# 密钥管理

## 存储目录

ObscuraLink-MC 使用以下目录：

```text
config/obscuralink/
  keys/
    private/
    public/
  sessions/
  cache/
```

私钥和公钥分开存储。

## 自动生成密钥

首次启动客户端时，ObscuraLink-MC 会自动生成：

- CMCE KEM 密钥对
- Falcon-512 签名密钥对

## 公钥导出

运行：

```text
/enc key export
```

它会输出一段 Base64URL 文本。把这段文本通过可信渠道发给对方。

## 公钥导入

运行：

```text
/enc key import <player> <exported-data>
```

也可以传入文件路径：

```text
/enc key import <player> <path-to-public-key-file>
```

## TOFU 规则

TOFU 是 Trust On First Use。

规则：

- 第一次导入某玩家公钥时自动信任。
- 如果之后同名玩家公钥变化，ObscuraLink-MC 会拒绝静默覆盖。
- 如果确实需要更换公钥，应手动检查并删除旧公钥文件。

## 指纹核对

建议通过其他渠道核对指纹：

```text
/enc key fingerprint <player>
```

