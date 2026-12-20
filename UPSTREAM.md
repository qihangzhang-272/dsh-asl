# 来源与维护

ASL 上游： https://github.com/qihangzhang-272/asl-harness

固定提交：`9868bc3850c5dc6415b2e56ab6af0caa3f58d046`（Git submodule upstream）。

共享编辑器（`upstream/packages/asl-canvas`）和插件客户端仅在上游维护；这里的 `host.js`、`domain.cjs`、`execution.cjs`、`cordis.patch.yml`、`verify-pack.mjs` 和 `skills/` 与该提交逐字一致。`build.mjs` 从 `upstream/plugins/dsh-asl-workspace/client/index.jsx` 构建，复用 `upstream/packages/asl-canvas` 并在构建后与 `prepack` 阶段执行 `verify-pack.mjs` 门禁，确保 `dist/client.js` 非空。`dist/client.js` 是可安装的预构建产物，不需要用户执行构建脚本。

升级时先在上游完成测试并提交，再更新子模块及上述投影文件，运行 `npm ci --ignore-scripts --legacy-peer-deps`、`npm run build`、`npm run test:unit` 和 `npm pack` 验证。不要在此另改一份共享编辑器。
