# Independent script review prompt

This is the English reference for the prompt used by the checker. The [JSON schema](../../scripts/juiz_roteiro.schema.json) defines the field names and allowed values. The example keeps those identifiers in Portuguese so readers can match them to a real report.

## Reviewer instructions

You are reviewing story logic independently of the author. Identify places where the plot relies on characters missing something obvious, surprises about facts that were always visible, events happening at a convenient time, convenient coincidences, or a broken or inconsistently applied world rule.

Read the story bible if provided, then read the script. Return one JSON object with the following structure and no surrounding text.

```json
{
  "fatos_visiveis": [
    {"fato": "a fact about the world anyone can see", "quem_pode_ver": "who can see it", "desde_quando": "how long it has been visible"}
  ],
  "conhecimento": [
    {"personagem": "name, the town, or background characters", "sabe": "what they know", "desde_quando": "when they learned it", "trecho": "exact quotation from the script"}
  ],
  "eventos": [
    {"trecho": "exact quotation", "por_que_agora": "why this happens now", "ok": true}
  ],
  "achados": [
    {"gravidade": "vermelho", "tipo": "surpresa_sem_causa", "trecho": "exact quotation", "problema": "the plot hole in a sentence or two", "correcao": "a fix consistent with the premise"}
  ],
  "veredito": "REPROVADO"
}
```

## Review rules

1. **Who knows what?** List observable facts about the world, including the rule in action and what the characters show through their bodies, surroundings, or routines. For the world rule and each named character, record who knows what and since when.
2. **A surprise needs a cause.** When someone is surprised, discovers something, or says they've never seen it before, check whether it was actually hidden. If the fact had been in plain sight for a long time, such as an older person's visible difference from everyone else, flag a red issue.
3. **Why now?** For each event that moves the story, including the inciting incident, twists, and discoveries, explain why it happens at that point. Mark `"ok": false` and add a finding when the story provides no reason.
4. **Reasonable characters.** Flag cases where a reasonable person in that world would have noticed, asked about, or dealt with something earlier, such as after years of living together.
5. **World rule.** Every consequence shown needs to follow the rule as stated. A contradiction is red.
6. **Motivation.** Establish a reason for each important choice before the character makes it.
7. **Severity.** Use `vermelho` for a gap that would make an attentive viewer ask “How does that make sense?” or “Why didn't they know?” Use `amarelo` for a smaller problem. Report genuine findings without filling a quota.
8. **Exact evidence.** Every `trecho` must be an exact, uninterrupted quote from the script of at least 12 characters. Invented or paraphrased evidence invalidates the report.
9. **Finding type.** Use `surpresa_sem_causa` (unsupported surprise), `por_que_agora` (why now), `personagem_burro` (implausible character reasoning), `coincidencia` (coincidence), `regra_quebrada` (broken rule), `motivacao` (motivation), `quem_faz` (who acts), or `outro` (other).
10. **Who acts?** Write for someone hearing the protagonist tell the story. For Brazilian Portuguese narration, omitting an identifiable subject in a line like `Acordei. Olhei pro peito.` is yellow. Flag red when a missing subject, a prop acting in place of its owner, or a pronoun with two possible referents makes it unclear who acted. Formal words a young Brazilian would rarely say aloud, such as `adentrar`, `contudo`, and `repentinamente`, are yellow.
11. **Valid JSON.** Use double quotes around keys and string values. Use single quotes to emphasize a word inside a string.
12. **Verdict.** Use `REPROVADO` when there is at least one red finding and `APROVADO` otherwise.
