# DummyJSON | API Testing

Contratos inconsistentes e respostas incorretas podem comprometer consumidores de uma API.

## Objetivo e escopo
https://dummyjson.com/docs — catálogo de produtos, consultas, paginação, ordenação e operações simuladas.

## Estratégia e decisões
Validar status, campos e relações entre respostas. Operações de escrita são simuladas; não exigir persistência real. Expectativas HTTP ainda não verificadas.

## Cobertura
9 cenários planejados. Consulte os [cenários](docs/cenarios.md) e o [plano](docs/plano-de-testes.md).

## Como executar
Importe `postman/collection.json` no Postman e execute em ordem. Opcional: `npx --yes newman run postman/collection.json`.

## Resultados e limitações
Nenhuma execução funcional confirmada. Não há taxa de aprovação nem defeitos confirmados. Os exemplos e expectativas precisam ser validados no ambiente correspondente.

## Bugs encontrados
[Modelo de registro](docs/registro-de-bugs.md). Não confundir dados negativos ou falhas intencionais com defeitos descobertos.

## Autor
Breno Neves — Analista de Qualidade de Software (QA)
