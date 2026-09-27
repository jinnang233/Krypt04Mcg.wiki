# Mod API

[← 返回主页](Home)

> 本页对应 **Krypt04Mcg 0.19.0** 当前源码。公开入口主要位于 `dev.krypt04mcg.api`。

Krypt04Mcg 从 0.18.0 起不再只有聊天命令，还提供给其他客户端 Mod 使用的可靠字节数组传输；0.19.0 再加入可复用认证 Session 和 `KryptSocket` 字节流。

## 前置条件

双方客户端都需要：

1. 安装兼容版本 Krypt04Mcg；
2. 导入并信任对方公钥；
3. 设置 `enableDataApi=true`；
4. 所在服务器 Relay 支持 `krypt04mcg:data`；
5. 调用发送类 API 时位于 Minecraft client thread。

`krypt04mcg:data` **独立于** `chatSendMode` 和文件分享开关；没有聊天 fallback。

## Reliable Data API（0.18.0+）

最小示例：

```java
import dev.krypt04mcg.api.Krypt04McgApi;
import dev.krypt04mcg.api.DataTransfer;

Krypt04McgApi.registerReceiver("example:sync", (sender, bytes) -> {
    // sender 是经过认证的玩家名；bytes 由你的 Mod 自己解释。
});

DataTransfer transfer = Krypt04McgApi.send(
        "Alice",
        "example:sync",
        new byte[] {0, (byte) 0xff}
);

transfer.whenComplete(result -> {
    System.out.println(result.status());
});
```

也可以：

```java
Krypt04McgApi.send("example:sync", bytes);
```

此时接收者来自配置中的 `apiReceiver`。

### Receiver 注册

两种 overload 都可用：

```java
registerReceiver(String channel, Consumer<byte[]> receiver)
registerReceiver(String channel, BiConsumer<String, byte[]> receiver)
```

同一个 channel 后注册者替换前一个。注册可以发生在 client mod 初始化阶段。

应用层 `byte[]` 对 Krypt04Mcg 是 opaque data；Mod 本身不会替你定义序列化格式。

### DataTransfer 结果

| 状态 | 含义 |
| --- | --- |
| `DELIVERED` | 收到目标端认证 ACK，且远端 receiver 正常返回 |
| `REJECTED` | 远端认证 NACK：未知 channel、receiver 抛异常或容量不足 |
| `TIMEOUT` | 在重试 / deadline 内未收到确认；**不代表一定没送达** |
| `BACKPRESSURE` | 本地队列数量、字节预算或单消息大小超限，未排队 |
| `DISABLED` | API 关闭，或等待过程中被关闭 |
| `DISCONNECTED` | Relay / transport 不可用或连接关闭 |
| `FAILED` | 密钥缺失 / 改变 / 不信任、加密失败或本地 payload 发送失败 |

`transferId()` 是稳定 UUID。`completion()` 提供只读 `CompletionStage<TransferResult>`；`whenComplete(...)` 也可直接挂回调。

> [!WARNING]
> `DELIVERED` 的语义是“远端 receiver 正常返回并回 ACK”，**不是**“远端已经持久化到磁盘”或“业务事务已经提交”。需要事务语义时，上层 Mod 应自己设计业务 ID、幂等和持久化。

## Reliable Data 的边界与重试

当前实现的主要限制：

- 最多 `16` 个 pending transfer
- queued input 总预算 `16 MiB`
- 单条应用数据最多 `10 MiB`
- encrypted envelope 上限 `16 MiB`
- transport 最多 `2048` 个 fragment
- 每 client tick 最多发送 `4` 个约 12000 字符的 fragment
- 最后一片发出后等待 ACK `65 秒`
- 最多 `3` 次完整尝试
- 从 enqueue 起总 deadline `4 分钟`
- 接收端最多保留 `1024` 个 outcome 用于连接内去重 / 重发原 ACK/NACK

重试会换新的 assembly ID，但保留同一个 transfer UUID 和已经生成的认证加密包。

这提供的是 **bounded retry + deduplication**，不是跨重连 / 跨重启的 durable exactly-once。

## 线程模型

- `send` / `connect` / `session.send` / `session.close`：应在 Minecraft client thread 调用。
- 加密、签名、验签、解密和分片准备：使用单个后台 worker。
- receiver callback 和 transfer completion：回到 client thread。
- 回调应快速返回，不能阻塞等待网络结果。
- `KryptSocket` 的 `InputStream.read(...)` **可能阻塞**，绝不能放在 client thread。

## Session API（0.19.0）

