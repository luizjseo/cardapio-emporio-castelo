# Cardápio digital · Empório Castelo

Site do cardápio: https://luizjseo.github.io/cardapio-emporio-castelo/

## Como mudar produtos e preços

Tudo fica na lista `CARDAPIO`, dentro do arquivo `index.html` (procure por `const CARDAPIO`).

- Preço usa ponto: `preco:39.9` aparece como R$ 39,90.
- Itens vendidos por quilo têm `kg:true`.
- Para tirar um item, apague a linha dele. Para adicionar, copie uma linha parecida e mude nome, descrição e preço.

Depois de salvar a mudança no GitHub, o site se atualiza sozinho em cerca de 1 minuto.

## Arquivos

- `index.html`: o cardápio atual (versão 2, só com o que está disponível) e pedido pelo WhatsApp
- `cardapio-completo.html`: a versão 1, com pizzas, carnes, chopp e adega, guardada para o futuro
- `img/`: logo e fotos
