# COSCL-goose.github.io

COSCL-goose 的项目主页：统一展示我们在跨操作系统兼容层方向的开源仓库。

线上地址：https://coscl-goose.github.io/

## 文件

- `index.html`：整个网站（样式、脚本、内容都在这一个文件里，无需构建）
- `.nojekyll`：告诉 GitHub Pages 直接按静态文件发布

## 怎么改内容

打开 `index.html`，找到 `站点内容在这里改` 这一段。

### 新增一个项目

在 `PROJECTS` 数组里加一个对象：

```js
{
  name: "项目名",
  repo: "owner/repo",
  status: "public",            // public 已开源 / private 暂未公开 / planned 计划中
  desc: { zh: "中文介绍", en: "English description" },
  tags: { zh: ["标签"], en: ["Tag"] },
  links: [
    { label: { zh: "论文", en: "Paper" }, url: "https://..." }
  ]
}
```

- `status: "public"` 时页面会显示仓库链接，并自动读取 star 数和最近更新时间。
- `status: "private"` 时不放链接，避免访客点进去看到 404。仓库公开后改成 `"public"` 即可。

### 改页面文案

中英文文案都在 `I18N` 对象里，`zh` 和 `en` 各一份，键名一一对应。

## 发布

把文件推到默认分支的根目录，GitHub Pages 会自动发布（`<用户名>.github.io` 仓库默认开启）。
如果没有生效，到仓库的 Settings → Pages，把 Source 设为 `Deploy from a branch`，选择默认分支和 `/ (root)`。
