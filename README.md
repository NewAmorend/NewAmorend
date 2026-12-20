<h1 align="center">Hi, I'm Amorend</h1>
<p align="center">
  <strong>Agent systems &nbsp;·&nbsp; Evaluation &nbsp;·&nbsp; LLM inference</strong><br>
  <sub>Software Engineering at Xiamen University &nbsp; / &nbsp; <a href="https://amorend.top/">amorend.top ↗</a></sub>
</p>

I build personal agents. When a run goes wrong, I want to find the first decision that sent it off course and turn it into a test I can run again.

**Now at Converge AI** · I work on how personal agents handle background tasks, recover from interruptions, and learn from human feedback.

**Previously at ByteDance** · I worked on coding agents and built evaluations that checked whether generated web apps ran, looked right, and responded to user input.

### Selected projects

| Project | What you can do with it |
| --- | --- |
| [**trace-agent**](https://github.com/NewAmorend/trace-agent) | Inspect a Codex session step by step, flag likely failure points, and compare runs in batch reports. [Roadmap ↗](https://github.com/NewAmorend/trace-agent/issues/1) |
| [**douyin-skills-pack**](https://github.com/NewAmorend/douyin-skills-pack) | Turn AI news sources into illustrated posts for Douyin using a set of reusable agent skills. |

### A question I'm exploring

When an agent pauses for a tool call, **how long should the inference server keep its KV cache?** Keeping it saves work when the agent returns, but ties up memory that other requests could use.
