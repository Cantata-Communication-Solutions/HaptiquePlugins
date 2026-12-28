# Haptique config for Claude

Connect your Haptique account to review RS90 remotes, plan compatible TV connections and preview custom sequences. The cloud service currently accepts invited accounts. Sign in through the Haptique browser page when prompted and complete any email verification.

## Connect

In Claude web or Desktop, add a custom connector using `https://mcp.haptique.io/mcp/owner`. Select OAuth and automatic registration (DCR), then sign in.

For Claude Code, extract the plugin ZIP, including the hidden `.claude-plugin` directory and `.mcp.json`, then start Claude Code from your workspace.

```sh
claude --plugin-dir "/absolute/path/to/Haptique-Claude"
```

Run `/mcp` to view the connection and sign in through the browser when prompted.

## What you can do

The cloud server provides ten tools for checking compatibility, planning a room, reviewing account setup, preparing and adding a TV, and reviewing or saving sequences. Try one of these requests.

- “Show my linked Haptique remotes.”
- “Help me set up my TV.”
- “Preview a Watch TV sequence for my RS90.”

The hosted service cannot discover devices on your local network. Provide the TV platform and network address when requested. Review a TV setup plan or sequence preview and approve it before saving. Some devices require pairing and testing on the remote.

[Privacy policy](https://www.cantatacs.com/privacy-policy) · [Support](https://support.haptique.io)
