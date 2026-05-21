# 安装与构建

## 运行环境

你需要：

- Java 21
- Minecraft Java 1.21.8
- Fabric Loader 0.16.14 或更高
- Fabric API
- Cloth Config

ObscuraLink-MC 会将 Bouncy Castle 加密库打包进 Mod jar。

## 本地构建

```bash
gradle build
```

构建产物位于：

```text
build/libs/
```

安装时把 ObscuraLink jar 放入 Minecraft 的 `mods` 目录，同时确保 Fabric API 和 Cloth Config 已安装。

## 本地运行客户端

```bash
gradle runClient
```

## GitHub Actions 构建

仓库配置了自动构建发布流程。推送 `v*` 标签会触发正式 Release：

```bash
git tag v0.1.0
git push origin v0.1.0
```

也可以在 GitHub Actions 页面手动触发构建。手动构建会发布为 prerelease。

