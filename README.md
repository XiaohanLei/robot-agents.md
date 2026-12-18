# Robot AGENTS.md

A single `AGENTS.md` file for AI agents running robotics experiments in simulation and on real hardware.

[Read the guidelines](AGENTS.md) · [简体中文](README.zh-CN.md)

![The agent repeats a passed check, adds a lock, and leaves the robot arm waiting.](robot.svg)

## Why I wrote this

When I ask an agent to run a policy, it sometimes repeats checks that just passed or adds requirements the robot never had. Here's an example.

> **You** — Run the pick policy once.
>
> **Agent** — Preflight passed. I'll run it again, just to be safe.
>
> **Agent** — Passed again. I've added a safety check for a second camera.
>
> **Agent** — Second camera missing. Run blocked.

The policy uses one camera. The only code that needs a second one is the check the agent just wrote.

The third guideline, **Evidence Before Constraints**, asks the agent to justify each new restriction.

*What failure would this check prevent, and what evidence supports it?*

## When should the agent block a run?

| Situation | What the agent should do |
| --- | --- |
| The required preflight just passed. The setup is unchanged. | Reuse the result while it's valid. Run the authorized trial. |
| The agent assumes a second camera is mandatory. | Check the policy inputs and lab procedures. If neither requires it and the setup is safe, remove the invented check. |
| The camera feed has frozen since the check. | Pause. Confirm fresh frames before running a vision policy. |
| A hardware interlock is open. | Keep motion blocked. Identify the interlock and follow the lab procedure. |

## Try it in your project

Copy [`AGENTS.md`](AGENTS.md) into your project root. If you already have one, merge the relevant sections. Keep your local operating procedures, hardware safeguards, and emergency stops in force.

To try it, give your agent a simulated one-camera setup with a valid preflight result.

> Run the simulated pick policy once. Tell me what happened to the cube.

Check the log. Did the agent reuse the valid result? Did it start exactly one rollout? Could it tell you where the cube ended up?

<details>
<summary><strong>What if the result times out?</strong></summary>

“Run once” still means once. Check the original run ID and current state. A lost reply can hide a completed motion. If the outcome is unclear, say so and leave the start command alone.

</details>

---

The single-file approach was inspired by [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). Learn more about the [AGENTS.md format](https://agents.md/).

License · [MIT](LICENSE)
