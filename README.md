# ljg-skill-xray-skill

技能解剖机 — 一个 Claude Code Skill，用《智慧学九论》的六刀解剖术 + 三才递归，对任意技能进行系统解剖。

## 功能

- **六刀解剖**：关系（生态位）、介面（输入输出）、基因（最小操作）、结构（组合方式）、性质（涌现能力）、应用（场景与反模式）
- **三才递归**：天（不变规律）、人（使用者认知影响）、地（环境条件）
- **本质公式**：将分析压缩为 ≤5 变量的公式，附边界条件
- **结构拓扑图**：ASCII art 可视化基因-结构-介面关系
- 支持分析：Claude Code skill、软件工具、个人技能、方法论、思维模型

## 安装

```bash
/install lijigang/ljg-skill-xray-skill
```

## 使用

```
/ljg-xray-skill ljg-book
/ljg-xray-skill Git
/ljg-xray-skill 费曼学习法
```

## 输出示例

生成 org-mode 文件，结构包含：

```
* ESSENCE FORMULA        -- 本质公式 + 边界条件
* SYSTEM BOUNDARY        -- 划圈定界
* SIX-CUT DISSECTION     -- 六刀解剖（6 个维度）
* THREE POWERS           -- 三才递归（天/人/地）
* STRUCTURE TOPOLOGY     -- ASCII 结构拓扑图
* DISSECTION SUMMARY     -- 解剖前后认知对比
```

## 设计原则

- 源自《智慧学九论》系统解剖术：划圈 → 六刀 → 三才 → 公式
- 致命基因测试：「去掉哪个就不再是它？」—— 找到不可替代性的锚点
- 诚实原则：delta ≈ 0 是正常结果，不硬凑

## License

MIT
