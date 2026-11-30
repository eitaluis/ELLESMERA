# ELLESMÉRA — status da reconstrução ALAGAESIA

## Estado atual

- [x] Decisões de direção visual aprovadas: árvores acima de 90 m; copas altas e densas com troncos visíveis; dia com luz dourada e sombras profundas.
- [x] Registro de decisões criado em `docs/ALAGAESIA-DECISOES-RECONSTRUCAO.md`.
- [x] Branch de reconstrução criada a partir da V30: `alagaesia/ellesmera-rebuild`.
- [x] Primeiro protótipo independente em `index.html` (HTML único, Three.js 0.160.0, sem assets ou bibliotecas externas adicionais).
- [x] Correção de capacidade das malhas instanciadas para comportar a distribuição procedural prevista.
- [x] Otimização mobile: menor densidade de árvores, menos raízes por árvore e geometria de menor detalhe.
- [x] Controles touch identificados na interface mobile.
- [x] Prévia HTML servida pela branch `preview-ellesmera-mobile` via raw.githack para revisão no celular.
- [ ] Validação sintática automatizada no navegador/CI.
- [ ] Inspeção visual real em desktop.
- [ ] Inspeção visual real em celular, incluindo joystick, olhar por toque, pulo e corrida.
- [ ] Conferência de desempenho, colisões e visibilidade entre troncos.
- [ ] Aprovação visual da base ambiental antes da modularização.

## O que o protótipo já contém

- Terreno procedural de relevo suave.
- Pinheiros instanciados com alturas entre 96 e 118 m, tronco principal com diâmetro de referência de 6,7 m e base alargada.
- Copas em camadas, concentradas no alto dos troncos.
- Raízes superficiais instanciadas.
- Luz diurna dourada, sombras direcionais no desktop e névoa atmosférica.
- Caminho orgânico em direção ao arco e a Gilderien; feixe de luz discreto no ponto de Gilderien.
- Navegação em primeira pessoa para teclado/mouse e controles touch básicos.

## Limites conhecidos desta entrega

- É um protótipo ambiental, não a cidade completa.
- O arco e o feixe de Gilderien são marcadores de localização, ainda não construções finais.
- Ainda não estão presentes Salão do Trono, residências, Menoa, Tialdarí, Forja, Crags, cabana de Oromis, fauna ou interiores.
- As raízes e copas ainda precisam de refinamento visual após inspeção renderizada.
- A validação visual e a medição de FPS não foram realizadas nesta etapa; não considerar o protótipo aprovado para modularização até essa verificação.

## Link de prévia para revisão mobile

A prévia de desenvolvimento está em: https://raw.githack.com/eitaluis/ELLESMERA/preview-ellesmera-mobile/index.html

O serviço raw.githack é um espelho de desenvolvimento de terceiros, não o GitHub Pages oficial. Ao abrir HTML, pode apresentar uma tela de confirmação antes de renderizar. A prévia acompanha a branch `preview-ellesmera-mobile`; atualizações futuras do protótipo devem ser feitas nela para atualizar o link.

## Próximo portão de aprovação

O próximo passo é abrir a versão de teste em navegador e revisar a leitura da floresta: proporção tronco/copa, densidade, luz, profundidade, navegação e desempenho. Só depois dessa revisão a base ambiental será modularizada e as fases de entrada/núcleo e arquitetura serão iniciadas.
