# 新员工考核系统｜部署版

这是一个可直接部署到静态托管平台的网站版本。

## 已包含内容
- `index.html`：主站页面
- `404.html`：回退页面
- `manifest.webmanifest`：安装到手机主屏幕所需配置
- `sw.js`：离线缓存基础支持
- `icon.svg` / `icon-192.png` / `icon-512.png`：站点图标
- `netlify.toml` / `_redirects`：Netlify 部署配置
- `vercel.json`：Vercel 部署配置

## 推荐部署方式
### Netlify
1. 登录 Netlify
2. 选择 **Add new site** → **Deploy manually**
3. 把整个文件夹拖进去，或者上传 zip 包
4. 部署完成后即可访问

### Vercel
1. 登录 Vercel
2. 新建 Project
3. 导入这个文件夹或 zip
4. Framework 选择 **Other** 或留空
5. Deploy

### GitHub Pages
1. 新建一个仓库
2. 把这些文件上传到仓库根目录
3. 在仓库设置里开启 **Pages**
4. Branch 选择 `main`，目录选择 `/root`
5. 保存后等待生成网址

## 数据说明
当前版本使用浏览器 `localStorage` 保存记录。
- 同一浏览器内：刷新后数据会保留
- 换设备 / 换浏览器：数据不会自动同步
- 需要跨设备迁移：请用站内 JSON 导出 / 导入
- 需要多人共享同一批考核数据：需要再接后端数据库
