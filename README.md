# Diretor de Animação

**Roblox Animation Skill** conduz a criação de um vídeo vertical em estilo Roblox, da ideia ao pacote visual para produção no Blender. Uma chamada reúne o trabalho de showrunner, roteiro, crítica, ambientação, stills e direção de câmera. A skill delega a decupagem e o briefing a um subagente quando a ferramenta estiver disponível.

| Etapa | Entrega |
| --- | --- |
| História | Premissa, bíblia, roteiro por cenas e revisão de lógica. |
| Visual | Ambientação, elenco, objetos de continuidade e stills ou fichas visuais. |
| Direção | Decupagem plano a plano e briefing para produção no Blender. |

No Codex, abra este repositório e use `$roblox-animation-skill`. No Claude Code, copie a pasta `.agents/skills/roblox-animation-skill` inteira para `.claude/skills/roblox-animation-skill` no seu projeto e use `/roblox-animation-skill`.

Exemplo de pedido:

> Use Roblox Animation Skill para criar o pacote completo de um vídeo em que as campainhas acendem um caminho até a casa de quem apertou. Quero roteiro, bíblia, ambientação, stills e os primeiros planos detalhados.

Comece pela [skill](.agents/skills/roblox-animation-skill/SKILL.md). O [modelo de episódio](.agents/skills/roblox-animation-skill/references/modelo-episodio.md) e o [exemplo de abertura](.agents/skills/roblox-animation-skill/references/decupagem-exemplo.md) mostram o formato das entregas. O [verificador de roteiro](.agents/skills/roblox-animation-skill/references/validacao.md) usa Python e, para emitir pareceres independentes, Claude Code e Codex CLI autenticados.
