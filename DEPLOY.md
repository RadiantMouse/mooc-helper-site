# 部署指引（介绍页 + 下载链）

## 一、GitHub Pages（介绍页挂 GitHub 免费服务器）

```bash
cd D:/weyoung/mooc-helper-site
git init
git add .
git commit -m "MOOC 刷课助手介绍页 v1.4.3"
git branch -M main
git remote add origin https://github.com/RadiantMouse/mooc-helper-site.git
git push -u origin main
```

推完后去 GitHub 仓库页面：**Settings → Pages → Deploy from a branch → main / root → Save**。
约 1 分钟后上线：**https://radiantmouse.github.io/mooc-helper-site/**

## 二、阿里云 OSS（插件 zip 下载走国内）

1. 登录阿里云控制台 → 对象存储 OSS → 桶 **shuakechajian**
2. 上传 `D:/weyoung/icourse163-icourse163-mooc-helper-v1.4.3.zip`，上传时**改名为** `icourse163-mooc-helper-v1.4.3.zip`
3. 上传后进文件详情 → 「设置 ACL」→ **公共读**
4. 对象 URL 应为：
   `https://shuakechajian.oss-cn-hangzhou.aliyuncs.com/icourse163-icourse163-mooc-helper-v1.4.3.zip`
5. 浏览器打开该 URL 能直接下载 zip = 成功（介绍页里的下载按钮已指向它）

## 三、以后发新版本

1. 插件目录改 `manifest.json` 的 version
2. 重新打包 zip，按 `mooc-helper-v<版本>.zip` 命名传 OSS（公共读）
3. 在 `index.html` 里搜索替换下载链接中的文件名（共 2 处）
4. `git add . && git commit -m "v<版本>" && git push`，GitHub Pages 自动更新
