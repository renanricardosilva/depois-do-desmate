# Sprint 0: concepção

**Objetivo:** decidir, com evidência, qual pergunta o projeto responde e se ele segue para a Sprint 1.

**Período:** segunda 04/01 a quarta 06/01/2027, 3 sessões (decisão do PO em 31/12/2026). Os pontos ficam fora da velocidade.

**Compromisso (12 pts, proposta):** issues 1 a 4 · **Desafio (2 pts, proposta):** issue 5

| Dia | O que acontece |
| --- | --- |
| Segunda | Issue 1; Renan ajusta a abertura da rodada 1 |
| Terça | Issues 2 e 3 |
| Quarta | Issue 4, e a 5 se a conversa já tiver ocorrido |

Os pontos são uma proposta para o planning poker.

## 1. `docs: base do repositório e contrato do time` (2 pts)

Deixar o repositório pronto para as três IAs trabalharem com as mesmas regras.

- [ ] Repositório criado, com README, licença, `AGENTS.md`, concepção e processo
- [ ] Etiqueta `aprovado` criada
- [ ] Regra na `main`: PR obrigatório, sem push forçado e sem exclusão; push direto testado e recusado
- [ ] Cada IA, aberta na pasta, responde qual é o papel dela sem ajuda
- [ ] Integrado ao `main` via PR revisado

## 2. `docs: rodada 1, a pergunta do projeto` (3 pts)

Ouvir as três IAs e escolher entre descrever, medir o efeito ou as duas em ordem.

- [ ] Abertura revista pelo PO
- [ ] Críticas do Codex e do Gemini escritas, cada uma pela própria IA
- [ ] Resposta do Claude a cada ponto levantado
- [ ] Decisão do PO escrita, com motivo e data
- [ ] Integrado ao `main` via PR revisado

## 3. `docs: investigar se há grupo de comparação` (5 pts, `spike`)

Descobrir, em no máximo uma sessão, quantos desmates sem embargo existem para comparar.

- H1: há alertas do MapBiomas no ES, de 2019 a 2023, com 0,5 ha ou mais e sem embargo coincidente
- H2: dá para separar os que tinham autorização de supressão

**Critérios de aceite**

- [ ] Previsão escrita antes de rodar
- [ ] Download dos alertas testado, com data, formato e licença
- [ ] Contagem de alertas com e sem embargo, com a regra de sobreposição descrita
- [ ] H2 respondida, ou registrado por que não foi possível
- [ ] Nenhum campo pessoal lido ou gravado
- [ ] Código que refaz a contagem do zero, com um teste da regra de sobreposição
- [ ] Integrado ao `main` via PR revisado

## 4. `docs: fechamento da concepção` (2 pts)

- [ ] `docs/concepcao.md` atualizado com a decisão da rodada 1 e o resultado da investigação
- [ ] ADR 0001 escrito, com a unidade de análise
- [ ] Decisão do PO: seguir, ajustar ou stand-by
- [ ] Balanço do time de IAs: o que cada uma acrescentou, o tempo do PO e se vale manter as três
- [ ] Integrado ao `main` via PR revisado

## 5. `docs: conversa com a persona principal` (2 pts, `stretch`)

- [ ] Conversa de 15 a 30 minutos com alguém no papel da Diana ou do Rui, com as cinco perguntas da concepção
- [ ] Registro sem nome, cargo identificável ou contato
- [ ] Personas marcadas como confirmadas ou corrigidas
- [ ] Integrado ao `main` via PR revisado

Se a conversa não couber nesses dias, ela entra na Sprint 1.