```java
import dev.krypt04mcg.api.Krypt04McgApi;
import dev.krypt04mcg.api.KryptSession;

KryptSession session = Krypt04McgApi.connect("Alice");

session.send("mymod:data", bytes).whenComplete(result -> {
    System.out.println(result.status());
});

session.ready().whenComplete((connected, error) -> {
    if (error == null) {
        System.out.println(connected.sessionId());
    }
});
```

`connect` 会：

- 优先复用仍有效、身份绑定仍匹配的 `/exchange` Session；
- 否则通过 reliable `krypt04mcg:data` transport 自动发起同一套认证 exchange；
- 不暴露 session secret；
- 返回 handle，不阻塞等待握手。

`ready()` 成功只说明本地会话建立完成，不是持续在线探测。每次发送仍重新检查 trust、密钥身份、过期和 session epoch。

### Session 与聊天共享什么

Session API 与聊天 `/exchange` 共享主 session ID / secret 和轮换策略：

- `sessionTtlMinutes`
- `maxMessagesPerSession`
- `rotateAfterBytes`

API 数据也计入共享使用预算；ACK/NACK receipt 不计入 payload 字节预算。

API 为 data domain 再通过 HKDF-SHA256 派生独立 32-byte key：

```text
salt = sessionId
info = "krypt04mcg data session v1"
```

因此 API ciphertext 与普通聊天 Session ciphertext 不是同一个密钥域。

### API sequence

0.19.0 的 Session Data 使用 protocol-v4 `SESSION_MESSAGE`：

- DATA 使用偶数 wire sequence
- receipt 使用奇数 wire sequence
- 收发计数器分别持久化在加密 session record 中
- retry 重用原始已认证 packet 与 sequence，不重新占用 sequence
- 旧包在重启后也会被持久化 receive counter 拒绝

这仍然不能替代应用级数据库事务。

## Stream API / KryptSocket

公开 API：

```java
Krypt04McgApi.registerSocketReceiver("mymod:test", socket -> {
    // 回调在 client thread；如需 read，请交给 worker。
});

try (KryptSocket socket = Krypt04McgApi.connect("Alice", "mymod:test")) {
    socket.getOutputStream().write(bytes);
}
```

`KryptSocket` 在 Session API 上增加有序、全双工 byte stream。当前内部帧类型：

```text
OPEN
DATA
ACK
CLOSE
RESET
```

每个 stream 有随机 UUID。

### Stream 边界

当前源码常量：

- 单个 DATA chunk 最大 `16 KiB`
- 最多 `4` 个 chunk in-flight
- 本地 queued output 最大 `1 MiB`
- 写入不会为了背压阻塞 client thread；超过预算会抛 `IOException`
- `InputStream.read(...)` 可阻塞，应放在 worker

Stream frame 本身通过 reliable Session API 发送，所以仍继承：

- 认证 Session 加密
- Relay 路由
- Data API 的 retry / transport ACK/NACK
- trust / session epoch 检查

流自己的 ACK 与 Data API transport ACK 是两层不同机制：前者推进 byte-stream window，后者确认一个底层可靠 transfer。

`close()` 会先排空已排队并被确认的数据，再发送 CLOSE；远端 CLOSE 后 read 返回 `-1`。畸形、乱序或超容量输入会触发 RESET，后续读取抛 `IOException`。

同一个逻辑 channel 最多注册一个 socket receiver；新注册会覆盖旧 listener。

## Relay 要求

服务器只需透明转发已有：

```text
krypt04mcg:data
```

当前外层 relay 字段仍是：

```text
writeUtf(peer, 16)
writeUtf(fragment, 12100)
writeVarInt(1)
```

C2S 的 `peer` 是目标玩家；Relay 在 S2C 时必须把该字段替换为 **从服务器连接认证得到的真实发送者名**，不能信任客户端自报 sender。

应用级 channel（如 `example:sync`、`mymod:test`）在加密 envelope 内，不是 Minecraft Custom Payload channel；Relay 不需要解析应用数据。

## 版本兼容

- Reliable Data sender / ACK/NACK：双方建议 `0.18.0+`。
- Session API：双方必须 `0.19.0+`。
- Stream API：应按当前 0.19.0 实现两端同时部署。
- 0.18 把 `send` 从 `void` 改成 `DataTransfer`，虽然忽略返回值的源码调用形式仍相似，但 JVM 方法签名变化，依赖 Mod 应重新编译并声明所需 Krypt04Mcg 版本。

> [!NOTE]
> 当前 `README.md` 的 Session API 章节末尾仍残留一句 “Stream/socket APIs remain deferred”，但同一份 0.19.0 源码已经包含公开的 `KryptSocket`、`registerSocketReceiver`、`connect(player, channel)` 和 `KryptStreamRegistry` 实现。本 Wiki 以实际源码为准，将 Stream API 视为当前已实现功能。
