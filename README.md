# 黄嘉锋 / Jiafeng Huang — Academic Homepage

## GitHub Pages 部署（网页操作，无需安装 Git）

1. 登录 GitHub，访问 https://github.com/new 。
2. Owner 选择 huangfeng95，Repository name 填写 huangfeng95.github.io，Visibility 选 Public，创建仓库。已有此仓库则直接进入原仓库，先备份原文件。
3. 解压本部署包，上传 index.html、README.md（可选）及 .nojekyll（可选，静态 HTML 不依赖 Jekyll）。直接上传这些文件，不要上传 ZIP 或外层文件夹。文件必须在仓库根目录。
4. 网页上传入口：Code → Add file → Upload files；确认 Commit changes，提交至 main 分支。空仓库也可以点击 uploading an existing file。
5. 打开 Settings → Pages。Source 选择 Deploy from a branch；Branch 选择 main，目录 /(root)；点击 Save。
6. 进入 Actions 或 Settings → Pages 查看部署状态，等待部署成功。访问 https://huangfeng95.github.io/ ，中文版本 https://huangfeng95.github.io/?lang=zh 。建议在 Settings → Pages 开启 Enforce HTTPS（如已开启则无需操作）。

官方快速入门：https://docs.github.com/en/pages/quickstart

## 维护

这是单文件、无外部 JS 库的静态 HTML 网站。用任意文本编辑器编辑 index.html，更新对应栏目，然后在 GitHub 上传覆盖或通过 Git 提交，即可触发重新发布。默认英文，支持中文切换。保留 V5 学术主页排版，不包含未公开项目图片/视频。

## 成果核对（2026-12-18）

- DP²-NeRF：官方会议日程确认作者及题目；公开文献索引给出 DOI 10.1145/3767308.3835591、页码 3377–3385。来源：https://2026.acmmm.org/site/ACMMM2026_Full_Programme.pdf ；https://www.scilit.com/scholars/019f2869bb537378b3e262c610cf51f1
- MSFormer：DBLP 收录作者、期刊卷期页码与 DOI，https://dblp.org/rec/journals/tits/DongZHYJ26 。黄嘉锋列第三位；共同第一作者脚注未取得，因此网页尚未标注共一。若确认脚注，在相应作者后添加 †，并加注 † Equal contribution。不要改变正式作者顺序。
- 专利：https://patents.google.com/patent/CN117058242B/zh ，申请日 2023-08-15，授权公告日 2025-10-21。
- MC-VEO 的作者顺序按正式发表 PDF 修正：https://cslinzhang.github.io/home/files/TIV_jiafeng.pdf 。
- 研究院名称与基金英文名称沿用已提供的建议译法。未增加未经本人确认的教育年份、招生年级或招生名额。
- 个人照片和既有 E²-VINS、MC-VEO 缩略图沿用远程原始来源，不包含本地影像文件；若外链失败，页面会回退，建议有条件时换成授权本地文件。E²-VINS 图片使用 CC BY 4.0 并保留署名和出处。
