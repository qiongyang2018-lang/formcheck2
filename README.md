# FormCheck AI 🏋️

AI 健身动作分析工具 — 上传图片，获得专业评分和改进建议。

## 功能

- 选择动作类型（平板支撑、深蹲、俯卧撑等9种）
- 上传图片或视频
- AI 自动分析并输出：
  - 10分制评分（姿态/发力/稳定性三维评估）
  - 问题诊断（红/黄/绿分级）
  - 专属改进建议
  - 姿态对比图解（红线标问题，绿线标标准）

## 部署到 Vercel（10分钟，免费）

### 第一步：准备文件

下载本项目，文件结构如下：
```
formcheck/
├── api/
│   └── analyze.js      ← 后端中转（保护 API Key）
├── public/
│   └── index.html      ← 前端页面
└── vercel.json         ← Vercel 配置
```

### 第二步：上传到 GitHub

1. 去 [github.com](https://github.com) 注册/登录
2. 点击右上角 **+** → **New repository**
3. 仓库名填 `formcheck`，选 Public，点 **Create repository**
4. 点击 **uploading an existing file**，把上面三个文件夹全部拖进去
5. 点击 **Commit changes**

### 第三步：部署到 Vercel

1. 去 [vercel.com](https://vercel.com)，用 GitHub 账号登录
2. 点击 **Add New Project**
3. 找到 `formcheck` 仓库，点 **Import**
4. **Root Directory** 不用改，直接点 **Deploy**
5. 等待约1分钟，部署完成 ✅

### 第四步：配置 API Key（关键）

1. 去 [console.anthropic.com](https://console.anthropic.com) 获取你的 API Key
2. 在 Vercel 项目页面，点击 **Settings** → **Environment Variables**
3. 添加：
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: 粘贴你的 API Key（sk-ant-xxxx...）
4. 点击 **Save**
5. 回到 **Deployments**，点击最新部署旁边的 **...** → **Redeploy**

### 完成！

Vercel 会给你一个链接，例如：
```
https://formcheck-xxx.vercel.app
```

把这个链接发给任何人，他们都可以直接使用，无需注册。

## 费用说明

- **Vercel 托管**：免费（每月100GB流量）
- **Anthropic API**：按使用量计费，分析一张图片约消耗 $0.003（约2分钱人民币）
- API Key 由你管理，所有用户共用你的额度

## 本地测试

直接用浏览器打开 `public/index.html` 即可预览界面（分析功能需要部署后才能用）。
