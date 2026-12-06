# dsh-skill-godot-ai 0.7.1 — Validation Record

## Target and migration

- Target runtime: DSH `0.2.2-rc.3`; minimum Node.js `24.9.0`.
- `package.json` declares the requested DSH peer range `>=0.2.0-rc.2 <0.2.3-0` and matching `engines.dsh`.
- The Godot Creator preset now follows the DSH 0.2.2-rc.3 Web PTC composition and activates `@deepseek-ai/dsh-tool-executor-ptc` in the Agent scope. The plugin's own TypeScript sources do not call `tools.resolve` or `tools.executable`; programmatic MCP/agent work remains delegated to DSH's runtime services.
- The Godot MCP client config now supplies RC.3-required `closeTimeoutMs` and `expandTemplates` values, matching the official defaults (5,000 ms and `false`).

## Completed checks

- `pnpm install` — passed on Node.js `24.9.0` with pnpm `11.7.0`; pnpm's `allowBuilds` explicitly permits `esbuild` and the DSH dependency `koffi` install scripts.
- `pnpm build` — passed; TypeScript declaration emit and ESM/Client bundle completed to the project's configured `lib/` output.
- `pnpm check` — passed.
- `pnpm test` — passed: **27 test files, 94 tests**.
- `pnpm pack` — produced `dsh-skill-godot-ai-0.7.1.tgz`; package manifest, `lib/`, preset patch, bundled skills, market assets, README, and MIT license were present.
- DSH runtime installation — the DSH `0.2.2-rc.3` CLI installed the local tarball into an isolated `web` profile. `--dump-config` showed the new package row, `preset-godot-creator`, and Agent-scoped `tool-executor-ptc`.
- Live Web boot — DSH `0.2.2-rc.3` started under Node.js `24.9.0` from an isolated `DSH_HOME`. The plugin's preset, integration, and Skill-market HTTP routes responded successfully; the Host reported wrapper version `0.7.1` and preset state `current`.

## Not tested / limitations

- No Godot executable or Godot project was available, and no Godot AI Addon/editor was connected. Scene/script/resource operations, run-game behavior, editor logs, screenshots, and Godot MCP tool calls were **not** executed.
- No model credentials were present. A real model-driven `run_code` call, Agent tool registration/execution, and complete game-creation workflow were **not** validated. The profile's PTC composition and executor row were inspected, but this is not proof that a model successfully executed PTC.
- The actual MCP server process (`uvx godot-ai==3.1.5 godot-ai attach`) was not exercised in the editor. The live Web check validated the Host-side plugin routes only.
- DSH versions above `0.2.2-rc.3`, Godot AI `4.x`, and Godot versions outside the documented baseline remain unverified.

## Compatibility references

- [Official DSH v0.2.2-rc.3 release](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.3)
- [Official DSH RC.3 Web PTC preset](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/bundle/web-app/presets/ptc.patch.yml)
- [Official DSH conditional-tools migration guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/upgrade-guide/v0.2.1-rc.2/conditional-tools/guide.md)
- [Official DSH tool-executor migration guide](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.md)

Historical RC.2/RC.8 reports in `validation/` are retained as upstream project history; they are not presented as evidence for this RC.3 release.
