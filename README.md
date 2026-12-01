# 纯洁的纯洁哥 · 3D 织物互动实验室

基于 Three.js 与自定义 GLSL 着色器构建的纯前端 3D 织物物理互动项目，无需构建步骤，可直接部署为静态站点。

## 在线预览

- **GitHub Pages**：`https://samuel919-star.github.io/filament/`

## 功能特点

- **实时 3D 织物交互**：支持丝袜（多材质/纱线粗细/弹性调节、实时抽丝破损与复原）与百褶裙摆物理牵拉。
- **真人四大人种肤质切换**：支持白人、黄种人、黑种人、拉美人真实光学皮肤着色，并同步更新真人男手肤色。
- **真实男手与实时触碰音效**：定制化写实男性手部建模与 Web Audio 实时织物触碰、轻抚与拉伸摩擦音效。
- **背景音乐稳定加载**：支持自动重试加载与柔和 Web Audio 氛围音兜底。

## 自动推送到腾讯云 COS / CloudBase

仓库已内置 GitHub Actions 自动部署工作流 [`.github/workflows/deploy-tencent.yml`](.github/workflows/deploy-tencent.yml)。

只需进入 GitHub 仓库的 **Settings → Secrets and variables → Actions → New repository secret** 添加对应密钥，之后每次推送到 `main`（或在 Actions 页面手动点击 **Run workflow**）即可自动部署：

### 通用密钥（必填）
- `TENCENT_SECRET_ID`：腾讯云 API 密钥 SecretId
- `TENCENT_SECRET_KEY`：腾讯云 API 密钥 SecretKey

### 方式一：推送到腾讯云 CloudBase 静态托管
- `TCB_ENV_ID`：CloudBase 环境 ID（例如 `prod-xxxxxxxx`）

### 方式二：推送到腾讯云 COS 静态网站托管
- `COS_BUCKET`：COS 存储桶名称（含 APPID，例如 `my-bucket-1250000000`）
- `COS_REGION`：COS 地域（例如 `ap-guangzhou`、`ap-shanghai`、`ap-beijing`）

> 也可以直接在腾讯云 **EdgeOne Pages** 或 **CloudBase 控制台** 关联本 GitHub 仓库（`main` 分支，构建命令留空，输出目录 `.`），无需配置密钥。
