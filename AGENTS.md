# 项目安全约束

除非用户在当次对话中明确要求，严格遵守以下边界：

1. **禁止连接远程服务器**：不得发起 SSH 连接、只读烟测、`ping`/端口探测、`ssh-add` 或任何经工作流节点触发的远端访问。（纯本地操作如解析 `~/.ssh/config`、读取私钥文件名不受限。）
2. **禁止运行工作流任务**：不得经 GUI、CLI（`node cli.js run`）或 `POST /api/jobs` 执行任何工作流任务（含 dry-run）。
3. **禁止修改用户的 live workflow 文件**：包括在 GUI 中打开并编辑它们（应用有自动保存）。读取或复制到 `.tmp/` 检查不受限。
4. **禁止接触机密**：不读取、不展示、不入库 `envs/*.env`、私钥内容及 SSH agent 密钥。

## 允许的本地验证

- `node tools/verify-dryrun.js`（自带离线 fixture，不连网）
- `node --check` / 单测 / `npm --prefix web run build`
- GUI 浏览器验证只能在 `.tmp/` 下新建临时 workflow 进行（测完删除），不得打开 live workflow 或点击运行按钮
- 需要真实远端连通性验证时，给出命令由用户自行执行

`.tmp/` 目录可自由用于临时测试文件与日志，用后清理。
