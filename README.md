# Baozi Store - API REST

Java 17 + Spring Boot 3 + Spring Data JPA + H2 (ou MySQL).

## Módulos
- `cliente`  -> model / repository / controller
- `produto`  -> model / repository / controller
- `pedido`   -> model / repository / controller

## Executar
    mvn spring-boot:run
Com MySQL: `mvn spring-boot:run -Dspring-boot.run.profiles=mysql`

## Endpoints (base: http://localhost:8080)
| Método | URL | Descrição |
|---|---|---|
| POST | /clientes | criar cliente |
| GET | /clientes | listar |
| GET | /clientes/{id} | consultar por ID |
| PUT | /clientes/{id} | atualizar (opcional) |
| DELETE | /clientes/{id} | apagar |
| POST | /produtos | criar produto |
| GET | /produtos | listar |
| GET | /produtos/{id} | consultar por ID |
| PUT | /produtos/{id} | atualizar (opcional) |
| DELETE | /produtos/{id} | apagar |
| POST | /pedidos | criar pedido |
| GET | /pedidos | listar |
| GET | /pedidos/{id} | consultar por ID |
| PUT | /pedidos/{id} | atualizar (opcional) |
| DELETE | /pedidos/{id} | apagar |

## Exemplos de body
Cliente: `{"nome":"SeuNome123456","clienteDesde":"2026-11-26"}`
Produto: `{"nome":"Baozi de Carne","preco":8.50,"estoque":true}`
Pedido:  `{"clienteId":1,"produtoId":1,"quantidade":3}`
