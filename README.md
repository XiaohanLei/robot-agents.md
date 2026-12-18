# Robot AGENTS.md

A set of guidelines for AI agents that write, debug, and run robot code.

[Read AGENTS.md](AGENTS.md) · [简体中文](README.zh-CN.md)

## Why I wrote this

When I use an AI agent to debug robot code or control a robot through skydive, I often see it paint itself into a corner.

Say I change a parameter and want to run the policy again to see what happens. The agent repeats checks that just passed and adds a few more of its own. Halfway through the run, one of those new checks stops it. Now I'm debugging the agent's checks before I can get back to the robot.

I put together this [`AGENTS.md`](AGENTS.md) to spell out how I want agents to work on robotics projects. Use the existing tools, keep changes small, and get feedback from the robot early. Keep the required safety checks in place. Before making a new check mandatory, explain what could go wrong and why the check is needed.

## How to use it

Copy [`AGENTS.md`](AGENTS.md) to your project root. If you already have one, merge the parts that fit your workflow and keep your robot's operating procedures.

---

Inspired by [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills).

License · [MIT](LICENSE)
