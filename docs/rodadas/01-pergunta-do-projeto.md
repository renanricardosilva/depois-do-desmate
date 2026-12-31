# Rodada 1: qual é a pergunta do projeto?

- **Situação:** aberta
- **Ordem:** PO abre → Claude propõe → Codex e Gemini criticam → Claude responde → PO decide
- **Leia antes:** `AGENTS.md` e `docs/concepcao.md`

## Abertura do PO

> Rascunho feito a partir da conversa de 31/12/2026. Renan ajusta antes de chamar as outras IAs.

Quero um projeto desafiador, que use ciência de dados avançada e some ao meu portfólio, sobre o que acontece com as áreas embargadas por desmatamento no Espírito Santo. Preciso decidir qual pergunta ele responde:

- **A. Descrever:** o que aconteceu com cada área embargada?
- **B. Medir o efeito:** a floresta volta mais onde houve embargo do que voltaria sem ele?
- **C. As duas, em ordem:** descrever primeiro e medir o efeito só se os dados permitirem.

## Proposta do Claude (responsável pelo método)

**Posição: C.** A descrição é a entrega garantida. O efeito do embargo é a parte mais avançada, mas ainda não sabemos se há com quem comparar.

**O obstáculo.** Na camada de fiscalizações, quase todo desmate autuado foi embargado. Dentro dela, portanto, não existe grupo sem embargo. A concepção declara isso como limite.

**A saída possível.** O MapBiomas Alerta publica desmates a partir de 0,3 ha, detectados desde janeiro de 2019, fiscalizados ou não. Os alertas que não coincidem com nenhum embargo seriam o grupo de comparação. O [estudo de referência na Amazônia](https://iopscience.iop.org/article/10.1088/1748-9326/ac6398) só analisou áreas embargadas; comparar com áreas sem embargo seria a contribuição daqui.

**Como eu faria.**

- Unidade: o alerta do MapBiomas, nos dois grupos. Usar o polígono do embargo em um e o do alerta no outro compararia dois jeitos de desenhar, e não dois destinos.
- Período: desmates de 2019 a 2023, para ter três anos de acompanhamento.
- Pareamento por tamanho, ano, relevo, distância de mata, uso anterior e município.
- Teste de sensibilidade: quão forte teria de ser um fator não medido para desfazer o resultado?

**O que pode derrubar isso.**

- O fiscal não vai a lugares ao acaso, e o motivo da visita pode afetar a regeneração.
- Parte dos alertas sem embargo pode ser supressão autorizada, em que ninguém espera que a floresta volte.
- O próprio MapBiomas avisa que o cruzamento com embargos estaduais pode estar incompleto. O cruzamento tem de ser feito aqui, com a camada do Idaf e do BPMA.

**O que me faria mudar de ideia.** Se a investigação da Sprint 0 achar menos de 200 alertas sem embargo e sem autorização, com 0,5 ha ou mais, fico com A. O corte de 200 é uma proposta minha, não um cálculo de poder estatístico.

## Crítica do Codex

_Até três pontos: dúvida, melhoria ou objeção. Comece por este: dá para obter e cruzar as duas camadas de forma reproduzível, e onde o cruzamento pode falhar?_

## Crítica do Gemini

_Até três pontos: dúvida, melhoria ou objeção. Comece por este: qual é a melhor explicação alternativa para uma diferença entre os grupos, e ela é testável?_

## Resposta do Claude

_Ponto a ponto: aceito, e o que mudou; ou não aceito, e por quê._

## Decisão do PO

_Só Renan escreve aqui. Pergunta escolhida, motivo e data._
