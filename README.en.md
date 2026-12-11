[简体中文](README.md) · [English](README.en.md)

# dsh-deepseek-webview · Web panel

Open [chat.deepseek.com](https://chat.deepseek.com) right inside DSH Desktop. No extra browser window, no re-login.

![The web panel: the globe icon in the top-left panel rail, chat.deepseek.com filling the main area](assets/screenshot-1.jpg)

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
