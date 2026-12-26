# my-js-tool

一个纯静态的 GitHub 身份验证页面，托管在 GitHub Pages，不依赖任何第三方服务。

## 为什么不是标准 OAuth

标准 OAuth 要用 `client_secret` 换 token，密钥不能放在前端。GitHub 的 Device Flow 不需要密钥，但它两个端点的响应不带跨域头，浏览器直接调会被拦：

```
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

所以这里用个人访问令牌：在 GitHub 设置里生成一个只读令牌，页面拿它请求 `api.github.com`（这个域支持跨域）。令牌只存在 `sessionStorage`，关掉标签页就失效，不经过任何服务器。

## 使用

1. 打开页面，点“使用 GitHub 登录”
2. GitHub 会打开创建令牌页，权限已预选 `read:user`
3. 滑到底点 Generate token，复制 `ghp_` 开头的那串
4. 回到页面粘贴，点验证

## 部署

仓库 → Settings → Pages → Source 选 Deploy from a branch → 分支 `main` → 目录 `/ (root)` → Save。

站点地址：https://joeyelren.github.io/my-js-tool/

`CNAME` 已写好 `my-js-tool.js.org`，需要在 `github.com/js-org/js.org` 的 `cnames_active.js` 里加一行才能生效。

## 安全

- 只申请 `read:user`，只能读公开资料
- 令牌存 `sessionStorage`，关闭即失效
- 不要把 `client_secret` 写进前端
