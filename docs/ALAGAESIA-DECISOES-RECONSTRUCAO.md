# ELLESMÉRA — registro de decisões da reconstrução ALAGAESIA

**Status:** decisões de direção visual aprovadas pelo usuário  
**Base de trabalho:** branch `alagaesia/ellesmera-rebuild`, criada a partir de `main` (V30)  
**Legado:** a branch `main` e a V30 não foram alteradas.

## 1. Decisões aprovadas

| Tema | Decisão aprovada | Consequência visual/técnica |
|---|---|---|
| Altura das árvores | **Mais de 90 m** | Pinheiros principais devem ultrapassar 90 m; manter troncos longos e copas altas. |
| Estrutura da floresta | **Copas altas e densas, com troncos visíveis** | Densidade concentrada no alto; manter leitura dos troncos, profundidade e visibilidade entre eles. Não fechar a floresta num teto verde contínuo. |
| Atmosfera | **Dia, luz dourada e sombras profundas** | Luz diurna dourada, feixes finos entre copas e sombras longas/profundas no sub-bosque. Evitar aparência de entardecer ou noite. |

## 2. Compatibilidade com o documento técnico V2

O documento V2 estabelece:
- escala de objetos 1:1;
- pinheiros com mais de 61 m [LIVRO];
- altura de projeto de 65–90 m [INTERPRETAÇÃO];
- circunferência do tronco de aproximadamente 21 m e diâmetro derivado de aproximadamente 6,7 m;
- copas altas, agulhas escuras e densas, troncos visíveis, raízes superficiais e ampla visibilidade entre troncos;
- luz diurna com feixes dourados e áreas de sombra;
- geração procedural e Three.js como única dependência externa.

A decisão agora aprovada de **mais de 90 m** substitui a faixa interpretativa de 65–90 m para os pinheiros principais. Ela não contradiz o dado literário de mais de 61 m. A alteração é registrada como decisão de projeto aprovada, sem alterar a circunferência/diâmetro de tronco do V2. A altura exata acima de 90 m será parametrizada e documentada na implementação; não será tratada como uma medida literal do livro.

A preferência por copas densas deve ser conciliada com a regra do V2 de visibilidade ampla entre troncos: densidade vertical no alto, não bloqueio visual generalizado no nível do jogador.

A luz dourada de dia está alinhada à descrição literária do V2 de feixes finos dourados e luz mosqueada contra o fundo verde-escuro.

## 3. Restrições que continuam obrigatórias

- Ellesméra é uma floresta habitada; arquitetura nasce de árvores, raízes e galhos.
- Não usar paredes retas, tijolos, castelos, torres, portões ou linguagem medieval genérica.
- Não usar voxel/Minecraft nem formas geométricas simplificadas como acabamento final.
- Preservar a origem na Árvore dos Cavaleiros e as relações espaciais do mapa V2.
- Não inventar fatos do livro: marcar claramente [LIVRO], [DERIVADO] e [INTERPRETAÇÃO].
- Manter escala 1:1 dos objetos e declarar qualquer compressão de distâncias.
- Usar geometria, materiais e texturas procedurais; Three.js 0.160.0 é a base técnica existente. Não adicionar bibliotecas ou assets externos sem aprovação específica de compatibilidade e licença.
- Manter a experiência em primeira pessoa e prever controles para desktop e mobile.
- Validar colisões, navegação e desempenho; não declarar validação visual antes de testar no navegador.

## 4. Auditoria inicial da V30

A V30 permanece intacta e serve apenas como referência técnica:
- alturas atuais encontradas no gerador de pinheiros: aproximadamente 225–270 m para árvores adultas, muito acima da faixa anterior e sem registro explícito de justificativa;
- raio de base do tronco gera diâmetro substancialmente maior que os aproximadamente 6,7 m previstos no V2;
- Gilderien não está cadastrado na lista de pontos de navegação, embora conste no mapa V2;
- o penhasco aparece em mais de um módulo, exigindo uma única fonte de geometria;
- iluminação solar acompanha o jogador, em vez de manter direção fixa no mundo;
- renderer limita pixel ratio a 0,84 e desativa sombras;
- a navegação identificada é centrada em teclado/mouse; os controles touch precisam ser contemplados na nova base.

Esses itens são diagnóstico da versão existente, não decisões para reproduzir seus defeitos.

## 5. Sequência de trabalho

1. Criar uma primeira cena independente em um único HTML, sem substituir os arquivos da V30.
2. Implementar e validar geografia, terreno, pinheiros e atmosfera como base visual.
3. Revisar o resultado em navegador e em desktop/mobile antes de modularizar.
4. Só então dividir em módulos, preservando uma lista de verificação e um registro de proveniência para cada fase.
5. Não avançar para residências e locais especiais sem concluir a validação da base ambiental.

## 6. Pendências de validação

- Definir e registrar a altura procedural exata escolhida acima de 90 m.
- Confirmar proporção visual entre altura, diâmetro do tronco e largura das copas.
- Conferir se a floresta permanece navegável e com visibilidade ampla entre troncos.
- Medir desempenho em desktop e celular.
- Fazer inspeção visual real no navegador; validação sintática isolada não é aceite visual.
