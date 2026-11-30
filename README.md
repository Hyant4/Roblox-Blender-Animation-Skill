# Roblox Animation Skill para Blender

[Português](#português) · [English](#english)

## Português

**Roblox Animation Skill** transforma uma ideia em um pacote criativo para produzir animações verticais em estilo Roblox no Blender. Uma chamada cobre premissa, bíblia, roteiro, crítica, ambientação, stills e decupagem. A entrega segue o idioma do pedido ou o idioma que você especificar.

### Instalação e uso

Clone o repositório e abra a pasta no seu editor.

```sh
git clone https://github.com/Hyant4/Roblox-Blender-Animation-Skill.git
cd Roblox-Blender-Animation-Skill
```

| Ferramenta | Onde fica a skill | Como chamar |
| --- | --- | --- |
| Codex | `.agents/skills/roblox-animation-skill/`, pasta que já vem no repositório. | `$roblox-animation-skill` |
| Claude Code | Copie a pasta inteira da skill para `.claude/skills/roblox-animation-skill/` no projeto. | `/roblox-animation-skill` |

Para usar a skill no Codex em outro projeto, copie a pasta inteira para `.agents/skills/roblox-animation-skill/` na raiz desse projeto. A pasta contém as referências, os modelos e o verificador de roteiro.

#### Exemplo de pedido

> Crie um episódio em que cada campainha acende um caminho até a casa de quem apertou. Entregue bíblia, roteiro revisado, ambientação, stills, decupagem e briefing para Blender.

Você também pode passar um roteiro pronto e pedir só a direção de câmera. Para aprovar o roteiro antes de seguir para a direção, peça esse checkpoint na mesma chamada.

### O que você recebe

| Etapa | Entregas |
| --- | --- |
| História | Bíblia e roteiro por cenas em `roteiros/`. |
| Crítica | Parecer da revisão de lógica em `outputs/NN-nome/critica_roteiro.md`. |
| Visual | `ambientacao.md` e `stills.md` na pasta `outputs/NN-nome/direcao/`. As imagens acompanham as fichas quando solicitadas e quando há uma ferramenta visual disponível. |
| Direção | `decupagem.md` e `briefing-blender.md` na mesma pasta, com enquadramento, ação, continuidade e motivo dos cortes. |

### Diretor de Câmera e validação do roteiro

Quando a ferramenta de subagentes está disponível, a skill passa o roteiro revisado e o material visual a um **Diretor de Câmera** em contexto separado. Ele entrega a decupagem e o briefing, que o agente principal confere. Em sessões sem subagentes, o próprio agente principal faz a direção com a mesma referência. A chamada da skill cobre as duas formas de execução. [Direção de câmera](.agents/skills/roblox-animation-skill/references/diretor-de-camera.md)

A etapa de crítica inclui revisão editorial. Para uma verificação independente, o script em Python usa Claude Code e Codex CLI autenticados para avaliar a bíblia e o roteiro. [Validação de roteiro](.agents/skills/roblox-animation-skill/references/validacao.md)

### Referências

- [Instruções da skill](.agents/skills/roblox-animation-skill/SKILL.md)
- [Modelo de episódio](.agents/skills/roblox-animation-skill/references/modelo-episodio.md)
- [Exemplo de abertura com fichas de stills e decupagem](.agents/skills/roblox-animation-skill/references/decupagem-exemplo.md)

---

## English

**Roblox Animation Skill** turns an idea into a creative package for a vertical Roblox-style animation in Blender. One invocation covers the premise, episode bible, script, critique, setting design, stills, and shot breakdown.

### Installation and usage

Clone the repository and open the folder in your editor.

```sh
git clone https://github.com/Hyant4/Roblox-Blender-Animation-Skill.git
cd Roblox-Blender-Animation-Skill
```

| Tool | Where the skill goes | How to invoke it |
| --- | --- | --- |
| Codex | `.agents/skills/roblox-animation-skill/` is already in the repository. | `$roblox-animation-skill` |
| Claude Code | Copy the entire skill folder to `.claude/skills/roblox-animation-skill/` in your project. | `/roblox-animation-skill` |

To use the skill with Codex in another project, copy the entire folder to `.agents/skills/roblox-animation-skill/` at that project's root. Keep the folder together so the references, templates, and script checker are available. The workflow and deliverables follow the language of your prompt. You can also request a different output language or a regional variety, such as American English.

#### Example prompt

> Create an episode where pressing a doorbell lights up a path to the home of whoever rang it. Deliver the episode bible, revised script, settings, stills, shot breakdown, and Blender brief.

You can also bring an existing script and ask for camera direction only. If you want to approve the script before moving on to camera direction, request that checkpoint in the same prompt.

### What you get

| Stage | Deliverables |
| --- | --- |
| Story | Episode bible and scene-by-scene script in `roteiros/`. |
| Critique | Story logic review in `outputs/NN-nome/critica_roteiro.md`. |
| Visual planning | `ambientacao.md` for settings and art direction, plus `stills.md` for key frames, in `outputs/NN-nome/direcao/`. Images accompany the frame notes when requested and a visual tool is available. |
| Camera direction | `decupagem.md` and `briefing-blender.md` in the same folder, covering framing, action, continuity, and why each cut happens. |

### Camera Director and script validation

When subagent tools are available, the skill hands the revised script and visual material to a **Camera Director** in a separate context. The Camera Director produces the shot breakdown and Blender brief. The main agent checks both. In sessions without subagent tools, the main agent handles camera direction using the same reference. [Camera direction guide](.agents/skills/roblox-animation-skill/references/en/camera-direction.md)

The critique stage includes an editorial review. For a separate check, the Python script uses authenticated Claude Code and Codex CLI sessions to evaluate the episode bible and script. [Script validation guide](.agents/skills/roblox-animation-skill/references/en/script-validation.md)

### References in English

- [Complete workflow](.agents/skills/roblox-animation-skill/references/en/workflow.md) and [Showrunner guide](.agents/skills/roblox-animation-skill/references/en/showrunner.md)
- [Episode template](.agents/skills/roblox-animation-skill/references/en/episode-template.md) and [earlier episode-writing method](.agents/skills/roblox-animation-skill/references/en/legacy-episode-writing.md)
- [Script critique](.agents/skills/roblox-animation-skill/references/en/script-critique.md) and [independent review prompt](.agents/skills/roblox-animation-skill/references/en/script-review-prompt.md)
- [Setting design](.agents/skills/roblox-animation-skill/references/en/setting-design.md) and [stills guide](.agents/skills/roblox-animation-skill/references/en/stills.md)
- [Camera example with a five-second shot breakdown](.agents/skills/roblox-animation-skill/references/en/camera-example.md)
