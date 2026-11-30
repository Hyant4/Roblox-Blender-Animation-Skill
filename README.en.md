# Roblox Animation Skill for Blender

[Português](README.md) · **English**

**Roblox Animation Skill** turns an idea into a creative package for a vertical Roblox-style animation in Blender. One invocation covers the premise, episode bible, script, critique, setting design, stills, and shot breakdown.

## Installation and usage

Clone the repository and open the folder in your editor.

```sh
git clone https://github.com/Hyant4/Roblox-Blender-Animation-Skill.git
cd Roblox-Blender-Animation-Skill
```

| Tool | Where the skill goes | How to invoke it |
| --- | --- | --- |
| Codex | `.agents/skills/roblox-animation-skill/` is already in the repository. | `$roblox-animation-skill` |
| Claude Code | Copy the entire skill folder to `.claude/skills/roblox-animation-skill/` in your project. | `/roblox-animation-skill` |

To use the skill with Codex in another project, copy the entire folder to `.agents/skills/roblox-animation-skill/` at that project's root. Keep the folder together so the references, templates, and script checker are available. The creative workflow and its deliverables use Brazilian Portuguese.

### Example prompt

> Create an episode where pressing a doorbell lights up a path to the home of whoever rang it. Deliver the episode bible, revised script, settings, stills, shot breakdown, and Blender brief.

You can also bring an existing script and ask for camera direction only. If you want to approve the script before moving on to camera direction, request that checkpoint in the same prompt.

## What you get

| Stage | Deliverables |
| --- | --- |
| Story | Episode bible and scene-by-scene script in `roteiros/`. |
| Critique | Story logic review in `outputs/NN-nome/critica_roteiro.md`. |
| Visual planning | `ambientacao.md` for settings and art direction, plus `stills.md` for key frames, in `outputs/NN-nome/direcao/`. Images accompany the frame notes when requested and a visual tool is available. |
| Camera direction | `decupagem.md` and `briefing-blender.md` in the same folder, covering framing, action, continuity, and why each cut happens. |

## Camera Director and script validation

When subagent tools are available, the skill hands the revised script and visual material to a **Camera Director** in a separate context. The Camera Director produces the shot breakdown and Blender brief. The main agent checks both. In sessions without subagent tools, the main agent handles camera direction using the same reference. [Camera direction guide (Portuguese)](.agents/skills/roblox-animation-skill/references/diretor-de-camera.md)

The critique stage includes an editorial review. For a separate check, the Python script uses authenticated Claude Code and Codex CLI sessions to evaluate the episode bible and script. [Script validation guide (Portuguese)](.agents/skills/roblox-animation-skill/references/validacao.md)

## References

- [Skill instructions (Portuguese)](.agents/skills/roblox-animation-skill/SKILL.md)
- [Episode template (Portuguese)](.agents/skills/roblox-animation-skill/references/modelo-episodio.md)
- [Sample opening with still-frame notes and a shot breakdown (Portuguese)](.agents/skills/roblox-animation-skill/references/decupagem-exemplo.md)
