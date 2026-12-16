---
name: lit2md-ops
description: >
  文献与文档转 Markdown 的本机零积分工具链（<本机工具目录>doc2md）。
  【读的方向】凡要"读/看/查"任何 pdf、docx、pptx、xlsx 的内容——读文献、看论文、读规范标准、
  读报告单、读手册、读附件、引用文献里的公式/表格/段落、文献精读或粗读、文献综述、跨多篇检索内容
  ——一律先转成 md 再读，不直接读 PDF。触发词（读）：读文献 / 看论文 / 读这个 PDF / 读附件 /
  读上传的文档 / 文献转 md / PDF 转 Markdown / 扫描件转文字 / 公式提取 / 批量转 md / 文献库整理 /
  查文献里的公式 / 文献综述 / 开题查文献。
  【写的方向】凡要"产出/交付"Word 文档——写论文章节、写报告、写开题/结题、写作业、写通知公文、
  交毕业论文初稿——一律先写 md，定稿后 md2docx 转 Word（公式变 Word 原生 OMML 可编辑公式）。
  触发词（写）：写论文 / 写章节 / 写报告 / 写 docx / 生成 Word / md 转 Word / md 转 docx /
  公式转 Word / 要交 Word 版 / 排版导出。
  四条命令：pdf2md（MinerU 全保真：LaTeX 公式/表格/图）、pdf2md_fast（pymupdf4llm 秒级纯文本，
  坏 PDF 自动改道全保真）、doc2md（markitdown，Office→md）、md2docx（pandoc，md→Word）。
  目的：读文献省 token（md 约为 PDF 喂图 1/5-1/10）、写作免排版，全部本地零积分。
allowed-tools: Bash(*)
---

# lit2md-ops：文献↔Markdown 本机工具链

> 2026-12-05 安装并实测；同日经独立盲审（全过）后修复收敛。所有命令在任何终端可用
> （用户 PATH 已含 <本机工具目录>doc2mdbin）。本 skill 只记"判据+已验证操作"。

## 四条命令怎么选

| 场景 | 命令 | 保真度 | 速度 |
|---|---|---|---|
| 精读文献（公式/图/表要保真） | `pdf2md in.pdf [outdir] [--pages all|1-3,5|r3-r1]` | 全保真：$$公式$$ LaTeX 化、<名>_images/ 独立落盘（盲审侧证：叶飞 9 页 26 个 $$ 块公式全 LaTeX；test_paper 表格页整页成图） | CPU 约 45s/页（born-digital 快得多，简洁报告单 1 页 5s） |
| 快速抓文本/搜内容 | `pdf2md_fast in.pdf out.md` | 文本层直提秒级（低文本页 pymupdf4llm 自动跑内置 RapidOCR，公式不保真）；**坏 PDF 自动改道全保真**（判据：文本层<20字/页，或 punct_ratio>0.25 且 adj_per_cjk>0.08——独立盲审复核 4 好样本 0.004-0.097 不误杀、坏样本 0.386 命中） | 秒级（改道时 45s/页，叶飞 9 页 82-101s） |
| Word/PPT/Excel → md | `doc2md in.docx out.md` | 标题/表格/段落正确（盲审实测与 docx 源逐字一致，xlsx/pptx 通道均过） | 秒级 |
| 写文章 md → Word | `md2docx in.md out.docx` | pandoc 3.9；块公式转 Word 原生 OMML（盲审解包实测 oMath=5、表格=1、标题样式保真） | 秒级 |

判据：要读文献正文 → pdf2md；只想 grep/粗读 → pdf2md_fast（坏 PDF 会自己改道，不用预判）；Office → doc2md；交付 Word → md2docx。

## 读图的规矩（2026-12-05 用户定稿，硬规则）

**凡需要读图——不管简不简单、不管引不引用到论文——一律回原 PDF 核对；不许凭印象、不许凭 md 文件想象图的内容。** md 里的图片文件只用于：定位（确认有这张图、图注是什么）、快速预判（大概是什么类型的图）。

操作流程：

1. 从 md 的图注/正文引用（"如图 3 所示"）确认要看哪张图；
2. 用图片前后的正文文字在原 PDF 里搜，定位页码；
3. 用 PyMuPDF 把该页渲染成 PNG（dpi≥150）后看图（read_image / modlens_read_image）；原页分辨率高、有上下文，密集数据点/小字号标签只有靠它才可靠；
4. 图里的数字、趋势要写进论文或引用时，在回复/文稿里注明"已核对原图，页 X"；
5. 看不清、拿不准就明说"此处需查原图/原文"，**绝不编**。

此条与 AGENTS.md 第三节"不编数"底线同源：图里的数字没有核对过原图，就不能当已验证的数据引用。
## 写作工作流（写论文/报告）

**语义约定：写文章一律先写 md，定稿后 md2docx 转 Word——不要直接写 docx。**

