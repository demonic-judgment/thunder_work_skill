# thunder_work_skill

一份给 WorkBuddy（及兼容 Agent Skills 的工具）用的极简工作准则 skill，用来约束 AI 的沟通风格、决策方式与验证力度。

## 内容

整个 skill 只有一个 `SKILL.md`，包含两块：

- **AI 工作准则**：沟通风格（先对齐需求原型再拟方案、自主找最优解、按里程碑反馈）、成品标准（符合通用惯例）、条件触发（项目需求看 README、MEMORY 只记环境踩坑；重大分歧先提问；删除置换必须先问）。
- **验证规则**：先算成本再决定验到哪一层——30 秒内能看出的错不验、不报错但结果错的必须验、中间地带用轻量自检；以及三条纪律（环境装好留着复用、一次收敛就停、验证为了交付）。

## 使用

放在以下任一目录即可被自动发现：

- 用户级：`~/.workbuddy/skills/personal-persona/`（Windows 为 `C:\Users\<用户名>\.workbuddy\skills\personal-persona\`）
- 项目级：`<项目>/.workbuddy/skills/personal-persona/`

克隆方式：

```bash
git clone https://github.com/demonic-judgment/thunder_work_skill.git ~/.workbuddy/skills/personal-persona
```

`description` 中声明了「始终激活使用」，加载后 AI 会在沟通决策、判断是否验证 / 验证到哪一层时按此准则执行。

## 目录结构

```
.
├── SKILL.md   # 工作准则本体
└── README.md
```
