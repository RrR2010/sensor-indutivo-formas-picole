# Nome do simulador

## Propósito

Que decisão, regulagem ou fenômeno este simulador ajuda a compreender?

**Primeiro recorte:** qual ajuste, ciclo nominal e comparação serão demonstrados?

**Estado atual:** qual revisão do modelo está ativa, qual etapa está em curso e qual é a próxima dúvida a investigar?

Siga o [fluxo mínimo da arquitetura](../../docs/arquitetura-base.md#fluxo-mínimo-do-agente-implementador) e o [manual de investigação](../../docs/manual-de-investigacao.md). Os caminhos funcionam tanto no template quanto quando ele é copiado para um projeto.

## Estrutura recomendada

- `simulador/`: aplicação executável, testes e build.
- `modelos/`: fontes editáveis, arquivos de intercâmbio e prévias.
- `referencias/`: CAD, fotos, fichas técnicas e outras fontes preservadas.
- `ferramentas/`: scripts de preparação e geração de ativos.
- `docs/` (opcional): contrato, decisões e validação quando não couberem neste README.

Crie apenas os diretórios necessários, mas mantenha os artefatos específicos dentro deste projeto.

## Contrato do modelo

- Entradas e unidades:
- Saídas observáveis:
- Hipóteses e aproximações:
- Fenômenos não simulados:
- Fonte dos parâmetros:
- Modelo em uso e como reproduzir a exportação:

## Cenários mínimos

1. Estado nominal.
2. Limite operacional relevante.
3. Falha ou condição insegura.
4. Recuperação demonstrável.

## Critérios de entrega

- [ ] O cenário padrão explica o objetivo sem configuração prévia.
- [ ] Controles têm unidade, ajuda contextual e reset previsível.
- [ ] Estados não dependem apenas de cor.
- [ ] O mesmo cenário é determinístico.
- [ ] Cálculo de domínio possui testes independentes da renderização.
- [ ] Limites e aproximações estão documentados.
- [ ] Uso com mouse, teclado e toque foi considerado.
- [ ] Build e execução estão documentados e reproduzíveis.
- [ ] A comparação nominal/desvio usa as mesmas variações quando o objetivo é isolar o ajuste.
- [ ] Um passo de apresentação, quando incluído, pausa na evidência e pode ser repetido. O PIP, se usado, mostra o mesmo instante e tem alternativa de vista.
- [ ] A validação registra versão, fonte, como reproduzir, resultado e o que ainda não foi verificado (incluindo tablet físico, se aplicável).

