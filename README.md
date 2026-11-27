# Xiao Li 的学术主页

该项目使用 Zensical 的 `classic` 外观。`docs/` 下的 Markdown 是站点内容，`zensical.toml` 控制导航、网址和主题。修改 `docs/files/CVenglish.pdf` 可替换英文 CV。

## 在本地预览

在本项目目录下，使用 Python 3.11 或更高版本运行以下命令。

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical serve
```

用浏览器打开 `http://localhost:8000/`。要生成可部署的静态文件，运行 `zensical build --clean`，产物位于 `site/`。

## 发布到 GitHub Pages

已为 `https://xiaoli-cn.github.io/` 配置站点地址。采用其他仓库或域名时，在 `zensical.toml` 修改 `site_url`。

1. 将项目源文件放入目标仓库根目录。若替换现有主页，先在单独分支审阅新版内容。
2. 在仓库的 **Settings → Pages → Build and deployment** 中将 **Source** 设为 **GitHub Actions**。
3. 将站点源文件合并到 `main`。仓库中的发布工作流会构建并发布网站。也可以在 **Actions → Publish homepage → Run workflow** 手动运行。

## 初始内容

简介、教学和英文 CV 来自现有的公开学术主页。预印本链接指向 arXiv:2611.32875。首页图片是从初值 \((0,0)\) 迭代实 Hénon 映射 \((x,y)\mapsto(1-1.4x^2+y,0.3x)\) 所得的轨道点图，舍弃最初 1,000 个迭代点。
