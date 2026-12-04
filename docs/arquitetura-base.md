# Arquitetura base dos simuladores de treinamento

**Proposta v0.2 para discussão.** O simulador deve ensinar o operador a explicar por que uma regulagem funciona ou falha: identificar o ponto de ajuste, prever seu efeito, observar o mecanismo e confirmar a interpretação em outra condição. Esta arquitetura complementa os [princípios de simulação](./principios-de-simulacao.md) e a [linguagem visual](./linguagem-visual.md).

## Fronteiras da base

| Camada | Responsabilidade | O que varia |
| --- | --- | --- |
| Domínio | Estado, parâmetros com unidades, avanço do ciclo, eventos e evidências calculadas. Testável sem interface nem 3D. | Física, lógica e limites de cada equipamento. |
| Cena 3D | Apresentar o estado; mapear peças a IDs semânticos; controlar câmera, materiais e sobreposições. | Geometria, vistas úteis e representações dos fenômenos. |
| Conteúdo didático | Definir cenários, perguntas, critérios, explicações e roteiro de apresentação. | Objetivos, casos, referências e textos. |
| Base reutilizável | Cabeçalho, controles, ajuda, estados de interface, navegação, executor do roteiro e empacotamento offline. | Identidade configurável e recursos habilitados por projeto. |

A interface envia comandos ao domínio; a cena e os indicadores leem o resultado. A malha não determina uma colisão apenas por parecer sobreposta, nem uma animação pode disparar um evento físico por conta própria. Se a geometria participar do cálculo, suas dimensões e critérios de contato pertencem ao contrato do domínio. O domínio não depende da taxa de quadros: movimento e eventos são calculados no tempo, posição ou fase do processo, com resolução adequada às janelas relevantes.

## Um motor, três modos

- **Explorar:** modificar ajustes, pausar, avançar em passos e comparar resultados. Separar **Recarregar cenário**, que volta à configuração do caso, de **Restaurar nominal**, que volta à condição de referência.
- **Cenários:** partir de um estado definido, propor uma previsão ou diagnóstico e mostrar evidências para confirmação. Preferir feedback que explique a causa depois da tentativa.
- **Apresentar:** ao tocar em **Avançar**, carregar ou retomar o caso indicado, rodar até um evento ou posição do ciclo e pausar para destacar e explicar. **Voltar** e **Repetir** restauram o estado inicial do passo, incluindo as variações previstas. Se o evento não ocorrer no intervalo esperado, interromper com mensagem clara; não esperar indefinidamente nem fabricar o resultado. Ao passar para exploração, criar uma cópia do estado, sem alterar o roteiro.

Um **cenário** define condições de simulação: ID estável, objetivo, estado inicial, ajustes, perfil de variação, evidência esperada e limites do modelo. Um **passo de apresentação** referencia o cenário ou estado inicial, o evento ou posição de pausa, as vistas, o destaque, a velocidade de reprodução e a explicação ou pergunta. O mesmo cenário pode ser usado nos três modos.

## Direção visual

- **Situar → mostrar → congelar → explicar.** Localize o ponto na máquina, estabilize a vista antes do evento, pause no instante relevante e mantenha a evidência e o texto até o avanço manual. Em comparações, preserve ângulo, escala e referência. Para trocar de lado, prefira um corte rotulado a uma órbita longa; anime a transição só quando ela ajuda a manter a orientação.
- **Controle da câmera.** Em Explorar, a vista é do usuário. Em Apresentar, o roteiro propõe vistas predefinidas. Uma inspeção manual não dispara um retorno automático: ofereça **Voltar à vista do passo**. O roteiro referencia vistas e peças por IDs estáveis; coordenadas, enquadramento e materiais ficam na cena.
- **Destaques.** Comece com um contorno e um rótulo persistentes. Se precisar chamar a atenção para a entrada de um evento, use um pulso suave único seguido de destaque estático. Evite piscar continuamente. Use sobreposição reversível ou atenue o entorno para orientar o olhar; reserve mudanças de material que carregam significado para estados com legenda. Rotule cortes, transparências e contornos de peças ocultas como visualizações didáticas. Com movimento reduzido, use corte direto e destaque estático.
- **Vista auxiliar (PIP).** Use quando enxergar dois ângulos no mesmo instante for parte da explicação. Mantenha uma vista auxiliar rotulada, sincronizada com a mesma simulação e o mesmo instante de pausa; não crie um segundo ciclo. Ofereça ampliar/fechar e, se a janela encobrir a evidência no tablet ou pesar no desempenho, permita alternar vistas. Se basta mostrar a ordem dos eventos, prefira uma régua de ciclo.
- **Ritmo.** A velocidade da máquina é parâmetro do domínio; a de reprodução só altera o ritmo de exibição. Mostre o ciclo normal e desacelere apenas o trecho relevante (por exemplo, 0,5× ou 0,25×); ofereça pausa e avanço fino. A reprodução mais lenta não pode mudar a ordem nem o resultado dos eventos.

## Interface para tablet e identidade de cena