- md 里写 `$公式$` / `$$块公式$$`，pandoc 转出的 docx 里是**原生 OMML 公式**（Word 双击可编辑，非图片）。
- 表格/标题样式保真（md 表格→Word 表格，# 标题→Word 标题样式）。
- 好处：md 纯文本，AI 读写便宜且精确；Word 只在最终交付时生成。学位论文公式若要求可编辑（OMML/MathType），这条路直接满足；公式右侧编号转完在 Word 里按模板补。

## 用法

```bat
pdf2md "C:\path\paper.pdf" ["C:\out\dir"] [--pages all|1-3,5|r3-r1]  &:: 全保真，产出 <dir>/<名>.md + <名>_images/；省略目录=PDF 旁 <名>_md\
pdf2md_fast "in.pdf" "out.md"                     &:: 快速；坏 PDF 自动改道，产物在 <out 去扩展名>_md\<PDF名>.md（脚本会打印实际路径）
doc2md "in.docx" "out.md"                         &:: 也支持 .pptx .xlsx
md2docx "in.md" "out.docx"                        &:: pandoc
```

批量：<本机工具目录>doc2mdscripts\batch_convert.py（读清单文件逐篇转，状态记 _batch_state.txt，重跑跳过已完成；清单格式=每行"PDF绝对路径<TAB>输出md绝对路径"）。
直接调 kit（不经 .cmd）时必须 `-f zip --tier basic`（陷阱 7/8）：

```bash
<本机工具目录>doc2mdvenv\Scripts\mineru-kit.exe parse "x.pdf" -o "out" -f zip --tier basic
```

## 环境事实（2026-12-05）

- venv：<本机工具目录>doc2mdvenv（Python 3.12.14），MinerU **4.3.0**。
- 4.3.0 全新 CLI：旧教程 `mineru -p IN -o OUT -b pipeline` 已失效（-p 是 --pages 短选项！），批量用 `mineru-kit parse`。
- 4.3.0 有本地 server（mineru server start，Home=<用户主目录>\.mineru）。**默认 parse_server.local.mode=disabled、remote=mineru.net——会把文档传云端！** 本地方案必须：`mineru config set parse_server.local.mode managed`（先下好模型）→ `mineru server restart`。
- 模型：`mineru-kit models download --tier standard --source modelscope`（国内源，共约 1.8G，已装）。
- pandoc 3.9 来自 pypandoc-binary，exe 已复制到 tools\doc2md\pandoc\。

## 陷阱清单（每条都真踩过/盲审核实过）

1. **run_code 里嵌套 bash/printf 写文件会吃一层反斜杠转义**：\t→TAB、\v→垂直制表符，.cmd 路径全坏。对策：内容 base64 后落盘，或源码用 String.fromCharCode(92) 拼 \，不出现反斜杠字面量。
2. **.cmd 必须 CRLF 行尾**，且不要写中文注释。
3. **bash/node 里调 .cmd**：走 powershell 中转（`powershell -NoProfile -Command "& 'C:/path/x.cmd' args"`）；cmd //c 或 node execFile 直调会静默空跑。
4. **MinerU 4.3 server 默认云端解析**（见环境事实），跑之前先 config set 本地模式，否则文献上云。
5. **mineru parse 默认只解析前 10 页**，整篇要 `--pages all`。
6. **WinError 5 拒绝访问** <用户主目录>\.mineru = 沙箱限制，需 full-access 跑 mineru 初始化。
7. **standard tier 本机 CPU 不可用**：依赖 VLM（GGUF, llama-cpp-engine），GTX 1060 3GB 无 DirectML，纯 CPU 下 VLM Predict 卡 0% 无进展。**一律 --tier basic**（OCR-rec 流畅）。
8. **-f markdown 会把整页图内嵌 base64**（公式全无）；**-f zip 才正确**：images/ 独立落盘 + markdown.md + middle json。kit 有缓存，重跑安全。
9. **长解析必须 run_in_background**（前台掐死 kit 会留僵尸）；**中文路径交给 python subprocess 传 Unicode 参数**；**打印中文要 PYTHONIOENCODING=utf-8**（GBK 控制台 UnicodeEncodeError）。
10. **kit 在精简 env 下报 "Could not determine home directory"**：python subprocess 的 env 要基于 os.environ 打底并 setdefault 补 USERPROFILE/HOME/APPDATA/LOCALAPPDATA（pdf2md_full.py 已内置兜底）。
11. **pdf2md.cmd 曾长期是坏的**（旧 CLI `mineru -p ... -b pipeline`，rc=2 "No such option: -p"），2026-12-05 起薄壳调 pdf2md_full.py，实测恢复。别的窗口报此错=用了旧副本，先确认文件已更新。
12. **扫描件有两类，都能打坏 fast 输出**：

   - ①纯扫描（文本层<20字/页）；②**知网式坏文本层**——每页近 2000 字符看似正常，实则数字/标点全是编码损坏（叶飞2017 punct_ratio=0.386、引用编号 [10]→*%"+）。只按字符数判拦不住②，须加 ASCII 标点占比 + CJK 邻接坏标点双判据。pdf2md_fast.py 已内置，命中即自动改道全保真并打印实际产物路径。

   - 判据校准记录（2026-12-05 六真实样本 + 盲审独立复算）：好的中文 PDF punct_ratio 0.004-0.097、adj≤0.041；坏样本 0.386/0.124；英文好样本 0.167 不误杀。
