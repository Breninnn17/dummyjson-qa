
# DummyJSON - Quality Assurance | API Testing

Projeto de garantia de qualidade de uma API REST, abrangendo estratégia de testes, validação de contratos, operações CRUD, consistência de dados, testes positivos e negativos e automação de requisições.

Contratos inconsistentes, respostas incorretas e alterações inesperadas na estrutura dos dados podem comprometer aplicações consumidoras de uma API, causando falhas de integração e inconsistências nas informações apresentadas ao usuário.

O projeto propõe uma estratégia de testes que considera não apenas os códigos de resposta HTTP, mas também o conteúdo, a estrutura e a consistência das informações retornadas pelo serviço.

## Objetivo do projeto

Avaliar o comportamento de uma API REST, verificando se as operações disponibilizadas apresentam respostas compatíveis com os contratos e comportamentos esperados.

O projeto busca demonstrar competências em:

- Planejamento e estratégia de testes de API;
- Validação de contratos;
- Testes de serviços REST;
- Validação de métodos HTTP;
- Validação de códigos de resposta;
- Testes positivos e negativos;
- Operações CRUD;
- Validação de estrutura JSON;
- Consistência e integridade de dados;
- Validação de paginação;
- Validação de ordenação;
- Validação de mecanismos de busca;
- Reutilização de informações entre requisições;
- Automação de testes de API;
- Prevenção de regressões;
- Documentação de defeitos.

## Sistema testado

**DummyJSON - REST API**

https://dummyjson.com/

Documentação oficial:

https://dummyjson.com/docs

Plataforma que disponibiliza uma API REST com dados fictícios, permitindo simular operações relacionadas a produtos, usuários, carrinhos e outros recursos.

Neste projeto, o escopo está direcionado ao recurso de produtos, considerando operações de consulta, criação, atualização, exclusão, busca, paginação e ordenação.

As operações de escrita são simuladas pela plataforma e não representam alterações persistentes em um banco de dados real.

## Escopo dos testes

| Funcionalidade | Objetivo da validação |
|---|---|
| Listagem de produtos | Verificar a estrutura e o conteúdo dos registros retornados |
| Consulta individual | Validar a recuperação de um produto existente |
| Consulta inexistente | Verificar o tratamento de recursos não encontrados |
| Paginação | Validar a quantidade e o deslocamento dos registros |
| Busca | Verificar a relevância dos resultados retornados |
| Ordenação | Validar a sequência dos produtos por preço |
| Criação | Verificar a resposta da operação de inclusão |
| Atualização | Validar as informações retornadas após uma alteração simulada |
| Exclusão | Verificar a resposta da operação de remoção simulada |

Não fazem parte do escopo:

- Testes de carga e estresse;
- Testes de segurança e vulnerabilidades;
- Testes de autenticação e autorização;
- Validação direta de banco de dados;
- Persistência real das operações de escrita;
- Automação de interfaces Web;
- Validação de todos os recursos disponibilizados pela API.

O escopo foi delimitado para permitir uma análise direcionada das operações relacionadas ao catálogo de produtos.

## Estratégia de testes

A estratégia foi elaborada considerando os contratos esperados, os métodos HTTP utilizados e os possíveis impactos de respostas inconsistentes para aplicações consumidoras.

As abordagens contempladas incluem:

- Testes funcionais de API;
- Testes positivos;
- Testes negativos;
- Validação de contratos;
- Validação de estrutura JSON;
- Validação de códigos HTTP;
- Validação de consistência de dados;
- Validação de parâmetros de consulta;
- Testes de operações CRUD;
- Validação de paginação;
- Validação de ordenação;
- Testes de regressão.

Os cenários foram documentados utilizando BDD (Behavior Driven Development), seguindo a estrutura Dado, Quando e Então.

### Critérios para seleção dos cenários

A seleção considera:

- Relevância das operações disponibilizadas;
- Possibilidade de inconsistência nas respostas;
- Impacto de alterações nos contratos;
- Comportamento diante de recursos inexistentes;
- Consistência entre diferentes requisições;
- Potencial de regressão;
- Viabilidade da automação.

A estratégia não busca simplesmente aumentar a quantidade de requisições, mas selecionar verificações capazes de identificar comportamentos relevantes para a qualidade da API.

