# Validate the script

The checker in the skill's `scripts/` folder runs two independent reviewers in clean sessions. It verifies that their reports quote the story and checks for unresolved blocking findings. See the [review prompt in English](script-review-prompt.md) and the [JSON schema](../../scripts/juiz_roteiro.schema.json). The script uses the original Portuguese prompt.

1. Start with an editorial pass using [Script critique](script-critique.md) and record the fixes.
2. Run the commands from your project's root. Use the `.claude/skills` prefix if you installed the skill there.
3. Fix the causes of blocking findings and run the check again. Report remaining issues or unavailable CLIs.

```sh
python .agents/skills/roblox-animation-skill/scripts/conferir_roteiro.py juizes roteiros/NN-nome-roteiro.md --biblia roteiros/NN-nome-biblia.md
python .agents/skills/roblox-animation-skill/scripts/conferir_roteiro.py conferir roteiros/NN-nome-roteiro.md --biblia roteiros/NN-nome-biblia.md
```

Reports go in `outputs/NN-nome/`. Set `CLAUDE_JUIZ_MODELO` and `CODEX_JUIZ_MODELO` to choose models available on your account. The `juizes` command sends the bible and script to the configured CLIs. The `conferir` command checks the saved reports locally.
