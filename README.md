# 5echm_web_templates

DND5e 不全书 WebHelp 模板。模板保留 WinCHM / `wcp2web` 占位符，输出纯静态 HTML5 站点。

传统Chm的模板请查看 chm_templates 分支留档。

## 结构

- `index.htm`：现代 WebHelp Shell；顶部工具栏、响应式侧栏和单个正文 iframe。
- `webhelpcontents.htm`：保留 `($NAVIGATION$)` 的目录树、即时目录过滤和展开状态。
- `webhelpindex.htm`、`webhelpbookmark.htm`：索引与本地书签。
- `webhelpsearch.htm`：未配置搜索仓库时使用的本地 `data.js` 搜索回退。
- `assets/`：Shell、导航、正文注入样式及原生 JavaScript。

`wcp2web` 生产构建会用 `5echmweb_search/webhelpsearch.htm` 覆盖本仓库的本地搜索回退页。WebHelp 模板仅用于网页壳；CHM 正文源与 CHM 输出不依赖这些现代样式。

用 WinCHM 时，将本仓库文件复制到 WinCHM 的 `webhelp` 模板目录。自动构建方式见 `5echm_web_build` 与 `DND5e_chm/.github/workflows/build-web.yml`。

## 万法检索

在 HTTP(S) 站点点击搜索框或按 `Ctrl/⌘ + K`。方向键切换预览，回车打开当前词条；点击「全文搜索」或按 `Ctrl/⌘ + Enter` 仍使用原来的全文搜索页。可试 `火球术`、`Fireball`、`hqs`、`法师 三环 非专注 -PHB14`、`CR<=5 亡灵`、`无需同调 珍稀`。首字母由 GB2312 一级汉字的拼音顺序推算，不处理全部生僻字和多音字。

- 「筛选与收藏」可保存查询、选择优先版本和启用的来源。指定单个来源或查看屏风可以查到规则集以外的内容；规则集不是权限限制，也不会修改全文搜索范围。
- 词条详情、屏风和悬停预览按需读取站内原文，在隔离样式的阅读区保留段落、加粗、斜体、表格和插图，不执行正文脚本。多条目页面可切换「查看整页」和「仅看词条」；独立怪物页包含介绍和插图。「打开原文」进入原有正文阅读器。原文无法加载时回退到索引纯文本。
- 版本对照依据两版玩家手册中唯一同名的法术锚点，按纯文本比较，忽略空白和大小写，不自动解释规则。关联图显示名称在词条正文中的出现关系，不代表规则因果。
- 正文中的可识别标题、下划线术语和锚点链接支持预览。选中不超过 500 个字符可复制带引用的链接，查词限 60 个字符。引用文字会包含在所分享的网址片段里，重新打开时定位首次完全匹配的文字；原文改动后可能只定位到页面。
- 法术的范围示意仅按明确尺寸绘制俯视图，可移动、复位或旋转有方向的图形，不判定掩护、目标或命中。
- 屏风、批注、最近查阅、收藏查询和偏好只保存在当前浏览器的 `5echm.webhelp.library`。禁用本地存储时仅当前页面有效。固定记录按正文路径和锚点识别，删除或改名的词条不会自动迁移。

### 构建与回归

先使用包含 `src/wcp2web/entries.py` 及其 `builder.py` 调用的配套 `5echm_web_build`，再用本模板正常构建。无需手工维护词条列表、修改 CHM 正文、安装前端依赖或部署新 API。旧编译器、缺少索引、`file://` 和不支持对话框的环境仍走原有全文搜索入口。

编译器检测到 `assets/webhelp-lookup.js` 时，自动读取转换后具有 `tags` 及 `spell`、`item` 或 `monster` 属性的速查表行，以及 `术语汇编` 目录中带 ID 的三级标题。目标页和锚点必须存在。构建报告目录的 `entries-report.json` 列出收录数量、版本配对数、跳过的链接和空预览；更新资源后重点检查 `skipped` 与 `empty`。整站同步时保留 `assets/entries.json` 及 `assets/entries-*.json`，前者用于查词，后者按类别按需加载，用于文本对照、范围示意和加载失败时的回退。不要把它们和全文检索的 `data.js` 一起排除。

在模板仓库执行 `node --test tests/webhelp-library.test.mjs`。真实站点已在本机启动且有 `playwright-cli` 时，执行下列命令（替换为实际端口）。脚本在独立的浏览器上下文验证桌面和手机，不写入日常浏览器的数据。

```bash
playwright-cli -s=lookup open --browser=chromium http://127.0.0.1:8000/
playwright-cli -s=lookup run-code --filename=tests/lookup.browser.js
playwright-cli -s=lookup close
```

## 正文颜色对比度修复

现代 Shell 会在正文 iframe 中加载 `assets/webhelp-contrast.js`。工具按 WCAG 对比度计算实际渲染后的文字和背景，只对低于阈值的文字临时提高前景色，不修改生成的 topic 文件；半透明背景、渐变背景和不可见节点会跳过。可在正文 iframe 控制台使用 `WebHelpContrast.audit()` 查看报告，使用 `WebHelpContrast.restore()` 恢复原色，或 `WebHelpContrast.setMode("off")` 关闭自动修复。单页可在根元素设置 `data-webhelp-contrast-threshold="3"` 调整阈值；确需保留装饰性低对比度文字时，可给节点加 `data-webhelp-contrast-ignore`。
