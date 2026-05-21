# 发布流程

仓库包含 GitHub Actions workflow：

```text
.github/workflows/release.yml
```

## 正式发布

推送 `v*` 标签：

```bash
git tag v0.1.0
git push origin v0.1.0
```

Actions 会：

1. Checkout 仓库。
2. 设置 Java 21。
3. 设置 Gradle 8.14.3。
4. 运行 `gradle build --no-daemon`。
5. 收集 `build/libs/*.jar`。
6. 创建 GitHub Release。
7. 上传非 sources、非 dev 的 jar。

## 手动发布

可以在 GitHub Actions 页面运行 `workflow_dispatch`。

手动构建会生成 prerelease，标签名类似：

```text
manual-<run_number>
```

## 发布前检查

建议发布前确认：

- `gradle build` 通过。
- README 支持版本正确。
- `fabric.mod.json` 版本和许可证正确。
- Release jar 能被 Fabric Loader 加载。

