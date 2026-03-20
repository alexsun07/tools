# How to install claude

## Install claude code

Region where Claude can access: `curl -fsSL https://claude.ai/install.sh | bash`

Region where Claude can’t access(if above request failed): `npm install -g @anthropic-ai/claude-code`

## Fill you API KEY in env

Fill YOUR_API_KEY in [claude_envs.txt](./claude_envs.txt).

Add these envs to .bashrc or .zshrc

## Create a settings.json

```
mkdir -p $HOME/.claude

echo '{
  "apiKeyHelper": "echo {apiKey}",
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "model": "opus[1m]"
}' > $HOME/.claude/settings.json
```

