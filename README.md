# Product Workflow Skills

一组面向 Claude Code / Agent Skills 的产品需求协作 skills，用于把一句话需求推进到 PRD、HTML 交互说明、高保真 HTML 原型、产品自审和开发准入。

## Skills

- `product-requirement-workflow`：完整闭环的产品需求澄清流程，覆盖需求访谈、PRD / Markdown、HTML 交互说明、产品自审、开发准入、mock 确认和范围冻结。
- `high-fidelity-html-prototype`：基于已确认的 PRD 或需求文档，生成单文件、自包含、可本地打开的高保真 HTML 交互原型。

## 推荐使用顺序

```text
product-requirement-workflow
  -> PRD / Markdown 需求文档
  -> HTML 交互说明文档
  -> 产品确认需求边界
  -> high-fidelity-html-prototype
  -> 高保真 HTML 原型
  -> 产品原型自审
  -> mock 页面开发
  -> mock 确认
  -> 范围冻结
  -> 真实接口开发
```

## 安装

推荐直接使用 `skills` CLI 安装：

```bash
pnpx skills add https://github.com/DaHaiChen/product-workflow-skills.git
```

安装后重启 Claude Code，或重新打开一个 Claude Code 会话。

## 手动安装到用户级 skills

适合希望所有项目都能使用这些 skills 的场景。

```bash
git clone https://github.com/DaHaiChen/product-workflow-skills.git
mkdir -p ~/.claude/skills
cp -R product-workflow-skills/skills/* ~/.claude/skills/
```

## 手动安装到项目级 skills

适合只希望某个项目使用这些 skills 的场景。

```bash
git clone https://github.com/DaHaiChen/product-workflow-skills.git /tmp/product-workflow-skills
mkdir -p .claude/skills
cp -R /tmp/product-workflow-skills/skills/* .claude/skills/
```

## 目录结构

```text
product-workflow-skills/
├── README.md
├── LICENSE
└── skills/
    ├── product-requirement-workflow/
    │   └── SKILL.md
    └── high-fidelity-html-prototype/
        └── SKILL.md
```

## 使用建议

1. 不要直接从一句话需求进入开发，先用 `product-requirement-workflow` 澄清目标、范围、角色、页面、流程、状态、字段、权限、异常和验收标准。
2. PRD 或需求文档基本完整后，再用 `high-fidelity-html-prototype` 生成高保真 HTML 原型。
3. HTML 原型用于产品自审和 mock 开发前确认，不应替代 PRD 成为新的需求来源。
4. 产品确认后再进入 mock 页面开发；mock 确认后再冻结范围并进入真实接口开发。

## 发布前自检

如果你 fork 或二次分发，请检查：

- `SKILL.md` 中不包含个人路径、内部系统、客户名称或敏感信息。
- `allowed-tools` 只保留必要工具。
- README 中说明两个 skills 的推荐使用顺序。
- 修改后更新版本说明或 release notes。

## License

MIT
