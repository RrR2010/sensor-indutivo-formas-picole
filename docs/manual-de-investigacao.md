# Manual de investigação para implementar um simulador

O objetivo do levantamento é explicar um ajuste de forma verificável, inclusive quando o erro só aparece em alguns ciclos. Use este roteiro antes de escolher os cenários ou decidir o que modelar em 3D.

## 1. Defina a decisão do operador

- [ ] Que peça ele ajusta? Em que direção, com qual referência física e unidade?
- [ ] O que ele precisa observar para distinguir ajuste correto, ajuste fora da faixa e outro defeito com sintoma parecido?
- [ ] Escreva o objetivo como ação verificável: “Dado este sintoma, o operador identifica o ajuste relevante, prevê o efeito da mudança e confirma sua hipótese.”

## 2. Siga a cadeia causal

- [ ] Reconstrua um ciclo nominal: o que inicia o ciclo, quais movimentos e sinais ocorrem, em que ordem e qual evento encerra o ciclo?
- [ ] Para cada ajuste, registre: **mudança → efeito intermediário → consequência → evidência**. Procure atrasos, folgas, histerese, contatos, vibração e condições de montagem quando forem relevantes.
- [ ] Consulte, quando disponíveis, vídeo do ciclo, CAD, medições, registros de sinais ou relatos de operação. Classifique cada vínculo como **observado/medido**, **informado**, **hipótese** ou **fora do escopo**. Anote fonte, unidade, faixa conhecida e o que validaria a hipótese. Não transforme uma hipótese em tolerância de máquina.
- [ ] Escolha a representação mais simples que explique a decisão: câmera lenta, corte, transparência, trilha de eventos, leitura linear ou 3D. Indique na interface o que é esquemático.

### Revisão por rascunho durante a modelagem

Sempre procure ambiguidades antes de detalhar uma montagem complexa. Uma foto pode ocultar uma peça; uma perspectiva pode fazer dois componentes parecerem alinhados ou encaixados sem estarem. Examine especialmente peças internas ou pequenas, interfaces de encaixe, proporções sem escala, orientação esquerda/direita, pivôs e posições extremas de movimento.

1. **Mostre sua leitura primeiro.** Faça um esquema simples com figuras coloridas e rótulos. Marque frente e sentido do movimento, indique o que é fixo ou móvel e use setas para trajetória ou rotação. Identifique dimensões inferidas e use «sem escala» quando apropriado.
2. **Faça uma pergunta verificável.** Peça a menor evidência que resolva a dúvida: um rascunho anotado, uma foto por outro lado, um corte, uma medida de referência ou as posições inicial e final. Por exemplo: “A guia abraça o arrastador ou fica apenas atrás dele? Um rascunho visto de cima com a seta do avanço resolve.” Forma geométrica simples serve; não é necessário um desenho técnico.
3. **Confirme o que muda o modelo.** Se a resposta muda encaixe, trajeto, contato ou o efeito de uma regulagem, mantenha essa parte como provisória até conferir. Avance nas partes independentes. Se a dúvida for apenas estética e reversível, siga com uma hipótese explícita.

Registre a pergunta, a vista usada, o que foi confirmado e o que segue em aberto. Um esquema útil para decisões futuras pode ficar junto das referências, identificado como interpretação do agente ou rascunho fornecido pelo usuário. Não extraia cotas de um desenho esquemático nem use confirmação de posição como confirmação de dimensão.

## 3. Separe ajuste, variação e exceção

| Tipo | Pergunta | Como representar |
| --- | --- | --- |
| Ajuste controlável | O que o operador consegue corrigir? | Parâmetro explícito que pode permanecer igual entre ciclos. |
| Variação natural | O que muda mesmo sem o operador mexer? | Valor por peça, condição por lote ou perturbação ao longo do ciclo, conforme a evidência. |
| Exceção | O que foge da rotina, mas vale aprender a reconhecer? | Caso próprio ou evento programado, como um encaixe incorreto. |

- [ ] Comece com uma sequência explícita de valores ou eventos. Se precisar gerar um conjunto maior, use uma semente registrada e a ordem de geração fixa. O mesmo estado inicial, comandos e perfil de variação devem reproduzir os mesmos eventos de interesse, inclusive após pausa ou repetição. Não use a taxa de quadros ou o relógio real como fonte de variação.
- [ ] Varie primeiro um fator por vez, nos dois sentidos quando fizer sentido; depois combine somente fatores que podem interagir. Registre unidade, referência de sinal e momento de aplicação. Não trate peças de um mesmo lote como independentes se há evidência de uma variação comum.
- [ ] Não converta uma sequência didática em estimativa de frequência de falha. Sem dados, use valores identificados como ilustrativos ou condições qualitativas.

