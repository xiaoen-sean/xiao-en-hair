# SEAN · 肖恩 — Men's Hair Design

这是一个可直接部署到 GitHub Pages 的纯静态个人网站，不需要构建步骤、后端或安装依赖。

## 打开方式

- 直接用浏览器打开 `index.html` 或 `sean.html`。
- `index.html` 会自动跳转到主页面 `sean.html`，并保留地址中的 `#/...` 页面路径。
- 首页先点击前导页即可进入；之后可以用顶部导航、底部翻页按钮、键盘左右方向键或手机左右滑动切换页面。

## 当前内容

- **真实作品集**：6 组、16 张肖恩现场实拍，全部位于 `photos/real/`，按 `1–6` 分组。
  - 真实作品集目录：`#/portfolio`
  - 单组真实作品：`#/real/01` 至 `#/real/06`
  - 详情页可点击缩略图切换不同角度。
- **作品灵感**：7 组国际男士发型参考图，位于 `photos/`，保留原始出处链接，与真实作品集分开展示。
- **品牌 Logo**：来自 `ChatGPT 图像 2026年12月28日 22_00_01.png`，并已裁切出 `assets/logo-mark.png` 放在左上角。
- **开场动画**：剪刀剪下后直接呈现 `assets/logo-lockup.png`（由静态 Logo 裁切并去除背景），不再使用近似的矢量重绘，确保与静态 Logo 一致。
- **封面 / 关于 / 预约**：封面、关于页与预约页使用真实作品图片，预约页保留微信号复制功能。

## 文件结构

```text
new/
├─ index.html            # 入口跳转页
├─ sean.html             # 网站主文件（HTML + CSS + JS）
├─ README.md
├─ assets/
│  ├─ logo.png           # ChatGPT 原始 Logo
│  ├─ logo-mark.png      # 左上角使用的紧凑徽标
│  └─ logo-lockup.png    # 开场动画使用的透明底完整静态 Logo
├─ photos/               # 7 组灵感参考图
│  └─ real/
│     ├─ 1/ … 6/         # 真实作品原图
└─ ChatGPT 图像 2026年12月28日 22_00_01.png   # 原始 Logo 文件
```

## 修改真实作品集

打开 `sean.html`，搜索 `const REAL_WORKS`，按下面的结构增删作品：

```js
{
  id: "01",
  zh: "作品中文名",
  en: "ENGLISH NAME",
  desc: "作品说明",
  photos: [
    "photos/real/1/图片文件名.jpg"
  ]
}
```

- 每组的第一张照片会作为封面图。
- 新增作品后，需要把新图片放进 `photos/real/` 对应目录，并更新 `PAGE_SEQUENCE` 中的 `#/real/..` 页面序列，底部页码会自动重新计算。
- 目前真实作品详情页支持 `01–06`，如果增加第 7 组，还需要同步扩展 `normalizeHash` 里的真实作品路由规则和翻页序列。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个 Public 仓库。
2. 把 `new/` 文件夹里的全部内容上传到仓库根目录。
3. 打开 **Settings → Pages**，选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`。
4. 等待部署完成后访问 GitHub Pages 给出的网址。

## 说明

- 页面为纯 HTML/CSS/JavaScript，使用相对路径，无需打包。
- `photos/` 中 7 张发型图片是外部造型参考，不代表肖恩本人作品；其原始出处链接保留在页面上。使用前请确认相应图片授权与署名要求。
- `photos/real/` 中是本次提供的现场实拍图片，真实作品集与灵感参考完全分开展示。
