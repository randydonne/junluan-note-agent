# 20260602-新鸿基峻銮销售笔记批改智能体-dex-v2

## 用途

给新鸿基峻銮项目销售同事提交的销售笔记做自动批改，输出“问题位置、修改原因、具体建议”。

v2 基于用户补充材料升级，新增：

- 小红书平台红线识别：微信/电话/二维码/口令/私信导流、绝对化承诺、标题党等
- 广审投流提示：面积需补建筑面积、价格需补有效期、学区房/投资/认筹等敏感词
- 项目事实口径：天环、交通、教育、会所、物业、医疗、商业等
- 户型与交付事实：三房5件套、124四房6件套、162双套房7件套、水电线路图错误口径
- 内容方向判断：品质、通勤、教育、审美、价值，以及核心人群/生活场景/价值认知/情绪共鸣四类方向

## 文件

- `index.html`：可直接打开或部署的静态网页。
- `knowledge-base.md`：从原 PDF、补充 DOCX 和 64 张历史批改截图 OCR 中提炼出的规则知识库。

## 使用方式

### 方式一：本地离线使用

把这个文件夹或压缩包发给销售同事：

```text
junluan-note-agent-v2-local.zip
```

也保留中文命名版本：

```text
20260602-新鸿基峻銮销售笔记批改智能体-dex-v2-local.zip
```

建议优先使用英文命名版本，避免部分 Windows 或微信转发解压时中文文件夹名乱码。

对方解压后，双击打开：

```text
index.html
```

即可在浏览器里使用。文本分析在本机浏览器完成，不需要联网，也不会上传销售笔记内容。

### 方式二：GitHub Pages 在线使用

已部署到 GitHub Pages：

```text
https://randydonne.github.io/junluan-note-agent/
```

对应 GitHub 仓库：

```text
https://github.com/randydonne/junluan-note-agent
```

这是当前 v2 的正式静态托管地址，可直接发给同事打开使用。页面为纯前端规则引擎，输入文本只在浏览器本地分析。

### 方式三：临时公网试用

v2 当前建议优先使用本地离线包。上一版临时公网地址是 v1 测试地址，已停止维护，不建议继续发给销售同事：

```text
https://junluan-notes-agent-20260602.loca.lt/
```

如后续重新开启临时公网服务，本机服务可由两个 `tmux` 会话维持：

```bash
tmux ls | rg 'shkp_junluan'
```

停止临时部署：

```bash
tmux kill-session -t shkp_junluan_server
tmux kill-session -t shkp_junluan_tunnel
```

### 方式四：本机局域网/开发预览

本地预览：

```bash
cd "02-客户与项目/2-项目管道/进行中/新鸿基-峻銮/20260602-新鸿基峻銮销售笔记批改智能体-dex-v2"
python3 -m http.server 4173
```

打开：

```text
http://127.0.0.1:4173/
```

## 部署方式

这是纯静态网页，可部署到任意静态托管服务：

- Cloudflare Pages
- Vercel
- Netlify
- 飞书云文档附件/企业内部静态站
- 公司已有官网或 OSS 静态页面

部署时只需要上传整个文件夹，入口文件为 `index.html`。

当前已采用 GitHub Pages 部署，源码仓库为：

```text
https://github.com/randydonne/junluan-note-agent
```

## 当前版本边界

- 不调用外部大模型 API，销售同事提交的文本只在浏览器本地分析。
- GitHub Pages 已提供一个正式静态托管地址；如后续甲方反馈大陆访问不稳定，可再迁移到 Cloudflare Pages、Vercel、Netlify、国内 OSS/CDN 或公司自有静态站。
- `loca.lt` 是临时公网隧道地址，依赖本机和 `tmux` 会话持续运行，不建议继续作为正式分发方式。
- 当前规则来自 2026-06-02 PDF OCR、补充 DOCX 和历史批改截图样例，后续如果甲方口径更新，需要同步更新 `knowledge-base.md` 和 `index.html` 中的规则。
