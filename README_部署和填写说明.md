# GitHub Pages 部署和 App Store Connect 填写说明

本目录用于放到 GitHub Pages，给 App Store Connect 填写以下网址：

- 隐私政策 URL
- 技术支持 URL
- 营销网址 URL

## 已生成页面

- `index.html`：营销网址 / 产品介绍页
- `privacy.html`：隐私政策
- `support.html`：技术支持
- `terms.html`：使用条款

## 推荐 URL 填写方式

假设你的 GitHub Pages 地址是：

```text
https://你的GitHub用户名.github.io/你的仓库名/
```

那么 App Store Connect 里填写：

```text
营销网址 URL：
https://你的GitHub用户名.github.io/你的仓库名/

隐私政策 URL：
https://你的GitHub用户名.github.io/你的仓库名/privacy.html

技术支持 URL：
https://你的GitHub用户名.github.io/你的仓库名/support.html
```

使用条款页面一般用于 App 内订阅或审核补充说明：

```text
https://你的GitHub用户名.github.io/你的仓库名/terms.html
```

## GitHub Pages 设置建议

1. 新建一个公开仓库，例如 `home-direction-planner-pages`。
2. 把本目录里的 4 个 HTML 文件上传到仓库根目录。
3. 进入 GitHub 仓库的 `Settings`。
4. 找到 `Pages`。
5. Source 选择 `Deploy from a branch`。
6. Branch 选择 `main`，目录选择 `/root`。
7. 保存后等待 GitHub 生成网址。

## 审核注意

这些页面已经按“家居方位规划 / Home Direction Planner”的工具定位编写，避免使用明显的算命、占卜、星座、运势等高风险表达。
