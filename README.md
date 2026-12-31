# Depois do desmate

O que acontece com uma área no Espírito Santo depois que ela é embargada por desmatamento? A floresta volta, a área vira lavoura ou é derrubada de novo?

**Situação:** em concepção (Sprint 0). Ainda não há resultado publicado.

## Por que isso importa

Entre 2018 e 2023, 3.097 áreas de 0,1 ha ou mais foram embargadas por desmatamento no estado. Só 271 (9%) reaparecem depois em outra infração. Sobre as outras 2.826, a base pública não diz o que aconteceu.

Fonte: [camada de fiscalizações do Idaf e do BPMA, no Geobases](https://ide.geobases.es.gov.br), consultada em 30/12/2026.

## O que o projeto não faz

- Não declara que um embargo foi descumprido.
- Não mede qualidade ecológica, só cobertura vista por satélite.
- Não usa dados pessoais nem dados internos de órgãos.

A lista completa está na [concepção](docs/concepcao.md#limites-declarados).

## Etapas

| Etapa | Entrega | Situação |
| --- | --- | --- |
| 0. Concepção | Pergunta definida e decisão de seguir | em andamento |
| 1. Base única | Lista e mapa das áreas de 2018 a 2023 | |
| 2. Séries de imagem | Fichas com antes, durante e depois | |
| 3. Validação | Acerto do método, com margem de erro | |
| 4. Publicação | Painel por município | |
| 5. O que ajuda a floresta a voltar | Mapa de onde a regeneração tende a vingar | |

## Como é feito

Uma pessoa decide e três IAs trabalham com papéis definidos: Claude responde pelo método, Codex pelos dados e pelo código, e Gemini pela revisão final das conclusões. Em cada parte, as outras duas criticam antes da decisão. Toda conversa e toda decisão ficam registradas.

- [Contrato do time](AGENTS.md)
- [Concepção](docs/concepcao.md)
- [Rodada 1: qual é a pergunta do projeto?](docs/rodadas/01-pergunta-do-projeto.md)
- [Sprint 0](docs/sprints/sprint-00.md)
- [Processo de trabalho](docs/processo.md)

## Autor

Renan Ricardo Silva
