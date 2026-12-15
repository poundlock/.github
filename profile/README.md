<p align="center"><img src="https://github.com/poundlock.png?size=160" width="80" height="80" alt="poundlock"></p>

<h1 align="center">poundlock</h1>

<p align="center"><b>十角色软件开发团队，一个 Claude Code 插件。</b></p>

<p align="center"><a href="https://poundlock.irmox.com">官网</a> · <a href="https://github.com/poundlock/poundlock-skills">插件仓库</a></p>

敲一条命令，你的会话就成为项目经理：它把你的需求冻结成契约，再分层派给产品、架构、实现、测试与验收各角色。

- **顺序由门禁强制。** 六道 hook 门禁拦下越级派发、越界写入，以及跳段、没交齐就推进。
- **业务验收独立成线。** 测试之外，还有一道对着你的原话逐条核对的业务验收。
- **零 npm 依赖。** 纯插件，只要 PATH 上有 Node；不起服务、不监听端口。

在要让团队干活的项目目录下安装：

```sh
claude plugin marketplace add poundlock/poundlock-skills --scope local
claude plugin install poundlock@poundlock --scope local
```

前提、用法和已知边界见[插件仓库的 README](https://github.com/poundlock/poundlock-skills#readme)。

| 仓库 | 是什么 |
| --- | --- |
| [poundlock-skills](https://github.com/poundlock/poundlock-skills) | 插件本体 |
| [poundlock-site](https://github.com/poundlock/poundlock-site) | 官网：一页落地页，中英双语 |