- **Cabeçalho:** logo fornecida e embutida no build offline, nome, modo atual e ajuda. Botões com papéis consistentes; ações essenciais têm rótulo. Usar fonte legível e números tabulares em indicadores que mudam durante o ciclo.
- **Layout:** cena prioritária; ajustes em painel lateral recolhível em paisagem ou painel inferior expansível em retrato. Manter pausa, estado e avanço acessíveis. Ajuda breve abre por toque; diálogo fica para explicações longas. Usar 44 × 44 px como alvo interno de toque e oferecer alternativas a arraste, pinça e hover.
- **Cena:** fundo neutro e ambiente de reflexos separados; iluminação consistente; começar com aço, metal pintado, plástico fosco, borracha e materiais de proteção transparentes quando necessários. Aparência padrão não substitui a aparência relevante do equipamento.
- **Fenômenos invisíveis:** usar camadas ativáveis, com legenda e rótulos próximos ao alvo. Exemplos: linha do tempo para sincronismo, setas para movimento ou fluxo, diagrama de estado para sinais, corte para revelar o interior. Distinguir valor medido, estimado e representação conceitual; não fazer a cor ou a animação carregar sozinha a explicação.
- **Desempenho e acesso:** reduzir sombras e efeitos antes de sacrificar a leitura da cena. Respeitar movimento reduzido, testar os controles por toque e abrir o build offline no tablet de destino.

## Fluxo mínimo do agente implementador

Use o fluxo por fatias: **um ajuste, um ciclo nominal e uma comparação útil** já permitem investigar antes de ampliar o escopo. As etapas são iterativas. Se descobrir um fenômeno que depende de uma dimensão ou relação ainda desconhecida, volte ao protótipo ou à referência; não compense a lacuna com efeitos visuais.

| Etapa | Ação do agente | Resultado para seguir |
| --- | --- | --- |
| 1. Enquadrar | Identifique a decisão do operador, o ciclo nominal e as fontes disponíveis. Liste as dúvidas que mudariam o modelo. | Uma pergunta didática e um primeiro recorte no README do projeto. |
| 2. Prototipar | Modele só as peças e os movimentos necessários, usando geometria provisória se preciso. Confira unidade, origem, eixos e movimento relativo. Para montagens ambíguas, faça a [revisão por rascunho](./manual-de-investigacao.md#revisão-por-rascunho-durante-a-modelagem) antes de consolidar as partes afetadas. | Uma vista ou ciclo simples que permita discutir o ajuste, com os encaixes e movimentos críticos confirmados ou marcados como provisórios. |
| 3. Investigar e refinar | Use o [manual](./manual-de-investigacao.md) para identificar a cadeia causal, a condição nominal, a variação e a exceção. Refine a geometria só onde ela altera o resultado ou a leitura. Proponha incrementos sem incorporá-los automaticamente. | Contrato com fontes, hipóteses, revisão dos ativos usados e evidências esperadas. |
| 4. Simular e comparar | Modele o comportamento fora da renderização. Reproduza nominal e desvio com a mesma sequência de variação; inclua limite ou recuperação quando relevantes. | Casos executáveis com condição inicial, eventos esperados e comparação reproduzível. |
| 5. Apresentar | Faça um roteiro curto a partir dos mesmos casos. Escolha vista, evento de pausa e pista visual; adicione PIP só se a leitura simultânea fizer diferença. | Um passo repetível que mostra a evidência sem depender só de cor, de animação ou do texto com a resposta. |
| 6. Validar e entregar | Confira modelo e casos contra as fontes, teste toque e o HTML offline no dispositivo alvo e observe se alguém explica o ajuste numa variação nova. | Registro do que foi verificado, com qual versão e o que ainda é aproximação ou não foi testado. |

## Onde guardar cada resultado

Mantenha as quatro pastas existentes. Acrescente documentação e subpastas à medida que surgirem artefatos reais; não reorganize projetos em curso só para adotar os nomes abaixo.

| Local no projeto | Conteúdo |
| --- | --- |
| `README.md` | Entrada do implementador: objetivo, estado atual, modelo em uso, como rodar e links para os registros. |
| `referencias/` | Originais preservados: CAD, fotos, vídeos, medições e documentação, com origem e data quando conhecidas. Guarde rascunhos de alinhamento em `referencias/rascunhos/` quando forem úteis para reproduzir uma decisão; identifique a autoria e se são esquemáticos ou confirmados. |
| `modelos/` | Protótipos, fontes editáveis, exportações e prévias. Documente escala, eixos, peças móveis e o script da revisão ativa; se houver várias revisões, indique explicitamente qual entra no simulador. |
| `ferramentas/` | Scripts reproduzíveis de geração, conversão e verificação de ativos. |
| `simulador/` | Código, cenários e roteiros executáveis, testes, build e instruções de uso. Separe domínio, cena e conteúdo em módulos antes de criar uma hierarquia adicional. |
| `docs/` do projeto, quando necessário | Levantamento, decisões, limites e evidências de validação. Podem começar juntos em `docs/contrato-e-validacao.md`; em projetos pequenos, use seções no README. |

Conecte **fonte → hipótese ou parâmetro → caso → evidência de validação** por links ou IDs estáveis. Mantenha parâmetros e passos executáveis no simulador como fonte de verdade; na documentação, explique por que existem e aponte para eles em vez de manter uma segunda cópia. Evidência que um script produz deve trazer o comando e a revisão de entrada para poder ser refeita.

## O que compartilhar primeiro

Quando houver mais de uma causa para o mesmo sintoma, separe a **condição interna** do **sintoma** e das **evidências que cada inspeção revela**. Em Cenários, mostre ao aprendiz apenas o que seria observável ou o que ele escolheu inspecionar; em Apresentar, o roteiro pode revelar a condição interna e explicar a causalidade. Não é necessário criar um módulo de manutenção separado: esse contrato pode começar nos dados dos cenários de diagnóstico.

Padronizar primeiro os contratos e a linguagem; extrair componentes comuns quando o segundo projeto confirmar a necessidade. Entregar junto de cada projeto o [levantamento do fenômeno](./manual-de-investigacao.md) e casos reproduzíveis. Validar em dois níveis: o mesmo caso deve produzir a mesma sequência de eventos relevantes, e o operador deve conseguir prever e explicar o efeito de um ajuste numa variação que ainda não viu.
