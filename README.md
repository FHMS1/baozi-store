# Baozi Store - API REST

Trabalho de Desenvolvimento Web Back-End (UNINTER) - Fabio5231264 (RU 5231264)

Tecnologias: Java 17+, Spring Boot 3.3, Spring Data JPA, H2 (em memoria), Postman.

## Como rodar no IntelliJ
1. `File > Open` e selecione a pasta `baozi-store` (onde esta o `pom.xml`). Aceite "Trust Project" e aguarde o Maven baixar as dependencias.
2. Confira o JDK em `File > Project Structure > Project SDK` (17 ou superior).
3. Abra `BaoziStoreApplication` e clique no botao Run ao lado do `main`.
4. A API sobe em `http://localhost:8080`. Console do banco: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:baozidb`, user `sa`, senha vazia).

## Estrutura
```
br.com.baozistore
 |- model        Cliente, Produto, Pedido
 |- repository   ClienteRepository, ProdutoRepository, PedidoRepository
 |- controller   ClienteController, ProdutoController, PedidoController
```

## Endpoints
| Metodo | Rota | Descricao |
|---|---|---|
| POST | /clientes, /produtos, /pedidos | Criar |
| GET | /clientes, /produtos, /pedidos | Listar todos |
| GET | /{recurso}/{id} | Consultar por ID |
| PUT | /{recurso}/{id} | Atualizar (opcional) |
| DELETE | /{recurso}/{id} | Apagar |

## Exemplos de corpo (JSON)
Cliente: `{ "nome": "Fabio5231264", "clienteDesde": "2026-11-29" }`
Produto: `{ "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }`
Pedido: `{ "clienteId": 1, "produtoId": 1, "quantidade": 3 }`

Importe `postman/BaoziStore.postman_collection.json` no Postman e execute na ordem.
