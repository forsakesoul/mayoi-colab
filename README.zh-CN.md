# mayoi-colab

[English](README.md) · 简体中文

在 Mayoi 中预览 Jupyter 笔记本、选择代码单元并在已有 Google Colab 会话上运行。执行使用自己 Google 账号的 Colab 运行时。

## 安装

```sh
mayoi plugin install forsakesoul/mayoi-colab
```

也可以在 **插件 → 管理插件…** 输入 `forsakesoul/mayoi-colab`。安装后启用 **Google Colab**。已验证 Mayoi 0.23.6（macOS）和 Google Colab CLI 0.8.0。

## 使用

1. 在 Mayoi 打开本地工作目录和一个版本 4 的 `.ipynb`，按 **⇧⌘V** 切换源码与单元格预览。预览可离线使用。
2. 需要连接云端时，安装官方 CLI（例如 `uv tool install google-colab-cli==0.8.0`），在终端运行 `colab usage` 完成登录。若 Mayoi 找不到 CLI，在插件的 `path` 设置中填入 `command -v colab` 返回的绝对路径。CLI 管理登录和本地运行时凭据。
3. 按 **⇧⌘P** 输入 **Colab**。用 **连接 Colab 会话** 选择已有的具名 CLI 会话，再用 **在 Colab 运行笔记本单元格** 选择并执行单元格。CLI 显示为 `[?]` 的浏览器会话无法直接接回。新建运行时会按账号方案消耗计算资源。
4. **查看 Colab 作业日志** 读取指定远端文件末尾的 8 KiB，重复运行可刷新。**查看 Colab 计算单元** 显示余额和消耗速率。**从 Colab 下载文件** 接受完整路径，如 `/content/output.png`，每次在本地工作目录创建单独的下载文件夹。

Mayoi 0.23.6 默认打开 JSON 源码。使用多个项目窗口时，在发起命令的窗口完成交互；该版本部分工作区和提示框 API 使用当前前台窗口。远端功能依赖 macOS 或 Linux 上的官方 CLI，读取日志还需要 OpenSSH。已实测 NVIDIA L4 上的 CUDA 运算、异常单元、日志读取及文件下载。

[Google Colab CLI](https://github.com/googlecolab/google-colab-cli) · [Mayoi](https://github.com/sorrycc/Mayoi)
