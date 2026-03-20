# How to install claude

## Install claude code

Region where Claude can access: `curl -fsSL https://claude.ai/install.sh | bash`

Region where Claude can’t access(if above request failed): `npm install -g @anthropic-ai/claude-code`

## Fill you API KEY in env

Fill YOUR_API_KEY in [claude_envs.txt](./claude_envs.txt).

Add these envs to .bashrc or .zshrc

If user is using a WSL, add following to [claude_envs.txt](./claude_envs.txt)
```bash
# Workaround for Claude Code WSL2 slow input (prevents repeated powershell.exe spawning)
# See: https://github.com/anthropics/claude-code/issues/29672
export USERPROFILE="$(wslpath -w ~)"
```

## Create a settings.json

```bash
mkdir -p $HOME/.claude

echo '{
  "apiKeyHelper": "echo {apiKey}",
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "model": "opus[1m]"
}' > $HOME/.claude/settings.json
```

