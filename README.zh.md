# dsh-lit2md-ops

文献与文档转 Markdown 的本机零积分工具链：读 PDF/docx 先转 md 再读；写 Word 先写 md 再转，公式变可编辑 OMML。触发词：读文献 / PDF 转 Markdown / md 转 Word。

把 `lit2md-ops` 技能打包成 DSH bundle：装一次，技能自动注册进你的 DSH 会话。

## 安装

```
dsh plugin install dsh-lit2md-ops
```

## 包内有什么

- `skills/lit2md-ops/SKILL.md` — 操作规程正文（中文，带触发词）
- `index.js` — 插件加载时通过 `ctx.skills.register()` 注册技能
- MIT 许可。无遥测、无网络调用。

## 作者

ZZR-rui-997
