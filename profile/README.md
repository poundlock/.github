<div align="center">

<img src="https://avatars.githubusercontent.com/u/358854936?s=200&v=4" width="96" height="96" alt="poundlock">

# poundlock

**A ten-role software team, as a Claude Code plugin.**

<a href="https://poundlock.irmox.com">Website</a> · <a href="https://github.com/poundlock/poundlock-skills">Plugin repo</a>

**English** · [简体中文](#chinese)

</div>

Type one command and your session becomes the project manager: it freezes your request into a contract, then dispatches the work in layers to product, architecture, implementation, testing and acceptance roles.

- **Order enforced by gates.** Six hook gates stop out-of-order dispatch, writes outside a role's area, skipped stages, and moving on before the deliverables are in.
- **Business acceptance as its own line.** Beyond the tests, a separate acceptance pass checks the result against your own words, item by item.
- **Zero npm dependencies.** A pure plugin that only needs Node on PATH; no server, no open ports.

Install it in the project directory you want the team to work in:

```sh
claude plugin marketplace add poundlock/poundlock-skills --scope local
claude plugin install poundlock@poundlock --scope local
```

Requirements, usage and known limits are in the [plugin repo's README](https://github.com/poundlock/poundlock-skills#readme).

| Repository | What it is |
| --- | --- |
| [poundlock-skills](https://github.com/poundlock/poundlock-skills) | The plugin |
| [poundlock-site](https://github.com/poundlock/poundlock-site) | One-page website, in English and Chinese |

---

<a id="chinese"></a>

<div align="center">

# poundlock

**十角色软件开发团队，一个 Claude Code 插件。**

<a href="https://poundlock.irmox.com">官网</a> · <a href="https://github.com/poundlock/poundlock-skills">插件仓库</a>

[English](#poundlock) · **简体中文**

</div>

敲一条命令，你的会话就成为项目经理：它把你的需求冻结成契约，再分层派给产品、架构、实现、测试与验收各角色。

- **顺序由门禁强制。** 六道 hook 门禁拦下越级派发、越界写入，以及跳段、没交齐就推进。
- **业务验收独立成线。** 测试之外，还有一道对着你的原话逐条核对的业务验收。
- **零 npm 依赖。** 纯插件，只要 PATH 上有 Node；不起服务、不监听端口。

安装命令同上，在要让团队干活的项目目录下执行。前提、用法和已知边界见[插件仓库的 README](https://github.com/poundlock/poundlock-skills#readme)。

[官网](https://poundlock.irmox.com) · [插件仓库](https://github.com/poundlock/poundlock-skills)
