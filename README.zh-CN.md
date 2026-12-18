# Robot AGENTS.md

一份面向机器人开发的 `AGENTS.md`，用来指导 AI Agent 写代码、调试程序和控制机器人。

[查看 AGENTS.md](AGENTS.md) · [English](README.md)

## 为什么写这份文件

用 Agent 调试机器人，或者用 skydive 控制真机时，我发现 Agent 经常给自己「画地为牢」。

比如我想改个参数，再跑一遍策略看看效果。Agent 把刚做过的检查又做了一遍，还顺手加了几项没必要的检查。任务执行到一半停了，回头一看，正好卡在它自己加的条件上。

本来想调机器人，结果先得调 Agent 写的检查逻辑。

所以我把自己希望 Agent 遵循的几条原则写进了 [`AGENTS.md`](AGENTS.md)。能用现有工具就直接用，改动尽量小，早点跑起来看结果。原有的安全检查照常做。要加新的限制，先说清楚它能防住什么问题、依据是什么。

## 怎么用

把 [`AGENTS.md`](AGENTS.md) 放在项目根目录。如果已经有同名文件，挑适合自己项目的几条合进去，保留原有的操作规程。

---

写法受 [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) 启发。

License · [MIT](LICENSE)