## Validação de contratos

Uma API pode retornar um código HTTP de sucesso e ainda apresentar problemas relacionados ao conteúdo da resposta.

Por esse motivo, a estratégia considera diferentes dimensões de validação.

| Dimensão | Objetivo |
|---|---|
| Status HTTP | Verificar o resultado da operação |
| Estrutura JSON | Verificar a organização das informações |
| Campos obrigatórios | Identificar informações ausentes |
| Tipos de dados | Verificar a compatibilidade dos valores retornados |
| Conteúdo | Validar informações relevantes para o cenário |
| Consistência | Comparar informações entre diferentes respostas |
| Regras esperadas | Verificar o comportamento funcional da operação |

A validação de contrato é direcionada aos campos e comportamentos relevantes para os cenários selecionados.

Não foi proposta uma validação integral de todos os contratos da plataforma por meio de OpenAPI ou JSON Schema.

### Exemplo ilustrativo

Uma consulta de produto pode retornar uma estrutura semelhante a:

```json
{
  "id": 1,
  "title": "Produto de exemplo",
  "price": 29.99
}
```

Além de verificar o status HTTP, uma estratégia de testes pode considerar:

- Existência do identificador;
- Correspondência com o produto solicitado;
- Presença do título;
- Tipo numérico do preço;
- Consistência com informações retornadas anteriormente.

Exemplo ilustrativo de validação utilizando Postman:

```javascript
pm.test("Status HTTP deve ser 200", function () {
    pm.response.to.have.status(200);
});

const produto = pm.response.json();

pm.test("Produto deve possuir estrutura esperada", function () {
    pm.expect(produto.id).to.be.a("number");
    pm.expect(produto.title).to.be.a("string");
    pm.expect(produto.price).to.be.a("number");
});
```

Os exemplos representam a abordagem de validação e não resultados de execução.

## Métodos HTTP e operações CRUD

O projeto contempla operações relacionadas à criação, consulta, atualização e exclusão de recursos.

| Operação | Método HTTP | Finalidade |
|---|---|---|
| Create | POST | Criar um produto |
| Read | GET | Consultar produtos |
| Update | PATCH | Atualizar informações de um produto |
| Delete | DELETE | Excluir um produto |

Cada operação possui expectativas específicas relacionadas ao comportamento e às informações retornadas.

### Particularidade das operações simuladas

A plataforma DummyJSON simula operações de escrita.

Uma requisição de criação, atualização ou exclusão pode retornar uma resposta compatível com a operação solicitada sem modificar permanentemente os registros disponibilizados pela API.

Por esse motivo, a estratégia não exige persistência real após essas operações.

Exigir que um produto criado permaneça disponível em consultas posteriores poderia gerar uma falha de teste incompatível com o comportamento previsto para o ambiente.

Essa decisão considera as características do sistema antes da definição dos resultados esperados.

## Pontos de atenção e possíveis impactos

Durante o planejamento, foram considerados comportamentos que poderiam comprometer aplicações consumidoras de uma API.

| Possível falha | Impacto potencial |
|---|---|
| Alteração inesperada na estrutura JSON | Falhas de integração |
| Campos obrigatórios ausentes | Informações incompletas |
| Tipos de dados incorretos | Erros de processamento |
| Status HTTP incompatível | Tratamento incorreto das respostas |
| Produto incorreto retornado | Exibição de informações inconsistentes |
| Paginação incorreta | Registros omitidos ou apresentados indevidamente |
| Ordenação incorreta | Dificuldade na organização dos resultados |
| Busca inconsistente | Resultados pouco relevantes |
| Resposta de atualização incorreta | Inconsistência entre dados enviados e retornados |
| Tratamento inadequado de recursos inexistentes | Comportamentos inesperados nas aplicações consumidoras |

Esses pontos representam possibilidades consideradas durante o planejamento, não defeitos confirmados.

Não foi elaborada uma matriz formal de riscos neste projeto.

## Cobertura dos cenários

Foram elaborados nove cenários de testes de API, contemplando consultas, operações simuladas e validações de comportamento.

