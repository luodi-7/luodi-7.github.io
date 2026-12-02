# 主页维护

本网站沿用 AcadHomepage / Jekyll 模板。首页是 `_pages/about.md`，通过 `permalink: /` 对应网站根路径，无需另外创建 `index.md`。

## 修改入口

- `_config.yml`：姓名、学校、邮箱、头像路径和社交链接。
- `_includes/homepage/bio.md`：个人介绍和研究方向。
- `_includes/homepage/publications.md`：论文、作者、会议和资源链接。
- `_includes/homepage/research.md`：科研经历。
- `_includes/homepage/education.md`：教育经历。
- `_includes/homepage/honors.md`：荣誉。
- `_data/navigation.yml`：顶部导航，链接应与对应标题生成的锚点一致。
- `images/yingyi-xue.jpg`：用户提供的原始照片；`_includes/homepage-styles.css` 控制显示样式。

第一篇论文的 NeurIPS 2026 Poster 和共同一作状态按用户简历填写；arXiv 的正式标题为单数 Meme，论文和模型链接已核对。第二篇 CVPR 2027 在投稿件暂不展示，等待确认是否可以公开完整标题和作者。邮箱按简历填写，Google Scholar 暂留空。

## 本地预览

安装 Ruby 和 Bundler 后，在仓库目录运行：

```bash
bundle install
bundle exec jekyll serve
```

浏览器访问命令输出的本地地址。修改 `_config.yml` 后需要重启服务。

## GitHub Pages 发布

本仓库使用 GitHub Pages 支持的 Jekyll 依赖，目前源码位于 `main` 分支根目录。

1. 将改动提交并推送到 `luodi-7/luodi-7.github.io` 的 `main` 分支。
2. 打开仓库 Settings → Pages。
3. Build and deployment → Source 选择 **Deploy from a branch**。
4. Branch 选择 **main**，目录选择 **/(root)**，点击 Save。
5. 在 Actions 查看 Pages 构建结果；成功后访问 https://luodi-7.github.io/。

上述步骤是待执行的发布说明，不代表已经推送或部署。官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 可选服务

没有填写 Google Scholar ID 时，不加载引用数据，也不显示模板中的示例引用数。引用抓取工作流已改为手动触发。将来配置 `GOOGLE_SCHOLAR_ID` 仓库 secret 后可在 Actions 手动运行 Get Citation Data；若需要展示引用数，再设置 `google_scholar_enabled: true` 并在文案中接入相应数据。

Google Analytics ID 为空时不加载统计脚本。

## 论文图片和项目卡片

论文区采用左图右文布局，项目区使用独立卡片，手机上自动堆叠。样式均在 `_includes/homepage-styles.css`，不需要修改主题主样式。

- 修改 `_includes/homepage/publications.md` 中的图片 `src` 可替换论文缩略图。目前使用 arXiv HTML 中的方法图在线地址；图片不可访问时展示文字摘要，仍可点击查看原文。当前环境未能下载或验证图片二进制文件，因此尚未确认该在线图片的实际加载效果。
- 更稳定的方式是把自己的论文配图保存为 `images/humor-overview.png`，然后将 `src` 改为 `{{ "/images/humor-overview.png" | relative_url }}`。不要把参考截图中的别人的论文配图放到自己的论文条目里。
- 论文资源按钮只展示目前已核实的 PDF、arXiv 和模型链接；有代码仓库或项目主页后可以继续添加链接。
- `_includes/homepage/projects.md` 是项目卡片内容。当前 DI-engine 贡献范围和 Contributor 身份依据个人简历填写。
- GitHub Stars 徽章从 shields.io 在线加载，数值随服务更新；未写死参考截图中的 30k。

## 卡片样式未显示的修复

论文使用原模板的 `paper-box`、`paper-box-image` 和 `paper-box-text` 结构，并添加响应式布局。卡片样式现在由 `_includes/head/custom.html` 内联包含 `_includes/homepage-styles.css`，与页面内容一同更新；不再请求单独的 profile.css。主样式的链接加上构建时间参数，避免更新后仍使用旧样式缓存。

正文基础字号设为 16px，保持原模板的白色背景、侧栏和顶部导航。修复 About Me 标题的旧负边距定位，让锚点改用 scroll-margin-top。

发布后在桌面宽度检查：论文为左图右文、标签呈胶囊状、资源链接为按钮、项目带边框和背景；在窄于 640px 的窗口检查：论文上下排列且无横向溢出。当前执行环境没有 Ruby/Bundler 或浏览器，因此静态结构检查不能代替最终浏览器验收。

## CVPR 在投稿件

第二篇论文位于 NeurIPS 条目下，状态标注 CVPR 2027 · Under Review。标题、概要和 Figure 2 依据用户提供的 `2610_Rethinking_Unified_Multim.pdf`；该 PDF 是匿名稿，作者顺序采用用户先前提供的科研简历。用户已明确授权展示标题、作者、概要和 Figure 2。网站不包含整篇 PDF，也未添加论文、代码或项目链接。

缩略图：`images/publications/reumm-figure2.png`，由 PDF 第 3 页的 Figure 2 图形区域导出，不含匿名审稿页眉、正文或图注。今后有公开链接时，可在该条目中增加资源按钮。