13. **.cmd 薄壳要显式传递退出码**：`set "RC=%errorlevel%"` + `endlocal & exit /b %RC%`，否则 python 的 rc=2 会被吞成 0（2026-12-05 复验实测踩到，两个 .cmd 均已补）。错误码调用方才能感知失败。
14. **改道时的输出路径**（2026-12-05 复检后已统一修到全部四个 .cmd）：pdf2md_fast 改道走全保真管线，产物在 `<输出.md 去扩展名>_md\<PDF名>.md`，不是你传的 out.md 路径——脚本改道完成时会打印实际路径，别按旧路径找文件。

15. **产物文件名含空格/括号时，图片引用必须尖括号形式**（2026-12-07 裂隙动水批踩到）：MinerU 解包产物的引用是 `![](images/x.jpg)`，重写前缀后变成 `![](My Paper (1)_images/x.jpg)`——路径带空格时 CommonMark（VS Code 预览/GitHub/pandoc）渲染失败，带 `()` 时路径被右括号截断。对策：重写时把 `](...` 包成 `](<...>)` 尖括号形式（Obsidian/Typora/VS Code/pandoc 全支持）。batch_convert_dir.py 已内置自动改写（re.search(r'[ ()]', base) 命中时启用）；存量文件可用 scripts/fix_image_refs.py 批量补修（lit_md 4 篇已补）。

## 公式保真核对（三道防线，2026-12-07 裂隙动水 5 篇 184 条公式实战定型）

**铁律（用户 2026-12-07 定稿）：凡论文要引用的公式/数字，必须过独立盲审；md 里的公式不许直接信。**

- **第一道·脚本全量比对**：工作区 _formula_check/full_compare.py 把 md 全部公式（块公式加行内公式）norm 后与 PDF 文字层比对，输出 formula_report.json（MATCH/FUZZY/NO_MATCH）。行内公式锚定=上下文各取 40 字符定位页；块公式有字符多重集兜底（阈值 0.85）。
- **第二道·回原图人眼核对**：FUZZY/BAD 逐条用 PyMuPDF 渲染原图（dpi 150 起，关键小字 400-800dpi）逐式核对；正文锚定 search_for 落空时用公式后 30-90 字符正文做锚。
- **第三道·独立盲审**：全新上下文子智能体，独立重渲染原图逐条裁决 + diff 枚举全部修复改动 + 抽样复核 MATCH 防"假 MATCH"。报告落盘可复查。

**实战证实的 OCR 错模式**（见到这些形态要警惕）：斜杠百分号 "/%" 被认成 "7%"、"/°" 被认成 "↗"、字母 l 认成数字 1（C_l 变 C_1）、全角大于号变 \geq、斜体 v 变 \nu、μm 掉 μ、逗号/冒号变分号、词尾裹入公式（"red" 实为 measured 尾巴）、整词拼错（WaterMixutre——大括号配平查不出，只有回原图能发现）。

**PDF 文字层自身的坑**（比对假阴性来源，不是 md 错）：U+22C5 与 U+00B7 两个点号不等值（comparer 已映射）、U+2212 已映射、分式线性化后 "/kN·m⁻³" 对不上、韩文字体区字形（휏→τ 等已映射）、扫描版字形编码损坏（\x01 类）整段不可比、知网式坏文本层见陷阱 12。

## 已验证 / 未验证（2026-12-05 独立盲审口径）

**已验证**（盲审员独立实测，非自报）：
- 四条命令端到端全过：doc2md 与 docx 源逐字一致；md2docx 解包 docx 实测 oMath=5/表格=1；pdf2md --pages 1-2 出 md+2 图、引用路径已重写；pdf2md_fast 好样本 7.3s 内容完整。
- 坏文本层改道：叶飞 9 页 82-101s 自动改道，30 处 [1]-[15] 引用编号全完好、乱码 0；判据阈值独立复算不误杀好样本。
- 批量产物抽审（李世平、张强 2 篇）：图片引用 39/39 存在；张强 10 句比对 6 句逐字、引用编号与 PDF 层双向零缺漏。
- 四个 .cmd 退出码/消息口径：pdf 两壳盲审核实 rc=2；doc2md/md2docx 修复后主窗口端到端复测（成功 rc=0 出文件、失败 rc≠0 报 file not found、无假 Written）。
- 环境：HKCU\Environment Path 含 tools\doc2md\bin；4 个 .cmd 字节级全 CRLF。

**未验证 / 已知边界**（如实声明）：
- standard tier 卡死为一次实测结论，未做多机复现；云端上传行为未实测（本机已切本地模式）。
- md2docx 公式数为抽样值（实测那次 oMath=5），不同公式复杂度结果可能不同。
- 李世平篇（1995 扫描版）PDF 文字层本身含 OCR 误差，比对基准不完美（MinerU 端反而更完整）。
- test_paper 素材无真 LaTeX 公式，"公式 LaTeX 化"由真实文献产物侧证（叶飞 26 个 $$ 块）。