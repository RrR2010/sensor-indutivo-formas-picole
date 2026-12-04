# Laboratório de simuladores 3D

Este repositório reúne simuladores didáticos 3D e os artefatos necessários para mantê-los. Cada projeto é autocontido; decisões que devem permanecer consistentes entre simuladores ficam em `docs/`.

## Estrutura

- `projetos/`: um diretório por simulador, contendo aplicação, modelos, referências e ferramentas próprias.
- `docs/`: [arquitetura e fluxo de implementação](docs/arquitetura-base.md), [manual de investigação](docs/manual-de-investigacao.md) e princípios transversais de interface e linguagem visual.
- `templates/`: ponto de partida e checklist para um novo simulador.

## Projetos atuais

- [Sensor indutivo](projetos/sensor-indutivo/README.md): laboratório de regulagem do sensor M18 sobre formas de 90 g.

## Começar um novo simulador

1. Copie `templates/simulador/` para `projetos/<nome-do-simulador>/`.
2. Defina o primeiro ajuste a ensinar e siga o [fluxo mínimo de implementação](docs/arquitetura-base.md#fluxo-mínimo-do-agente-implementador), do protótipo à validação.
3. Aplique os princípios de `docs/principios-de-simulacao.md` e os tokens de `docs/linguagem-visual.md`.
4. Mantenha modelos, referências e ferramentas específicas dentro do próprio projeto.

