# 项目级 Agent 约定 — onboarding-manual

## GitHub 推送约定（永久生效）

- **远程协议**：SSH（不要用 HTTPS，避免每次输 PAT）
- **SSH key**：`~/.ssh/id_ed25519`
- **Key 标签**：`Lou's MacBook`
- **Fingerprint**：`SHA256:rl41EiBM3KqKTsjZMI5PloUxpQNz0o/0vI2DP2FWOCs`
- **默认 remote 格式**：`git@github.com:<owner>/<repo>.git`
- **当前仓库**：`git@github.com:profundity-max/onboarding-manual.git`

## 推送流程（标准步骤）

1. 确认 remote 是 SSH：
   ```bash
   git remote -v   # 应看到 git@github.com:... 而非 https://
   ```
   如果是 HTTPS，转换：
   ```bash
   git remote set-url origin git@github.com:profundity-max/onboarding-manual.git
   ```
2. 推送：
   ```bash
   git push -u origin main
   ```

## 鉴权排查

- 报 `Permission denied (publickey)`：先跑 `ssh -T git@github.com`，看到 `Hi profundity-max!` 即 OK。
- 报 `Could not read Username`：说明 remote 还是 HTTPS，重新 `git remote set-url` 切到 SSH。
- 首次连 GitHub 会问 known_hosts，用：
  ```bash
  ssh -T -o StrictHostKeyChecking=accept-new git@github.com
  ```

## 不要再做的事

- ❌ 不要尝试安装 `gh` CLI 来替代 SSH
- ❌ 不要让用户提供 PAT（除非 SSH 完全不可用）
- ❌ 不要把 SSH 公钥内容明文贴到对话里（除非用户明确要求重新生成）