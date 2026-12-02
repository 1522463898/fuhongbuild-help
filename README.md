# FuHongBuild · 功能与导入格式总览

纯前端的 Markdown 渲染页，用于展示 FuHongBuild-N 支持的环境、导入格式与配置项说明。

## 在线预览

https://1522463898.github.io/fuhongbuild-help/

## 工作方式

- 页面启动后请求 `https://build.fuhongweb.cn/docs/feature-guide.md`
- 内置轻量 Markdown 渲染器，无第三方依赖
- 自动移除「第一次使用先看 快速开始教程」一节，并在首段追加购买链接
- 文档中的相对图片/链接基于 `https://build.fuhongweb.cn/docs/`

## 本地预览

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/help.html`。直接双击打开时，部分浏览器会因跨域策略限制 `fetch`。

## 开源协议

[MIT](LICENSE)