| ID | Cenário | Método |
|---|---|---|
| CT001 | Listagem de produtos | GET |
| CT002 | Consulta de produto existente | GET |
| CT003 | Consulta de produto inexistente | GET |
| CT004 | Validação de paginação | GET |
| CT005 | Busca de produtos | GET |
| CT006 | Ordenação de produtos por preço | GET |
| CT007 | Criação de produto | POST |
| CT008 | Atualização de produto | PATCH |
| CT009 | Exclusão de produto | DELETE |

### Distribuição da cobertura

| Método HTTP | Cenários |
|---|---:|
| GET | 6 |
| POST | 1 |
| PATCH | 1 |
| DELETE | 1 |
| **Total** | **9** |

A documentação completa dos cenários está disponível em:

[Cenários de testes BDD](docs/cenarios.md)

## Validação de paginação

A paginação é utilizada para limitar a quantidade de registros retornados em uma requisição.

Uma implementação incorreta pode causar inconsistências na apresentação das informações, principalmente em aplicações que trabalham com grandes volumes de dados.

A estratégia considera a validação dos parâmetros de limite e deslocamento.

Exemplo ilustrativo:

```http
GET /products?limit=5&skip=10
```

Entre os comportamentos relevantes estão:

- Respeitar a quantidade solicitada;
- Retornar informações compatíveis com o deslocamento;
- Manter a estrutura esperada da resposta;
- Apresentar informações de paginação consistentes.

O objetivo é verificar o comportamento da consulta, não apenas a disponibilidade do endpoint.

## Validação de busca

A busca permite recuperar produtos relacionados a um determinado termo.

Exemplo ilustrativo:

```http
GET /products/search?q=phone
```

A estratégia considera a análise dos registros retornados e sua compatibilidade com o comportamento esperado da busca.

A relevância deve ser avaliada considerando os critérios de pesquisa disponibilizados pela API, sem presumir que a correspondência ocorre exclusivamente pelo título do produto.

## Validação de ordenação

Uma resposta pode apresentar todos os registros esperados e ainda possuir inconsistências na ordem dos resultados.

A estratégia considera a validação da sequência dos preços retornados.

Exemplo ilustrativo:

```http
GET /products?sortBy=price&order=asc
```

A validação deve considerar todos os elementos da sequência, não apenas o primeiro e o último registro.

Exemplo ilustrativo de verificação:

```javascript
const produtos = pm.response.json().products;

const precos = produtos.map(
    produto => produto.price
);

const ordemEsperada = [...precos].sort(
    (a, b) => a - b
);

pm.test("Produtos ordenados por preço crescente", function () {
    pm.expect(precos).to.deep.equal(ordemEsperada);
});
```

Essa abordagem permite identificar inconsistências nas posições intermediárias da lista.

## Testes positivos e negativos

Os cenários positivos verificam se operações válidas apresentam respostas compatíveis com os comportamentos esperados.

Entre eles estão:

- Consulta de produtos existentes;
- Listagem de registros;
- Busca de produtos;
- Paginação;
- Ordenação;
- Criação simulada;
- Atualização simulada;
- Exclusão simulada.

O cenário negativo contempla a consulta de um recurso inexistente.

A estratégia busca verificar se a API diferencia operações válidas de solicitações que não podem ser atendidas.

A cobertura negativa atual é limitada e não representa uma validação completa de entradas inválidas, campos obrigatórios, autenticação ou regras de segurança.

## Consistência entre requisições

Um dos pontos relevantes em testes de API é verificar se informações relacionadas permanecem consistentes entre diferentes operações.

A collection utiliza informações retornadas pelas requisições como referência para verificações posteriores.

Essa abordagem permite:

- Reduzir dependência de identificadores fixos;
- Reutilizar informações disponibilizadas pela API;
- Comparar dados entre operações;
- Verificar a correspondência dos recursos consultados;
- Reduzir dependências desnecessárias de registros específicos.

A reutilização de informações exige atenção à ordem de execução das requisições.

Por esse motivo, a collection deve ser executada na sequência documentada.

## Estratégia de investigação de falhas

Uma resposta inesperada não representa necessariamente um defeito confirmado na API.

Durante uma investigação, é necessário considerar diferentes possibilidades:

- Erro na construção da requisição;
- Parâmetros incorretos;
- Expectativa de teste incompatível com o contrato;
- Alteração na documentação;
- Instabilidade do ambiente;
- Falha na implementação da automação;
- Defeito real no serviço.

