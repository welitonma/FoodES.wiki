## Problema?
* Cardápio de lanches

## Modelo de Relacionamentos?
* Produto > ProdutoIngrediente < Ingrediente

## Identidade de Relacionamento?
* Produto: idProduto, Nome, Descricao, Valor
* Ingrediente: idIngrediente, Nome, Quantidade, preco
* ProdutoIngrediente: idProdutoIngrediente, idProduto, idIngrediente

## Cardinalidade?
* Produto: 1 pra 1
* Ingrediente: 1 pra N
* ProdutoIngrediente: 1 pra 1 Produto, 1 pra N Ingrediente

## ETc...