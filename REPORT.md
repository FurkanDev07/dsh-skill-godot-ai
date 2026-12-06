# Technical Release Report — dsh-skill-godot-ai 0.7.1

## Summary

- Target: DSH `0.2.2-rc.3`, Node.js `>=24.9.0`.
- Package: `dsh-skill-godot-ai@0.7.1`.
- Source work was done in a separate local clone of `gosomea/dsh-godot-ai`; no source-repository commit, push, release, or new repository was created.
- Upstream MIT license, notices, and original repository metadata are retained.
- The release ZIP omits legacy validation traces and fixed machine-specific test fixtures from `validation/` that contained owner-identifying absolute paths; the standard `tests/` suite and the project’s RC.3/build/signing validation scripts are included.

## Source review and compatibility findings

The project is a DSH bundle with a Host module, Agent-preset module, browser Client, Godot MCP startup configuration, bundled Skills/workflows, and a Skill-market service. Tool and editor operations are provided by the original Godot AI MCP server; the plugin itself does not register direct Godot tools.

Official DSH RC.3 code/docs were checked. DSH conditionally resolves the tool set per Agent step; native and PTC execution use Agent-scoped executor plugins. The extension source did not call `tools.resolve` or `tools.executable`, so no speculative replacements were made there. The preset's old PTC presentation selector was replaced with `@deepseek-ai/dsh-tool-executor-ptc`, and its base composition was refreshed from the official RC.3 Web PTC preset. The RC.3 MCP client type requires `closeTimeoutMs` and `expandTemplates`; the integration now supplies the documented defaults (`5000` and `false`).

The package's DSH peer ranges all equal `>=0.2.0-rc.2 <0.2.3-0`. `engines.dsh` uses the same range. DSH RC.3's compatibility checker evaluates prereleases with `includePrerelease: true`; that range admits `0.2.2-rc.3` under the official checker.

## Changed files and reasons

- `package.json` — renamed and bumped to 0.7.1; updated all DSH peer ranges; moved dev-time DSH packages/Cordis to RC.3 API versions; set Node and DSH engine requirements; Node typings upgraded to v24.
- `pnpm-lock.yaml` — regenerated for the RC.3 development dependency graph and Node 24 typings.
- `pnpm-workspace.yaml` — migrated the obsolete pnpm 10 `onlyBuiltDependencies` setting to pnpm 11 `allowBuilds`, explicitly approving only `esbuild` and DSH's `koffi` dependency.
- `cordis.patch.yml` — refreshed the preset from the official RC.3 PTC composition and selects the Agent-scoped PTC executor.
- `tsdown.config.ts` — uses `dsh-skill-godot-ai` as the build/client identity.
- `compatibility.json` — records wrapper 0.7.1 and DSH RC.3/range.
- `src/` — renamed active plugin/service/style/skill-provider identifiers; MCP config adds the two RC.3-required defaults. The legacy Skill-market directory under `$DSH_HOME/dsh-godot-ai/` is intentionally retained so existing user data is not orphaned.
- `tests/` — updated identity, version and preset contract expectations; asserts the current PTC executor and DSH ranges.
- `README.md`, `README.en.md`, `CHANGELOG.md`, `PLUGIN-CAPABILITY.md` — updated identity, install/runtime requirements, migration notes, and evidence boundaries.
- `validation/rc3-smoke.mjs` and `package.json` test scripts — added an RC.3-oriented live smoke runner; it requires an isolated running Web host and credentials/log-path environment variables.

## Build, package, and tests

- Node.js used for project checks: `24.9.0`.
- pnpm: `11.7.0`.
- `pnpm install`: passed.
- `pnpm build`: passed; TypeScript declarations and Client/ESM bundles emitted to the existing project output directory `lib/` (this project does not use a `dist/` output path).
- `pnpm check`: passed.
- `pnpm test`: passed — 27 files, 94 tests.
- `pnpm pack`: generated `dsh-skill-godot-ai-0.7.1.tgz`; tarball listing and embedded manifest were checked. It contains compiled `lib/` output, package manifest, patch, bundled Skills/market assets, README, notices, and LICENSE; source/tests are included in the outer ZIP instead.

## DSH runtime check and limits

A `dsh plugin --profile web add <local tarball>` installation succeeded in an isolated DSH `0.2.2-rc.3` profile. `--dump-config` showed the renamed bundle, Godot Creator preset, and Agent-scoped PTC executor. A live DSH Web boot then returned successful preset, integration-status, and Skill-market route responses reporting plugin version `0.7.1` and preset state `current`.

**Test-scope note:** the CLI install and live-host test used the 0.7.1 tarball with the same source, compiled code, and peer ranges, before the final metadata-only addition of the matching `engines.dsh` field. The final tarball manifest was checked and its DSH engine range matches RC.3's documented prerelease-aware compatibility rule, but the final repackaged bytes were not reinstalled after that metadata-only addition.

No Godot executable, `uvx`, Godot AI Addon/editor, real project, or model credentials were available. Godot MCP attachment, PTC `run_code` execution, scene/script edits, game execution, screenshot/log inspection, and full game-creation E2E were **not tested**. Web Host route success and a PTC config row do not prove these unexecuted functions work.

## Installation

From the extracted release directory, install into the intended profile, for example:

```bash
dsh plugin --profile web add ./dsh-skill-godot-ai-0.7.1.tgz
```

Restart the DSH profile after adding the bundle. Open a Godot project, install and enable the compatible Godot AI `3.1.5` Addon, then confirm the editor connection in DSH before requesting project changes.

## Official references

- DSH RC.3 release: https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.2-rc.3
- RC.3 PTC preset: https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/packages/bundle/web-app/presets/ptc.patch.yml
- Conditional-tool migration: https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/upgrade-guide/v0.2.1-rc.2/conditional-tools/guide.md
- Tool-executor migration: https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.3/docs/upgrade-guide/v0.2.1-rc.2/tool-executor-plugins/guide.md
- MCP client config reference (RC.3): https://www.npmjs.com/package/@deepseek-ai/dsh-mcp-client/v/0.2.2-rc.3
