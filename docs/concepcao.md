# Concepção: depois do desmate

- **Situação:** em andamento, na Sprint 0 (ver [sprint-00](sprints/sprint-00.md))
- **Testes de dados e piloto:** 30/12/2026
- **Decidido por:** a definir por Renan Ricardo Silva (Product Owner)

Um acompanhamento público do que acontece com cada área desmatada no Espírito Santo: se a floresta volta, se vira outro uso ou se é derrubada de novo.

## Problema

O Espírito Santo sabe onde desmataram, mas não há resultado público localizado sobre o que aconteceu depois. Entre 2018 e 2023, 3.097 áreas de 0,1 ha ou mais foram embargadas por desmatamento, segundo a [camada pública de fiscalizações do Idaf e do BPMA](https://ide.geobases.es.gov.br). Só 271 (9%) reaparecem depois em outra infração, quase sempre por descumprir o embargo.

Sobre as outras 2.826, a base não diz nada: a floresta pode ter voltado ou a área pode ter virado lavoura. O embargo existe para permitir a recuperação, e ninguém de fora consegue saber se ele cumpre esse papel.

A obrigação já está escrita. O [Decreto 5736-R/2024](https://idaf.es.gov.br/Media/idaf/Documentos/Legisla%C3%A7%C3%A3o/GELCOF/DEC-5736-2024-Espirito%20Santo-ES.pdf) prevê monitorar a restauração por satélite e publicar as áreas embargadas. Já a [norma de desembargo](https://idaf.es.gov.br/Media/idaf/Documentos/Normas%20de%20procedimentos/GELCOF/NP_Exclusiva_IDAF_n_019_-_Solicita%C3%A7%C3%A3o_de_Desembargo_ou_Desinterdi%C3%A7%C3%A3o_-_%C3%A1reas_ambiental_e_florestal.pdf) não trata do acompanhamento da recuperação.

**Objetivo de aprendizagem:** praticar geoprocessamento, séries temporais de imagem e validação estatística de um modelo.

## Personas

As quatro são suposições até uma conversa com alguém em cada papel. A principal é a promotora: quando duas necessidades competirem, vale a dela.

| Persona | Decisão que toma | Como faz hoje | O que atrapalha |
| --- | --- | --- | --- |
| **Diana, promotora** (principal) | De quais áreas cobrar a recuperação | Pede informação caso a caso | Não saber quais embargos foram descumpridos |
| **Rui, chefe da fiscalização** | Onde vale a pena voltar a campo | Volta quando há nova denúncia ou alerta | Milhares de áreas e poucas equipes |
| **Clara, coordenação do monitoramento** | O que mostrar como resultado do programa | Soma multas e hectares embargados | Não ter um indicador de recuperação |
| **Lia, planejadora da restauração** | Onde basta proteger e onde é preciso plantar | Usa mapas de áreas prioritárias | Não saber onde a floresta volta sozinha |

**Cinco perguntas para a conversa com a “Diana”:**

1. Conte o último caso de embargo que você acompanhou, do começo ao fim.
2. Como você ficou sabendo se a área se recuperou?
3. O que você precisa ter em mãos para pedir uma providência?
4. Que tipo de prova por imagem já foi aceita, e qual foi contestada?
5. O que acontece com um caso quando a informação não chega?

## Histórias de usuário

**1. Ficha da área**

Como Diana, quero informar o número do embargo e ver o que houve com a área, para decidir se peço providência.

- [ ] Mostra data, tamanho, estágio da vegetação na época e situação atual
- [ ] Traz a imagem de antes, a do embargo e a mais recente, com as datas
- [ ] Diz com que evidência chegou à situação e quando ela foi inconclusiva
- [ ] Não traz nome nem CPF

**2. Lista para voltar a campo**

Como Rui, quero as áreas ordenadas pela chance de descumprimento, para usar bem as equipes.

- [ ] Cada área mostra o motivo da posição na lista
- [ ] Dá para filtrar por município, tamanho e ano do embargo
- [ ] Baixa em formato que abre no QGIS e no celular

**3. Indicador de recuperação**

Como Clara, quero saber quanto da área embargada está se recuperando, para mostrar resultado além da multa.

- [ ] O número vem com margem de erro
- [ ] Só entram áreas com três anos ou mais desde o embargo
- [ ] Mostra também quantas ficaram inconclusivas

**4. Contestação**

Como Rui, quero apontar uma classificação errada, para que ela seja corrigida antes de virar cobrança.

- [ ] O registro guarda motivo, data e quem conferiu
- [ ] A correção entra na próxima avaliação do método

**5. O que ajuda a floresta a voltar**

Como Lia, quero saber em que condições a regeneração vinga, para escolher entre proteger e plantar.

- [ ] Compara relevo, distância de mata, chuva e uso anterior
- [ ] Diz o que é associação e não promete causa

## Estado da arte

A pergunta já foi respondida para a Amazônia, com resultado duro: só 13,1% das áreas embargadas mostravam recuperação. Nenhuma das referências abaixo a responde para áreas pequenas de Mata Atlântica.

| Referência | O que faz bem | O que deixa sem resposta |
| --- | --- | --- |
| [Silva e outros, 2022](https://iopscience.iop.org/article/10.1088/1748-9326/ac6398) | Avalia 6.972 embargos de 2008 a 2017 na Amazônia, com série Landsat e amostra interpretada | Só áreas acima de 6,25 ha. No ES, esse corte deixaria 102 das 9.325 áreas embargadas por desmate |
| [Monitor da Recuperação, MapBiomas, 2025](https://brasil.mapbiomas.org/wp-content/uploads/sites/4/2025/10/Factsheet-Monitor_de_Recuperacao_22.10_v3.pdf) | Combina uso atual, transição e índice de vegetação em escala nacional | Não lista os embargos estaduais do ES; cerca de dois terços da área ficam inconclusivos |
| [Piffer e outros, 2022](https://doi.org/10.1088/1748-9326/ac5ae1) | Mostra que parte da regeneração da Mata Atlântica é derrubada de novo, em média aos 7,9 anos | Não separa áreas embargadas |
| [Heiman, 2026](https://arxiv.org/pdf/2605.05547) | Compara 1.729 áreas em restauração de São Paulo com florestas de referência, usando dados AlphaEarth | Só áreas de 1 ha ou mais; o sinal ainda é ruidoso |

**O que este projeto faz que os outros não fazem:** acompanha embargos estaduais pequenos, em que a lavoura de café se confunde com a floresta que volta.

**Práticas a adotar:** amostra sorteada e interpretada por pessoas, margem de erro em todo número e código aberto que refaz o resultado do zero. Fica de fora, por ser excesso para uma pessoa, treinar um modelo próprio de imagens.

## Dados

O projeto pode nascer inteiro com dados públicos. As camadas do [Geobases](https://ide.geobases.es.gov.br) e as imagens Sentinel-2 responderam em 30/12/2026.

| Fonte | Situação | O que tem | Lacuna |
| --- | --- | --- | --- |
| Fiscalizações Idaf e BPMA | Testada | 15.221 polígonos até 30/11/2026; 9.325 são desmates com embargo, somando 6.396 ha | Não informa quais já foram desembargados |
| Parque cafeeiro 2026 | Testada | 100.394 polígonos em todo o estado | Mapa feito por classificação automática; acurácia não informada na camada |
| Reflorestar, áreas apoiadas | Testada | 18.548 polígonos, com modalidade: floresta em pé, regeneração natural, plantio e outras | Tem campos que o projeto não lê |
| Uso do solo IJSN 2019–2020 | Acesso confirmado | 556.909 polígonos, sobre imagem Kompsat | Uma data só |
| Floresta plantada 2025 | Testada em 29/12 | 7.060 polígonos | Só o norte do estado |
| Imagens Sentinel-2 | Testada | Imagem limpa nas 18 áreas testadas, em 2018, 2021 e 2026 | 0,5 ha equivale a só 50 pixels |
| [Alertas do MapBiomas](https://alerta.mapbiomas.org/en/relatorio/) | Link localizado | Polígonos de 2019 a 2025 | Download não testado |
| AlphaEarth | Não testada | Dados anuais de 10 m, de 2017 a 2025 | Exige conta no Google Earth Engine |

**Tamanho das áreas.** Metade dos desmates embargados tem menos de 0,28 ha. Um corte em 0,5 ha fica com 35% das áreas, mas com 83% dos hectares.

### Piloto de 30/12/2026

**Volta à base.** As 271 áreas do problema são as que tiveram nova infração 180 dias ou mais depois, cobrindo ao menos 20% da superfície. Dessas, 243 (90%) são por desrespeito ao embargo. O número é um piso, porque só conta onde houve nova fiscalização.

**Café onde havia embargo.** Das 1.469 áreas de 0,5 ha ou mais embargadas entre 2018 e 2023, 310 (21%) têm metade ou mais da superfície mapeada como café em 2026. Repetindo o teste com cada polígono deslocado 1 km, são 134 (9%).

É um sinal forte, mas ainda não é prova de descumprimento. O mapa de café pode errar, a área pode ter sido regularizada, e parte do café pode ser anterior ao embargo.

**Verde não quer dizer floresta.** Em 18 áreas, o índice de vegetação (NDVI) médio de 2026 foi maior onde há café (0,73, em 8 áreas) do que nas demais (0,65, em 10). Medir só o verde contaria lavoura como recuperação.

## Método

Cada área recebe uma de cinco situações, e a imagem nunca decide sozinha:

- **Em recuperação:** a vegetação se aproxima, ano a ano, de florestas de referência
- **Convertida:** virou café, pasto ou outra lavoura
- **Silvicultura:** virou eucalipto ou outro plantio florestal
- **Novo desmate:** a vegetação voltou a ser derrubada ou houve nova autuação
- **Inconclusiva:** as evidências se contradizem ou a área é pequena demais

**Como medir a volta da floresta.** A referência vem do Reflorestar: 4.454 áreas de floresta em pé mostram o ponto de chegada, e 4.121 de regeneração natural mostram o caminho. A pergunta deixa de ser “está verde?” e passa a ser “está ficando parecida com uma mata em regeneração?”.

**Três versões respondem às mesmas áreas:**

1. **A. Só mapas:** cruza café, silvicultura e novas infrações, sem imagem.
2. **B. Mapas e série temporal:** acrescenta índices do Sentinel-2 em cada estação seca.
3. **C. Aprendizado de máquina:** treina um classificador com as áreas de referência e os dados AlphaEarth.

Se B empatar com C, fica B, que é mais fácil de explicar a um juiz ou a um produtor.

**Validação.** São sorteadas 200 áreas, divididas por situação e tamanho. Duas pessoas interpretam as imagens sem ver a resposta do método, e a discordância entre elas também é publicada.

## Desenho

Tudo parte do polígono embargado, e nada é publicado antes de uma conferência por pessoas.

```mermaid
flowchart TD
    A["Áreas embargadas por desmate<br/>9.325 polígonos, 2018 a 2026"] --> B["1. Nova infração<br/>O lugar foi autuado de novo?"]
    A --> C["2. Uso atual<br/>Os mapas mostram lavoura?"]
    A --> D["3. Vegetação<br/>Parece uma mata em regeneração?"]
    B --> E["Situação da área<br/>Em recuperação, convertida, silvicultura,<br/>novo desmate ou inconclusiva"]
    C --> E
    D --> E
    E --> F["Conferência por pessoas<br/>200 áreas sorteadas"]
    F --> G["Ficha, lista de campo e painel"]
```

**Menor entrega útil:** a lista das áreas de 2018 a 2023 com a situação da versão A, para a Diana (histórias 1 e 2). Ela fica pronta na etapa 1, sem depender de imagem.

**Primeira decisão estrutural (ADR 0001):** a unidade de análise é o polígono do embargo, e não o pixel nem a propriedade. Áreas sobrepostas do mesmo embargo viram uma só.

**Tecnologia, por último:** Python e PostgreSQL/PostGIS, já usados nos outros projetos, e QGIS para conferir. As imagens vêm por serviço aberto na nuvem, sem baixar cenas inteiras.

**Ligação com o ES MAIS:** o programa detecta, a ferramenta de triagem decide aonde ir, e este projeto mostra o que restou. O código do alerta e o número do embargo são as chaves que podem unir os três.

## Limites declarados

- **Não declara descumprimento.** Diz “área mapeada como café em 2026”. Quem conclui é o órgão, porque a base não informa os desembargos.
- **Não mede o efeito do embargo.** Quase todo desmate autuado foi embargado, então falta um grupo comparável sem embargo dentro dessa camada. A [rodada 1](rodadas/01-pergunta-do-projeto.md) discute se ele existe fora dela.
- **Não mede qualidade ecológica.** Satélite vê cobertura, e não diversidade de espécies.
- **Não avalia áreas recentes.** Antes de três anos, é cedo para falar em recuperação.
- **Não cobre todo desmate.** Só entram as áreas que alguém fiscalizou.
- **Não usa nome, CPF nem nome de propriedade**.

## Etapas

Cada etapa cabe em uma sprint de seis dias e termina com algo que dá para mostrar. A etapa 5 só existe se a validação passar da meta.

| Etapa | O que é | O que dá para mostrar no fim |
| --- | --- | --- |
| 0. Concepção | Este documento e uma conversa com a “Diana” ou o “Rui” | Decisão do PO |
| 1. Base única e versão A | Limpar repetições, juntar as camadas no PostGIS e cruzar com café, silvicultura e novas infrações | Lista e mapa das áreas de 2018 a 2023 |
| 2. Séries de imagem e versão B | Referências do Reflorestar e índices de 2017 a 2026 | Vinte fichas com antes, durante e depois |
| 3. Validação | 200 áreas interpretadas por duas pessoas | Acerto por situação e indicador com margem de erro |
| 4. Versão C e publicação | Classificador, comparação A × B × C e painel | Painel público com resultado por município |
| 5. O que ajuda a floresta a voltar | Relevo, distância de mata, chuva e uso anterior | Mapa de onde a regeneração tende a vingar |

**Critério de sucesso (meta proposta):** ao fim da etapa 3, acertar ao menos 80% das áreas “em recuperação” e “convertidas”. Além disso, uma pessoa do Ministério Público ou do Idaf usou dez fichas e disse o que mudaria.

## Riscos e decisões

O principal risco é acusar alguém por engano. Os polígonos já são públicos, mas dizer que um deles virou café é uma afirmação nova, feita por este projeto.

- **Mapa de café:** se a acurácia for baixa, a versão A perde força. A validação da etapa 3 mede isso.
- **Números oficiais:** a camada soma 6.396 ha embargados por desmate de 2018 a novembro de 2026. Outro período ou critério dá outro total.

| Decisão do PO | Opções | Recomendação |
| --- | --- | --- |
| Persona principal | Promotora · chefe da fiscalização | Promotora: é quem cobra a recuperação |
| Menor área analisada | 0,1 ha · 0,5 ha · 1 ha | 0,5 ha: guarda 83% dos hectares e tem uns 50 pixels |
| O que fica público | Cada polígono com a situação · só o resumo por município | Resumo por município; detalhe só para os órgãos |
| Repositório | Repositório novo · pasta no monitoramento-florestal-es | **Decidido em 31/12/2026:** repositório novo, porque as regras do time de IAs valem para o repositório inteiro |
| Pergunta central | Descrever o que houve · medir o efeito do embargo | Descrever primeiro; medir o efeito só se houver grupo de comparação (rodada 1) |
| Início da Sprint 1 | Logo após a Sprint 0 · depois das frentes em andamento | Decidir no fechamento da Sprint 0 |

**Situação:** em andamento. Recomendação: seguir, porque os dados essenciais foram testados e o piloto já mostrou um sinal que merece explicação. Falta uma conversa com uma das personas.