A investigação proposta considera:

1. Identificar a requisição que apresentou comportamento inesperado.
2. Conferir o método, endpoint e parâmetros utilizados.
3. Comparar a resposta com a documentação.
4. Analisar o status HTTP e o conteúdo retornado.
5. Reproduzir a operação.
6. Verificar se outras requisições apresentam comportamento semelhante.
7. Registrar as condições e evidências.
8. Classificar o problema conforme o impacto observado.
9. Avaliar a necessidade de novos testes de regressão.

Essa abordagem busca evitar classificações precipitadas e contribuir para uma análise mais precisa dos problemas.

A investigação permanece planejada, sem resultados de execução registrados.

## Automação de testes de API

A automação foi estruturada utilizando Postman e JavaScript, permitindo executar requisições e verificar automaticamente os resultados esperados.

A collection contempla:

- Organização das requisições;
- Validação de códigos HTTP;
- Validação de campos retornados;
- Verificação de informações relevantes;
- Validação de paginação;
- Validação de ordenação;
- Reutilização de informações entre requisições;
- Verificação de operações CRUD simuladas.

O Newman foi considerado como alternativa para executar a collection por linha de comando.

Essa abordagem permite utilizar os testes em diferentes contextos de execução e possibilita uma futura integração com pipelines de integração contínua.

### Decisões técnicas

| Decisão | Justificativa |
|---|---|
| Utilizar Postman | Organizar requisições e automatizar validações |
| Utilizar JavaScript | Implementar verificações sobre as respostas |
| Validar conteúdo além do status HTTP | Identificar inconsistências mesmo em respostas de sucesso |
| Reutilizar informações retornadas | Reduzir dependência de valores fixos |
| Validar a sequência completa da ordenação | Identificar inconsistências intermediárias |
| Considerar a natureza simulada das operações | Evitar expectativas incompatíveis com o ambiente |
| Utilizar Newman | Possibilitar execução por linha de comando |
| Não utilizar Cypress | Manter o foco nos testes de API |

A escolha das ferramentas foi direcionada às necessidades do projeto, evitando a inclusão de tecnologias que não agregariam valor ao escopo.

## Prevenção de regressões

Os cenários foram selecionados considerando comportamentos que devem permanecer consistentes após alterações na API.

Entre os principais pontos estão:

- Estrutura das respostas;
- Disponibilidade dos campos esperados;
- Consulta de recursos existentes;
- Tratamento de recursos inexistentes;
- Comportamento da paginação;
- Resultados de busca;
- Ordenação dos registros;
- Respostas das operações de criação;
- Respostas das operações de atualização;
- Respostas das operações de exclusão.

A repetição dessas verificações pode contribuir para identificar alterações incompatíveis com os comportamentos esperados.

A efetividade da suíte ainda precisa ser comprovada durante a execução.

## Tecnologias e ferramentas

| Ferramenta | Finalidade |
|---|---|
| Postman | Organização e execução das requisições |
| JavaScript | Implementação das validações automatizadas |
| Newman | Execução da collection por linha de comando |
| REST API | Arquitetura dos serviços avaliados |
| JSON | Formato das informações retornadas |
| HTTP | Protocolo de comunicação |
| BDD | Documentação dos cenários |
| Node.js | Ambiente para execução do Newman |
| Git | Controle de versionamento |
| GitHub | Versionamento e documentação |

Não foi incluída automação Web, pois o objetivo principal está relacionado à qualidade dos serviços e à consistência das respostas da API.

## Bugs encontrados

Até o momento, não existem defeitos confirmados, pois os testes ainda não possuem execução funcional documentada.

Foi elaborado um modelo de registro de defeitos contemplando informações necessárias para investigação, reprodução e classificação de possíveis falhas.

Em testes de API, um registro de defeito pode considerar:

- Identificador do defeito;
- Título e descrição;
- Endpoint afetado;
- Método HTTP;
- Parâmetros utilizados;
- Corpo da requisição;
- Status HTTP esperado;
- Status HTTP obtido;
- Resultado esperado;
- Resultado observado;
- Passos para reprodução;
- Severidade;
- Prioridade;
- Impacto;
- Evidências.

A classificação deverá considerar a reprodução, o comportamento esperado e o impacto observado nas aplicações consumidoras.

