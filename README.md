# 纯洁的纯洁哥

由 **纯洁的纯洁哥** 开发的 3D 实时物理互动项目，纯前端静态架构，无需构建步骤。

## 在线预览

- **腾讯云 EdgeOne**：https://filament.edgeone.dev
- **GitHub Pages**：https://samuel919-star.github.io/filament/

## 功能特点

- **实时 3D 物理交互**：支持多材质切换、粗细与弹性调节、实时破损与复原以及裙摆物理牵拉。
- **真人四大人种肤质切换**：支持白人、黄种人、黑种人、拉美人真实光学皮肤着色，并同步更新真人男手肤色。
- **真实男手与实时触碰音效**：写实男性手部建模与 Web Audio 实时触碰、轻抚与拉伸摩擦音效。
- **背景音乐稳定加载**：支持自动重试加载与柔和 Web Audio 氛围音兜底。

## 自动推送到腾讯云 COS / CloudBase

仓库内置 GitHub Actions 自动部署工作流 [`.github/workflows/deploy-tencent.yml`](.github/workflows/deploy-tencent.yml)。

进入 GitHub 仓库的 **Settings → Secrets and variables → Actions → New repository secret** 添加对应密钥即可自动部署：

- **通用密钥**：`TENCENT_SECRET_ID`、`TENCENT_SECRET_KEY`
- **CloudBase 静态托管**：`TCB_ENV_ID`
- **腾讯云 COS 静态托管**：`COS_BUCKET`、`COS_REGION`
