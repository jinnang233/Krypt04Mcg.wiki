# Krypt04Mcg Wiki

Krypt04Mcg是一个 Minecraft Fabric 客户端 Mod，用普通聊天频道传输后量子加密聊天数据。

它的核心目标是：

- 在不依赖服务端插件的情况下发送加密消息。
- 使用后量子 KEM 和签名算法保护消息内容与上下文。
- 用紧凑二进制协议减少聊天长度开销。
- 自动分片、重组、解密和显示消息。
- 提供 TOFU 公钥管理和基础配置系统。

> 注意：该项目由 AI 协助生成。请在真实使用前仔细审查代码，尤其是密码学实现、密钥存储、依赖打包和聊天发送逻辑。

> [!WARNING]
> Krypt04Mcg 是**实验性**软件，**尚未经过独立的安全审计**。其协议、实现以及密码学设计**可能存在漏洞或设计缺陷**。请勿依赖该模组来保护高敏感、重要或生产关键的数据。如果您需要成熟且经过长期验证的端到端加密通信工具，请考虑使用诸如 Signal 或 SimpleX 等成熟方案。

## 快速入口

- [安装与构建](Installation)
- [命令说明](Commands)
- [密钥管理](Key-Management)
- [协议设计](Protocol)
- [安全设计](Security)
- [配置说明](Configuration)
- [故障排查](Troubleshooting)
- [发布流程](Release-Workflow)

## 当前支持版本

- Minecraft Java: `26.1.2`
- Fabric Loader: `0.19.2`
- Fabric API: `0.149.0+26.1.2`
- Java: `25`

