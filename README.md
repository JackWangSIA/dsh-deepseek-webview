[简体中文](README.md) · [English](README.en.md)

# dsh-deepseek-webview · 网页端

在 DSH 桌面端里直接打开 [chat.deepseek.com](https://chat.deepseek.com)。不用切浏览器，不用重新登录。

![网页端面板：左上角面板列的地球图标，主区域整屏打开 chat.deepseek.com](assets/screenshot-1.jpg)

## 功能

- **左上角一个入口**：点地球图标，全屏打开网页端
- **登录状态常驻**：重启 DSH 通常不用重新登录
- **Ctrl + 滚轮缩放**：像浏览器一样调整页面大小，比例会记住
- **深度思考默认折叠**：思考过程只留一行标题，点击即可展开
- **只放行 deepseek.com**：其他链接交给系统浏览器

## 安装

```bash
dsh plugin --profile desktop add github:JackWangSIA/dsh-deepseek-webview
```

装完重启 DSH，左上角面板列会出现地球图标。

## 使用

1. 点左上角的地球图标
2. 第一次打开时登录 DeepSeek 账号
3. 顶部工具条可以刷新、转到系统浏览器；按住 Ctrl 滚动滚轮可缩放页面

## 说明

- 仅支持 DSH 桌面端；网页版 DSH 会提示不支持
- 登录信息只保存在本机，不上传、不联网

## 来源

本项目基于 [YokiMohan/dsh-webview](https://github.com/YokiMohan/dsh-webview) 修改，遵循 MIT 许可。代码、文档和图标由 AI 生成。

---

# English

[简体中文](README.md) · [English](README.en.md)

Open [chat.deepseek.com](https://chat.deepseek.com) right inside DSH Desktop. No extra browser window, no re-login.

## Features

- **One entry**: click the globe icon in the top-left panel rail to open the full-screen web panel
- **Stay signed in**: a DSH restart usually needs no re-login
- **Ctrl + wheel zoom**: resize the page like a browser, and the level is remembered
- **Thinking collapsed by default**: DeepSeek's reasoning shows as one title line; click to expand it
- **deepseek.com only**: other links open in your system browser

## Install

```bash
dsh plugin --profile desktop add github:JackWangSIA/dsh-deepseek-webview
```

Restart DSH; the globe icon appears in the top-left panel rail.

## Usage

1. Click the globe icon
2. Sign in to your DeepSeek account once
3. The toolbar offers reload and open-in-browser; hold Ctrl and scroll to zoom

## Notes

- Desktop only; the web build of DSH shows an unsupported notice
- Sign-in data stays on your machine and is never uploaded

## Origin

Based on [YokiMohan/dsh-webview](https://github.com/YokiMohan/dsh-webview), MIT licensed. Code, docs and icon are AI-generated.
