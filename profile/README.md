<div align="center">

<img src="https://avatars.githubusercontent.com/u/358854936?s=200&v=4" width="96" height="96" alt="poundlock">

# poundlock

**A ten-role software team, as a Claude Code plugin.**

<a href="https://poundlock.irmox.com">Website</a> · <a href="https://github.com/poundlock/poundlock-skills">Plugin repo</a>

**English** · [简体中文](https://github.com/poundlock/.github/blob/main/profile/README.zh-CN.md)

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

[Website](https://poundlock.irmox.com) · [Plugin repo](https://github.com/poundlock/poundlock-skills)