## 4. Monte e valide os casos

- [ ] **Nominal:** mostre o ciclo completo e as referências do ajuste correto.
- [ ] **Limite:** compare dois casos próximos, um de cada lado da transição, se houver evidência para localizá-la. Se não houver, trate a transição como qualitativa.
- [ ] **Erro:** isole a regulagem incorreta e mostre a consequência e sua evidência.
- [ ] **Intermitência:** mantenha o ajuste e mude uma condição relevante entre ciclos; mostre por que o sintoma aparece em alguns e não em outros.
- [ ] **Recuperação:** reaplique a mesma sequência após a correção para que a comparação isole o efeito do ajuste.
- [ ] Descreva em cada caso o estado inicial, a sequência de variação, os eventos esperados e um critério verificável. Compare com evidência do equipamento ou revise com quem conhece o processo. Se o modelo só representa o mecanismo em termos qualitativos, não apresente o resultado como diagnóstico validado da máquina.

## 5. Explore o equipamento com a lente da manutenção autônoma

O [JIPM descreve a manutenção autônoma](https://jipmglobal.com/wp-content/uploads/2022/11/Official-Version-2023_EN.pdf#page=5) como uma progressão que inclui limpeza e inspeção, investigação de fontes de contaminação e pontos de difícil acesso, criação de padrões e inspeções. Use essa lente para ampliar o briefing, sem tentar reproduzir todo o programa de TPM no simulador. As perguntas abaixo são uma adaptação para autoria, não uma classificação oficial do JIPM.

| Gatilho | Pergunta ao explorar o equipamento |
| --- | --- |
| Condição de referência | Como se reconhece uma condição boa: marca, folga, trajetória, sinal ou sequência? Essa referência é visível de onde o operador trabalha? |
| Regulagem e troca de formato | O ajuste é de posição, folga, sincronismo, velocidade, força/pressão ou receita? O que muda após troca de produto ou montagem? É fácil confundir dois ajustes? |
| Condições básicas e deterioração | Sujeira, fixação frouxa, desgaste, folga, lubrificação inadequada ou vazamento poderiam alterar o mecanismo? Que indício apareceria antes da parada? Investigue apenas o que se aplica ao equipamento. |
| Inspeção e acesso | O que fica escondido pelo movimento, pela carenagem ou pelo ângulo de observação? Que vista, corte ou registro de sinais ajudaria a inspecionar sem transformar uma vista virtual em orientação para remover uma proteção real? |
| Diagnóstico diferencial | Que duas causas plausíveis produziriam o mesmo sintoma? Que observação separa uma da outra? É possível que um ajuste mascare o defeito sem corrigi-lo? |
| Limite de atuação | O que o operador pode inspecionar ou ajustar segundo o procedimento local? Quando a resposta correta é registrar, parar conforme o procedimento ou chamar manutenção? |

**Saída do agente implementador:** após ler o briefing e as referências, proponha até três incrementos que ensinem decisões diferentes. Para cada um, indique **o que o operador aprenderia**, **a pista observável**, **a evidência disponível ou a verificação necessária** e **a forma mais simples de demonstrar**. Recomende um para o próximo recorte e deixe as demais ideias como candidatas. Use o valor didático e a sustentação técnica para priorizar, não a quantidade de defeitos que poderiam ser simulados. Uma hipótese não validada pode ser discutida sem virar comportamento do equipamento no simulador.

## Exemplo de investigação: dispenser embaladora

**Relato operacional:** sensor do arrastador fora de posição, picolé dispensado fora do tempo e enrosco em alguns ciclos. **Cadeia a verificar:** posição do sensor → fase do sinal → fase da liberação → encontro do picolé com o arrastador. A ordem relativa pode ser mostrada numa régua de ciclo, marcando sinal, liberação e zona de passagem no 3D. Levante a relação entre o sinal e a liberação antes de parametrizar atrasos ou limites.

Para investigar a intermitência, mantenha o sensor deslocado e repita uma sequência conhecida de peças. Comprimento do picolé, vibração e encaixe são **candidatos**, não causas confirmadas: inclua cada um só se houver motivo para acreditar que muda a janela de passagem. Compare a mesma sequência com o sensor corrigido. A pergunta didática é: **“Por que completar um ciclo sem enroscar não basta para concluir que o sensor está bem posicionado?”**
