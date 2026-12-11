# QZ三角洲电竞官网

- 线上：https://qzdianjing.bond
- 部署：push 到 main 后，GitHub Actions 自动部署到 Cloudflare Pages（约 90 秒）

## 改内容

绝大多数文案在 `public/content.js` 里，改完提交即可。

## 结构

```
public/            要部署的静态文件
  index.html       官网首页
  help.html        帮助中心
  content.js       全站文案（改这个最多）
  _headers         Cloudflare 缓存与安全头
  assets/          图片与安装包
.github/workflows/deploy.yml   自动部署
```
