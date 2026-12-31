# Processo de trabalho

Scrum adaptado para uma pessoa, com quadro Kanban no GitHub, seguindo o método [solo-scrumban](https://github.com/renanricardosilva/solo-scrumban) 2.7.0. A novidade deste projeto é o time: um PO e três IAs, com as regras em [`AGENTS.md`](../AGENTS.md).

## Configuração do projeto

- **Product Owner:** Renan Ricardo Silva
- **Língua da conversa e dos artefatos:** português do Brasil
- **Ambiente:** Windows · PowerShell · VS Code
- **Sprint:** seis dias de trabalho, de segunda a sábado; folga e planejamento no domingo. A Sprint 0 tem três dias
- **Modo de operação:** gestor. A IA executa; o PO decide e autoriza cada merge
- **Ambiente Python:** `.venv`, com dependências fixadas
- **Diário de campo:** comentário datado na issue de fechamento da sprint
- **Extras do fechamento:** nenhum por enquanto

## Como chamar cada IA

Todas são abertas no terminal do VS Code, na pasta do projeto, uma de cada vez. As três seguem o `AGENTS.md` da raiz.

| IA | Comando | Entrada |
| --- | --- | --- |
| Claude Code | `claude` | Conta do Claude |
| Codex | `codex` | Conta do ChatGPT |
| Antigravity CLI (Gemini) | `agy` | Conta do Google |

O Gemini CLI deixou de atender contas pessoais em 18/06/2026 e foi [substituído pelo Antigravity CLI](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/).

O Claude Code chega às regras pelo `CLAUDE.md`, que só importa o `AGENTS.md`. Mudança de regra se faz no `AGENTS.md`, nunca no `CLAUDE.md`.

**Antes de começar no Codex,** abra `/status`, aba Configuration: a linha Permissions deve mostrar "Ask for approval". Na versão 0.180.0, instalada em 31/12/2026, ela veio como "Approve for me", em que [outra IA aprova no lugar do PO](https://learn.chatgpt.com/docs/sandboxing). Para trocar, use `/permissions`.

**Pedido padrão para uma rodada:**

```
Leia AGENTS.md, docs/concepcao.md e docs/rodadas/01-pergunta-do-projeto.md. Escreva a sua seção da rodada, seguindo as regras de participação. Não altere mais nada e não faça commit.
```

## Como os portões funcionam de verdade

As três IAs usam a conta do PO, então o GitHub não distingue uma da outra nem delas o PO. Por isso:

- **O PR é obrigatório por regra do repositório.** Push direto na `main` é recusado.
- **A aprovação do merge é combinada, e não técnica.** Exigir revisão aprovada travaria o próprio PO, porque [o autor não pode aprovar o próprio PR](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews).
- **Cada ferramenta pede confirmação antes de agir.** Nenhuma roda em modo de aprovação automática. No Claude Code, `.claude/settings.json` pede confirmação para push e merge e recusa push forçado; essa regra compara o texto do comando e não é uma barreira de segurança.

Para um bloqueio técnico, as IAs usariam uma segunda conta do GitHub, sem poder de administração, e a `main` exigiria a aprovação do PO. Fica para quando o time provar que vale a pena.

## Fluxo de uma issue

1. A issue nasce com critérios de aceite em caixinhas.
2. O PO põe a etiqueta `aprovado`.
3. A IA responsável cria a branch, trabalha e abre o PR com `Closes #N`.
4. As outras duas IAs criticam, e a responsável responde a cada ponto, conforme o [ciclo de crítica](../AGENTS.md#o-ciclo-de-crítica).
5. O PO lê, decide e autoriza o merge (*squash and merge*).

## Histórico de velocidade

| Sprint | Período | Planejado | Entregue | Sessões | Pts/sessão |
| --- | --- | --- | --- | --- | --- |
| 0 | 04/01 a 06/01/2027 | fora da velocidade | | | |
