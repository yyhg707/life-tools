# 生活工具箱

个人生活小工具合集，纯静态网页，部署在 GitHub Pages，可在 iPhone 上“添加到主屏幕”当 App 用。

网页地址：https://yyhg707.github.io/life-tools/

## 装到 iPhone

1. 用 Safari 打开上面的地址。
2. 点底部“分享”按钮，选“添加到主屏幕”。
3. 之后从桌面图标打开，全屏运行，没网时也能打开上次加载过的页面。

单个工具也可以这样单独加到主屏幕。

## 目录

```
index.html            首页（工具列表）
shared/base.css       公共样式
tools/<工具名>/        每个工具一个目录，入口是 index.html
icons/                主屏幕图标
manifest.webmanifest  “添加到主屏幕”的配置
sw.js                 离线缓存
```

## 加一个新工具

1. 新建 `tools/<工具名>/index.html`，引用 `../../shared/base.css`。
2. 在首页 `index.html` 的 `TOOLS` 列表里加一行。
3. 推送到 `main`，一两分钟后网页自动更新。

数据默认存在手机浏览器本地（localStorage），不上传。
