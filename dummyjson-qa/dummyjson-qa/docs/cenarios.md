# Cenários BDD

## CT001 — Listagem
- Dado o catálogo
- Quando consultar produtos
- Então retornar lista e metadados

## CT002 — Consulta
- Dado um ID da listagem
- Quando consultar o produto
- Então retornar o mesmo ID

## CT003 — Inexistente
- Dado um ID inexistente
- Quando consultar o produto
- Então retornar 404

## CT004 — Paginação
- Dado o catálogo
- Quando limitar a cinco e pular cinco
- Então retornar cinco itens e skip 5

## CT005 — Busca
- Dado o termo phone
- Quando buscar produtos
- Então retornar uma lista

## CT006 — Ordenação
- Dado o catálogo
- Quando ordenar por preço crescente
- Então preços em ordem crescente

## CT007 — Criação simulada
- Dado um título fictício
- Quando enviar POST
- Então retornar o título e ID

## CT008 — Atualização simulada
- Dado um produto existente
- Quando enviar PATCH
- Então retornar o título alterado

## CT009 — Exclusão simulada
- Dado um produto existente
- Quando enviar DELETE
- Então retornar indicação de exclusão