As operações simuladas da plataforma não devem ser classificadas como defeitos apenas por não apresentarem persistência real.

[Registro de bugs](docs/registro-de-bugs.md)

## Documentação do projeto

- [Plano de testes](docs/plano-de-testes.md)
- [Cenários de testes BDD](docs/cenarios.md)
- [Registro de bugs](docs/registro-de-bugs.md)
- [Collection Postman](postman/collection.json)

## Como executar o projeto

### Pré-requisitos

- Postman;
- Git;
- Node.js e npm para execução opcional com Newman;
- Conexão com a internet.

### Clonar o repositório

```bash
git clone https://github.com/Breninnn17/dummyjson-qa.git
```

### Acessar o projeto

```bash
cd dummyjson-qa
```

### Executar utilizando Postman

1. Abra o Postman.
2. Selecione a opção Import.
3. Importe o arquivo `postman/collection.json`.
4. Confira as configurações da collection.
5. Execute as requisições na ordem definida.
6. Analise os códigos HTTP retornados.
7. Verifique os resultados das validações.
8. Registre possíveis inconsistências e evidências.

A ordem de execução deve ser respeitada devido à reutilização de informações entre requisições.

### Executar utilizando Newman

O Newman permite executar collections do Postman diretamente pelo terminal.

```bash
npx --yes newman run postman/collection.json
```

A execução disponibiliza informações relacionadas às requisições, validações e possíveis falhas.

Para execuções reproduzíveis, recomenda-se fixar a versão do Newman utilizada.

Os resultados deverão ser analisados considerando os contratos esperados e as particularidades do ambiente de demonstração.

## Resultados e indicadores

| Indicador | Resultado |
|---|---:|
| Cenários documentados | 9 |
| Requisições na collection | 9 |
| Métodos HTTP contemplados | 4 |
| Operações CRUD contempladas | 4 |
| Cenários GET | 6 |
| Cenários POST | 1 |
| Cenários PATCH | 1 |
| Cenários DELETE | 1 |
| Execuções funcionais confirmadas | 0 |
| Defeitos confirmados | 0 |

Os indicadores representam a cobertura planejada e a implementação do projeto, não resultados de execução.

Ainda não existem indicadores de aprovação, reprovação ou estabilidade das verificações.

A cobertura apresentada não representa a cobertura total da API DummyJSON.

## Limitações do projeto

- Os testes ainda não possuem execução funcional confirmada.
- Os códigos HTTP esperados precisam ser confirmados.
- Os contratos e estruturas das respostas precisam ser validados.
- Não existem evidências de execução.
- Não existem defeitos confirmados.
- As operações de escrita são simuladas.
- Não existe validação direta de banco de dados.
- A cobertura de cenários negativos é limitada.
- Não foram realizados testes de segurança.
- Não foram realizados testes de autenticação.
- Não foram realizados testes de carga ou desempenho.
- Não existe validação integral por JSON Schema.
- Alterações no ambiente público podem afetar os resultados.

## Status do projeto

- [x] Planejamento e estratégia de testes
- [x] Definição do escopo
- [x] Identificação de pontos de atenção
- [x] Seleção dos endpoints
- [x] Documentação de 9 cenários
- [x] Implementação da collection Postman
- [x] Validação automatizada de respostas
- [x] Cobertura de operações CRUD simuladas
- [x] Implementação de verificações de paginação
- [x] Implementação de verificações de ordenação
- [x] Modelo de registro de defeitos
- [x] Documentação de execução com Newman

## Conclusão

O projeto demonstra uma abordagem de qualidade de software direcionada à validação de serviços REST, considerando planejamento, contratos, consistência de dados, operações CRUD e prevenção de regressões.

O principal diferencial está na validação das informações retornadas pela API, considerando que um código HTTP de sucesso não garante, isoladamente, a qualidade de uma operação.

A estratégia busca verificar o comportamento dos serviços de acordo com os contratos esperados, respeitando as características do ambiente e evitando expectativas incompatíveis com operações simuladas.

A automação é utilizada como parte do processo de qualidade, contribuindo para a repetibilidade das verificações e para a identificação de possíveis regressões nas integrações.

## Autor

**Breno Neves**

Analista de Qualidade de Software (QA)

GitHub: https://github.com/Breninnn17
