# Roblox Animation Skill para Blender

**Português** · [English](README.en.md)

**Roblox Animation Skill** transforma uma ideia em um pacote criativo para produzir animações verticais em estilo Roblox no Blender. Uma chamada cobre premissa, bíblia, roteiro, crítica, ambientação, stills e decupagem.

## Instalação e uso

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

### Exemplo de pedido

> Crie um episódio em que cada campainha acende um caminho até a casa de quem apertou. Entregue bíblia, roteiro revisado, ambientação, stills, decupagem e briefing para Blender.

Você também pode passar um roteiro pronto e pedir só a direção de câmera. Para aprovar o roteiro antes de seguir para a direção, peça esse checkpoint na mesma chamada.

## O que você recebe

| Etapa | Entregas |
| --- | --- |
| História | Bíblia e roteiro por cenas em `roteiros/`. |
| Crítica | Parecer da revisão de lógica em `outputs/NN-nome/critica_roteiro.md`. |
| Visual | `ambientacao.md` e `stills.md` na pasta `outputs/NN-nome/direcao/`. As imagens acompanham as fichas quando solicitadas e quando há uma ferramenta visual disponível. |
| Direção | `decupagem.md` e `briefing-blender.md` na mesma pasta, com enquadramento, ação, continuidade e motivo dos cortes. |

## Diretor de Câmera e validação do roteiro

Quando a ferramenta de subagentes está disponível, a skill passa o roteiro revisado e o material visual a um **Diretor de Câmera** em contexto separado. Ele entrega a decupagem e o briefing, que o agente principal confere. Em sessões sem subagentes, o próprio agente principal faz a direção com a mesma referência. A chamada da skill cobre as duas formas de execução. [Direção de câmera](.agents/skills/roblox-animation-skill/references/diretor-de-camera.md)

A etapa de crítica inclui revisão editorial. Para uma verificação independente, o script em Python usa Claude Code e Codex CLI autenticados para avaliar a bíblia e o roteiro. [Validação de roteiro](.agents/skills/roblox-animation-skill/references/validacao.md)

## Referências

- [Instruções da skill](.agents/skills/roblox-animation-skill/SKILL.md)
- [Modelo de episódio](.agents/skills/roblox-animation-skill/references/modelo-episodio.md)
- [Exemplo de abertura com fichas de stills e decupagem](.agents/skills/roblox-animation-skill/references/decupagem-exemplo.md)
