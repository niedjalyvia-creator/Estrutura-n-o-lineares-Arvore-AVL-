🌳 Árvore AVL — Visualizador Didático

Implementação interativa e visual de uma Árvore AVL (Árvore Binária de Busca Auto-Balanceável) desenvolvida para estudo e apresentação acadêmica sobre Estruturas de Dados Não Lineares.

O projeto permite inserir valores manualmente ou rodar demonstrações animadas para observar, em tempo real, o cálculo de altura, o Fator de Balanceamento (FB) e as rotações simples e duplas que mantêm a árvore equilibrada.

✨ Funcionalidades

Inserção Dinâmica: Adicione valores inteiros e acompanhe o posicionamento automático na árvore.

Cálculo em Tempo Real: Cada nó exibe visualmente sua altura (h) e seu Fator de Balanceamento (FB = altura(esq) - altura(dir)).

Auto-Balanceamento Completo: Implementação dos 4 casos clássicos de rotação:

Rotação Simples à Direita (Caso Esquerda-Esquerda)

Rotação Simples à Esquerda (Caso Direita-Direita)

Rotação Dupla à Direita (Caso Esquerda-Direita)

Rotação Dupla à Esquerda (Caso Direita-Esquerda)

Demonstrações Automatizadas: Botões de atalho com animação passo a passo para demonstrar rotações simples (30, 20, 10) e duplas (30, 10, 20).

Registro de Operações (Log): Painel lateral que narra cada inserção, comparação e detecção de desbalanceamento.

Zero Dependências: Desenvolvido inteiramente com HTML5, CSS3 e JavaScript puro (Vanilla JS) e renderização gráfica via SVG.

🚀 Como Executar o Projeto

Como o projeto não utiliza bibliotecas ou frameworks externos, não é necessário instalar nada:

Faça o clone deste repositório ou baixe o arquivo .html:

git clone https://github.com/niedjalyvia-creator/Estrutura-n-o-lineares-Arvore-AVL.git


Abra o arquivo index.html (ou arvore_avl_simples.html) diretamente em qualquer navegador moderno (Chrome, Edge, Firefox, Safari).

🧠 Estrutura do Código

O projeto foi organizado de forma enxuta e didática para facilitar a leitura e explicação da lógica:

class No: Representa cada nó da árvore (valor, ponteiros esq e dir, e altura inicial 1).

class ArvoreAVL: Contém toda a regra de negócio da estrutura de dados:

altura(no) e atualizarAltura(no): Gerenciam a profundidade de cada subárvore.

fatorBalanceamento(no): Verifica se o equilíbrio (-1 <= FB <= 1) foi mantido.

rotacaoDireita(y) e rotacaoEsquerda(x): Realizam a troca de ponteiros para reequilibrar os nós.

_inserirNo(no, valor): Insere recursivamente e dispara as rotações necessárias no retorno da pilha.

Renderização SVG (desenharArvore): Utiliza um percurso Em-Ordem (In-Order) para calcular as coordenadas horizontais (X) e a profundidade para as coordenadas verticais (Y), evitando sobreposição visual entre os nós.

🛠️ Tecnologias Utilizadas

HTML5 (Estrutura e elementos SVG)

CSS3 (Estilização responsiva e layout em Grid/Flexbox)

JavaScript (ES6+) (Lógica de estrutura de dados e manipulação do DOM)

👩‍💻 Autoras

Projeto desenvolvido para a disciplina de Estrutura de Dados por:

Lyvia Niedja

Maria Clara
