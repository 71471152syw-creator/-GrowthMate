# 桌面端发布指南

## 准备工作（首次配置，只需一次）

### 1. 安装 GitHub CLI
```powershell
winget install --id GitHub.cli -e
```
安装完成后登录（需要浏览器授权）：
```powershell
gh auth login --web -h github.com
```

### 2. 配置腾讯云 COS 凭证
在项目根目录创建 `.env.release` 文件：
```
COS_SECRET_ID=你的腾讯云SecretId
COS_SECRET_KEY=你的腾讯云SecretKey
COS_BUCKET=growthmate-syw-1384682515
COS_REGION=ap-guangzhou
COS_CDN_BASE=https://dl.growthmate.cn
```

---

## 每次发布流程

### Step 0：修改版本号
打开 `packages/desktop/package.json`，修改 `version` 字段：
```json
{
  "version": "1.1.3"
}
```

### Step 1：编写更新日志
打开 `packages/website/src/lib/changelog-data.ts`，在数组最前面插入新条目：
```typescript
{
  version: '1.1.3',
  date: '2026-xx-xx',
  type: 'patch',          // major / minor / patch
  description: '简短描述',
  changes: [
    {
      category: '✨ 新功能',
      items: ['功能描述1', '功能描述2'],
    },
    {
      category: '🐛 问题修复',
      items: ['修复内容1', '修复内容2'],
    },
  ],
},
```

> ⚠️ 更新日志必须在发布前确认，这是发布脚本的第一个交互步骤。

### Step 2：打包桌面端
```powershell
cd packages/desktop
pnpm build:main
pnpm build
pnpm electron-builder --win --publish never
```
打包完成后安装包输出到：
```
packages/desktop/release-new/成长助手 GrowthMate Setup x.x.x.exe
```

### Step 3：执行发布脚本（自动完成后续全部步骤）
```powershell
# 在项目根目录执行
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
.\scripts\release-desktop.ps1
```

脚本会自动完成：

| 步骤 | 内容 |
|------|------|
| 确认更新日志 | 显示 changelog 内容，输入 y 确认后继续 |
| 上传到腾讯云 COS | 国内用户主线，CDN 加速 |
| 上传到 GitHub Releases | 海外用户备线，自动创建 Release |
| 更新 MinIO latest.json | 版本号 + 双线路下载地址 |
| 构建并部署官网 | changelog 页面同步更新 |

---

## 发布后检查

| 检查项 | 地址 |
|--------|------|
| 官网下载页版本号 | https://www.growthmate.cn/download |
| 官网更新日志 | https://www.growthmate.cn/changelog |
| GitHub Release | https://github.com/71471152syw-creator/-GrowthMate/releases |
| 桌面端点击"检查更新" | 应提示有新版本可用 |

---

## 文件说明

| 文件 | 说明 |
|------|------|
| `scripts/release-desktop.ps1` | 一键发布脚本 |
| `scripts/upload-release-to-cos.mjs` | COS 上传子脚本（被发布脚本调用） |
| `scripts/deploy-website.ps1` | 仅部署官网（不含安装包上传） |
| `scripts/latest.json` | 上传 MinIO 用的临时文件，自动生成 |
| `packages/desktop/package.json` | 桌面端版本号 |
| `packages/website/src/lib/changelog-data.ts` | 官网更新日志数据 |

---

## 双线路下载机制

桌面端 `UpdateService.cjs` 下载逻辑：
1. 优先从腾讯云 CDN 下载（`downloadUrl`）
2. 连接超时 20 秒或报错，自动切换 GitHub Releases（`githubDownloadUrl`）
3. 两条线路均失败才提示用户下载错误

`latest.json` 结构：
```json
{
  "version": "1.1.2",
  "releaseDate": "2026-05-07T00:00:00Z",
  "downloadUrl": "https://dl.growthmate.cn/releases/...",
  "githubDownloadUrl": "https://github.com/.../releases/download/v1.1.2/...",
  "fileSize": 296332596,
  "releaseNotes": ["更新内容1", "更新内容2"]
}
```

---

## 常见问题

**Q: gh auth login 每次都要重新登录？**
A: 正常，`gh` 的 token 存在系统 keyring 里，新 PowerShell 窗口首次使用时需要刷新 PATH：
```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```

**Q: COS 上传失败？**
A: 检查 `.env.release` 文件中的 `COS_SECRET_ID` 和 `COS_SECRET_KEY` 是否有效。

**Q: 用户点检查更新没有反应？**
A: 确认 `latest.json` 中 `version` 字段已更新，且比用户当前版本号更高。

**Q: 海外用户下载 GitHub 的文件叫什么名字？**
A: `gh release upload` 上传时使用原始文件名（含中文），GitHub 会自动 URL 编码。
