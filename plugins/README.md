# 插件发行版本

此目录保存 EIDE 的 VS Code 扩展安装包（`.vsix`）。VSIX 本身就是插件包，按发行类型分目录保存。

- `standard/`：通用发行版，版本号形如 `3.31.x`。
- `mspm0/`：TI MSPM0 专用发行版，版本号带 `-mspm0.0`，以及固定名称 `eide-mspm0.vsix`。

安装示例：

```sh
code --install-extension plugins/standard/eide-3.31.25.vsix
```
