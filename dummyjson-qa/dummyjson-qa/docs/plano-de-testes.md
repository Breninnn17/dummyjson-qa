# Plano de testes

## Escopo
https://dummyjson.com/docs — catálogo de produtos, consultas, paginação, ordenação e operações simuladas.

## Abordagem
Validar status, campos e relações entre respostas. Operações de escrita são simuladas; não exigir persistência real. Expectativas HTTP ainda não verificadas.

## Critérios
Registrar resultado observado e evidência por cenário; investigar divergências antes de classificar.

## Execução
Importe `postman/collection.json` no Postman e execute em ordem. Opcional: `npx --yes newman run postman/collection.json`.
