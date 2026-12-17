# 技术文档作品集

在线地址：https://gloria-29.github.io/portfolio/

## 怎么更新作品

不用装任何软件，直接在 GitHub 网页上改：

1. 打开 `docs/works/` 文件夹，点开要写的那篇（例如 `01-quickstart.md`）
2. 点右上角铅笔图标编辑
3. 删掉 `!!! note "撰写中"` 那三行，把正文写在 `<!-- -->` 注释的位置（注释里是建议结构，写完可以删）
4. 点 **Commit changes** 保存
5. 等 1–2 分钟，网站自动更新（进度在仓库的 **Actions** 页面能看到）

图片放进 `docs/assets/`，在文章里用 `![说明](../assets/图片名.png)` 引用。

## 在自己电脑上预览（可选）

```bash
pip install -r requirements.txt
mkdocs serve
```

然后打开 http://127.0.0.1:8000

## 文件说明

- `mkdocs.yml`：站点名称、导航和主题配置。新增作品时要在 `nav` 里加一行
- `docs/index.md`：首页
- `docs/about.md`：关于我
- `docs/works/`：五个作品页
- `.github/workflows/deploy.yml`：自动发布流程，一般不用动
