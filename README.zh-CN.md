<p align="center">
  <a href="https://geneloop.ai">
    <img src="./assets/geneloop-icon.png" alt="GeneLoop" width="76" height="76">
  </a>
</p>

<h1 align="center">GeneLoop</h1>

<p align="center">
  <strong>让经验成为可执行的能力</strong>
</p>

<p align="center">
  <a href="./README.md">English</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://geneloop.ai">官网</a> ·
  <a href="https://geneloop.ai/login?theme=lattice">网页端</a> ·
  <a href="https://geneloop.ai/desktop.html">桌面端</a> ·
  <a href="https://geneloop.ai/plugin.html">DSH 插件</a> ·
  <a href="https://geneloop.ai/journal.html">研究与评测</a> ·
  <a href="https://discord.gg/b76zfjHkk6">Discord</a>
</p>

---

**GeneLoop** 是一个面向真实任务的效率自进化智能体平台：它能从已完成任务的真实执行中自动沉淀并验证可复用的步骤，让后续相似任务直接复用已有能力，减少重复推理与等待。

本仓库为 GeneLoop 官方**公开门面与反馈中心**，用于汇集各端入口、更新日志、Bug 反馈与功能建议（核心业务代码闭源维护）。

## 快速上手（三端入口）

| 产品形态 | 适用场景 | 入口 / 下载 |
| :--- | :--- | :--- |
| **GeneLoop 网页端** | 无需安装客户端，打开浏览器即可直接体验 | [立即登录使用 →](https://geneloop.ai/login?theme=lattice) |
| **GeneLoop 桌面端** | 直接在本地文件夹处理论文、表格、PPT 与视频，无需反复上传 | [桌面端页面 →](https://geneloop.ai/desktop.html) · [macOS（Apple 芯片）](https://geneloop.ai/downloads/desktop/macos-arm64) · [Windows（64 位）](https://geneloop.ai/downloads/desktop/windows-x64) |
| **GeneLoop 插件** | 为 DeepSeek Harness（`0.1.7–0.4.x`）提供本地验证复用能力 | [安装与使用说明 →](https://geneloop.ai/plugin.html) |

> **桌面端首次启动提示：** 当前预览版安装包尚未代码签名。**macOS** 首次运行请右键点击 **GeneLoop Desktop** 并选择 **打开**；**Windows** 如弹出 SmartScreen 提示，请点击 **更多信息 → 仍要运行**。

**一键安装插件（DeepSeek Harness）：**

```sh
# macOS / Linux
curl -fsSL https://geneloop.ai/install.sh | sh
```

```powershell
# Windows（PowerShell 5.1 / 7）
& ([scriptblock]::Create((irm https://geneloop.ai/install.ps1)))
```

## 模型接入方式

- **官方免费额度：** 网页端与桌面端内置免费额度，登录即可开箱体验。
- **自定义 API Key（BYOK）：** 支持在设置中随时配置个人 API Key 与自定义 Base URL。

## 问题反馈与建议

- **GitHub Issues（主反馈中心）：** 前往 [Issues 列表](https://github.com/jingyio/geneloop-public-preview/issues) 查看已知问题，或点击右上角 `New issue` 按模板提交 **Bug 反馈** / **功能建议**。
- **官方反馈邮箱：** [support@geneloop.ai](mailto:support@geneloop.ai)（适合手机端不方便登录 GitHub，或需附带隐私信息时使用）。

> ⚠️ **安全提醒：** 在公开 Issue 中提交截图或日志前，请务必隐去您的个人 `API Key`、令牌及敏感文件信息。

## 加入用户社区

- **微信交流群：** 访问官网 [geneloop.ai](https://geneloop.ai) 页脚点击「微信交流群」扫码加入（如遇群满或无法扫码，请联系 [support@geneloop.ai](mailto:support@geneloop.ai)）。
- **Discord 社区：** [discord.gg/b76zfjHkk6](https://discord.gg/b76zfjHkk6)（含公告、日常交流、Bug 反馈与功能建议频道）。

## 更多信息

- **更新日志：** [CHANGELOG.md](./CHANGELOG.md)
- **GenePool 能力池：** [geneloop.ai/genepool.html](https://geneloop.ai/genepool.html)
- **研究与评测报告：** [geneloop.ai/journal.html](https://geneloop.ai/journal.html)
- **信任与隐私说明：** [geneloop.ai/trust.html](https://geneloop.ai/trust.html)
