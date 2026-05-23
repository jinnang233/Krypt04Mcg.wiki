# 命令说明

所有命令都以 `/enc` 开头。

## 加密发送

```text
/enc tell <receiver> <message>
```

使用 receiver 的公钥进行 KEM 加密并发送消息。

---

## 加密并签名发送

```text
/enc stell <receiver> <message>
```

使用 receiver 的公钥加密，并使用自己的 Falcon 私钥签名。

接收方验签成功后会显示：

```text
[Encrypted][sender][VALID]: message
```

---

## 建立会话

```text
/enc exchange <receiver>
```

与目标玩家交换会话材料并建立会话。

---

## 会话发送

```text
/enc etell <receiver> <message>
```

通过当前会话发送消息。

---

## 群组消息

### 创建群组

```text
/enc group create <name> <member1,member2,...>
```

创建本地群组。

成员可以使用空格或逗号分隔。

示例：

```text
/enc group create test alice,bob,charlie
```

### 列出群组

```text
/enc group list
```

列出本地保存的群组。

### 删除群组

```text
/enc group delete <name>
```

删除本地群组。

### 群组发送

```text
/enc gtell <group> <message>
```

向群组中的所有成员分别发送加密消息。

---

## 重发消息

### 重发最后一条消息

```text
/enc resend
```

### 按消息 ID 重发

```text
/enc resend <messageId>
```

---

## Session 管理

### 列出 Session

```text
/enc session list
```

显示当前 Session 状态。

### 清除 Session

```text
/enc session clear <player>
```

删除与指定玩家的 Session。

### 刷新 Session

```text
/enc session refresh <player>
```

重新与目标玩家交换 Session。

---

## 状态信息

```text
/enc status <player>
```

显示：

- 公钥状态
- 信任状态
- 指纹
- Session 状态
- 最后成功解密时间
- 当前算法配置

---

## 显示算法

```text
/enc showalgs
```

显示当前配置中的：

- KEM
- Signature
- AEAD

算法。

---

## 密钥命令

### 列出公钥

```text
/enc key list
```

列出本地保存的公钥。

### 查看指纹

```text
/enc key fingerprint <player>
```

显示指定玩家的公钥指纹。

### 导出自己的公钥

```text
/enc key export
```

导出自己的公钥数据。

### 导入公钥

```text
/enc key import <player> <data-or-file>
```

导入其他玩家的公钥数据或文件。

导入后默认标记为 TOFU trusted。

---

## 信任管理

### 手动信任

```text
/enc key trust <player>
```

将目标玩家标记为 TOFU trusted。

### 验证指纹

```text
/enc key verify <player> <fingerprint>
```

验证指纹并标记为 VERIFIED。

### 手动确认

```text
/enc key confirm <player>
```

直接标记为 VERIFIED。

### 标记为不可信

```text
/enc key distrust <player>
```

将目标玩家标记为 DISTRUSTED。