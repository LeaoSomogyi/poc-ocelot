<h1 align="center">🦁 POC Ocelot · API Gateway em .NET</h1>

<p align="center">
  Estudo prático de um <b>API Gateway com <a href="https://github.com/ThreeMammals/Ocelot">Ocelot</a></b> na frente de quatro microsserviços ASP.NET Core:<br>
  roteamento, autenticação JWT centralizada no gateway e autorização por policy no serviço.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-6.0-512BD4" alt=".NET 6" />
  <img src="https://img.shields.io/badge/Ocelot-18.0.0-1E88E5" alt="Ocelot 18" />
  <img src="https://img.shields.io/badge/Auth-JWT%20HS256-000000" alt="JWT" />
  <img src="https://img.shields.io/badge/SQL%20Server-2019-CC2927" alt="SQL Server 2019" />
  <img src="https://img.shields.io/badge/Docker-compose-2496ED" alt="Docker Compose" />
</p>

---

## 🎯 O que este projeto demonstra

- **Um único ponto de entrada.** Só o gateway tem porta publicada (`localhost:5000`). Os serviços ficam escondidos na rede do Docker e só são alcançados através dele.
- **Roteamento declarativo.** Todas as rotas estão no [`ocelot.json`](src/Poc.Ocelot.Gateway/ocelot.json): a URL que o cliente chama (*upstream*) é traduzida para o serviço e o caminho internos (*downstream*).
- **Autenticação centralizada.** O gateway valida o JWT antes de repassar a request. `Products` e `Payments` não têm **nenhuma** configuração de autenticação e mesmo assim só respondem a quem tem token.
- **Autorização no serviço.** O `Backoffice` valida o token de novo e exige a claim `permission = Backoffice`. Token válido sem essa claim passa pelo gateway, mas leva **403** no serviço.

> 📖 O passo a passo de cada request, com diagramas, está em **[docs/fluxo-das-requests.md](docs/fluxo-das-requests.md)**.

## 🏗️ Arquitetura

```mermaid
flowchart LR
    client(["👤 Cliente<br/>Postman / curl"])

    subgraph net["🐳 rede docker: ocelot-network"]
        gw["🦁 ocelot-gateway<br/>Ocelot + validação JWT"]
        acc["accounts-service<br/>emite o JWT"]
        prod["product-service"]
        pay["payment-service"]
        bo["backoffice-service<br/>policy Backoffice"]
        db[("sql-database<br/>SQL Server 2019")]
    end

    client -- "http://localhost:5000" --> gw
    gw -- "/api/accounts/token/*<br/>anônimo" --> acc
    gw -- "/api/products/*<br/>🔒 JWT" --> prod
    gw -- "/api/payments/*<br/>🔒 JWT" --> pay
    gw -- "/api/backoffice/orders/*<br/>🔒 JWT" --> bo
    acc --> db
```

| Projeto | Container | O que faz | Autenticação própria |
|---|---|---|---|
| [`Poc.Ocelot.Gateway`](src/Poc.Ocelot.Gateway) | `ocelot-gateway` (porta **5000**) | Recebe tudo, valida o JWT e encaminha conforme o `ocelot.json` | Valida o JWT das rotas protegidas |
| [`Poc.Ocelot.Accounts`](src/Poc.Ocelot.Accounts) | `accounts-service` | Login (e-mail e senha no SQL Server) e emissão do JWT | Não precisa: a rota é anônima |
| [`Poc.Ocelot.Products`](src/Poc.Ocelot.Products) | `product-service` | `GET /api/products` | ❌ nenhuma, confia no gateway |
| [`Poc.Ocelot.Payments`](src/Poc.Ocelot.Payments) | `payment-service` | `GET /api/payments` | ❌ nenhuma, confia no gateway |
| [`Poc.Ocelot.Backoffice`](src/Poc.Ocelot.Backoffice) | `backoffice-service` | `GET /api/orders` (minimal API) | ✅ JWT + policy `Backoffice` |
| SQL Server 2019 | `sql-database` (porta 1433) | Banco `DBAccounts`, criado por migration no start do Accounts | — |

### 🗺️ Mapa de rotas (`ocelot.json`)

| O cliente chama (upstream) | O gateway encaminha para (downstream) | 🔒 JWT no gateway |
|---|---|---|
| `/api/accounts/token/{everything}` | `http://accounts-service/api/token/{everything}` | não |
| `/api/products/{everything}` | `http://product-service/api/products/{everything}` | sim |
| `/api/payments/{everything}` | `http://payment-service/api/payments/{everything}` | sim |
| `/api/backoffice/orders/{everything}` | `http://backoffice-service/api/orders/{everything}` | sim |

Cada rota existe em dois sabores no arquivo: a raiz (`/api/products/`) e a versão com `{everything}`, que captura o resto do caminho e repassa igual para o serviço. Todas aceitam `GET`, `POST`, `PUT`, `DELETE` e `OPTIONS`, mas os serviços só implementam os endpoints listados na tabela de projetos.

## 🚀 Como rodar

Pré-requisito: Docker com Compose.

```bash
git clone https://github.com/LeaoSomogyi/poc-ocelot.git
cd poc-ocelot
docker compose up --build
```

> Usa a versão antiga do Compose? Troque `docker compose` por `docker-compose`.

Quando os containers subirem, o gateway responde em **http://localhost:5000**. O `ocelot.json` aponta para os nomes dos containers (`product-service`, `payment-service`...), então o caminho feliz é pelo Docker Compose; rodando os projetos soltos pelo Visual Studio, o gateway não encontra os serviços.

## 🧪 Testando

### Com Postman

Importe a collection [`Poc Ocelot.postman_collection.json`](Poc%20Ocelot.postman_collection.json) e rode na ordem:

| # | Request | O que esperar |
|---|---|---|
| 0 | **Auth** · `POST /api/accounts/token/authorize?permission_claim=Common` | `200` com o `access_token`. O script de teste salva o token na variável de ambiente `token` |
| 1 | **Product List** · `GET /api/products` | `200` · `{"message": "This will return all products"}` |
| 2 | **Payment List** · `GET /api/payments` | `200` · `{"message": "This will list all payment methods"}` |
| 3 | **Backoffice Orders** · `GET /api/backoffice/orders` | `403` com token `Common`. Gere o token com `permission_claim=Backoffice` e vira `200` |

> ⚠️ A request 0 grava o token numa **variável de ambiente** do Postman. Selecione um environment (qualquer um, até vazio) antes de rodar, senão o `{{token}}` fica em branco e as requests 1 a 3 voltam `401`.

### Com curl

A conta de exemplo é criada pelo seed em [`AccountConfiguration.cs`](src/Poc.Ocelot.Accounts/Mappings/AccountConfiguration.cs); o e-mail e a senha também estão no body da request 0 da collection.

```bash
# 1) Pega um token (troque Common por Backoffice para liberar o backoffice)
TOKEN=$(curl -s -X POST "http://localhost:5000/api/accounts/token/authorize?permission_claim=Common" \
  -H "Content-Type: application/json" \
  -d '{"email": "<e-mail do seed>", "password": "<senha do seed>"}' | jq -r .access_token)

# 2) Chama os serviços protegidos pelo gateway
curl -i http://localhost:5000/api/products  -H "Authorization: Bearer $TOKEN"
curl -i http://localhost:5000/api/payments  -H "Authorization: Bearer $TOKEN"
curl -i http://localhost:5000/api/backoffice/orders -H "Authorization: Bearer $TOKEN"
```

O que acontece em cada caso (401 x 403, quem responde, por que o Backoffice valida de novo) está explicado em **[docs/fluxo-das-requests.md](docs/fluxo-das-requests.md)**.

## 📂 Estrutura

```text
poc-ocelot/
├── docker-compose.yml                    # gateway + 4 serviços + SQL Server
├── Poc Ocelot.postman_collection.json    # as 4 requests do roteiro
├── docs/
│   └── fluxo-das-requests.md             # o caminho de cada request, passo a passo
└── src/
    ├── Poc.Ocelot.Gateway/               # ocelot.json + validação JWT
    ├── Poc.Ocelot.Accounts/              # login + emissão do token (EF Core + SQL Server)
    ├── Poc.Ocelot.Products/              # GET /api/products
    ├── Poc.Ocelot.Payments/              # GET /api/payments
    └── Poc.Ocelot.Backoffice/            # GET /api/orders com policy "Backoffice"
```

## ⚠️ É uma POC

Este é um projeto de estudo, parado em **.NET 6** e **Ocelot 18.0.0**. Algumas escolhas são simplificações de propósito (a chave do JWT está no `appsettings.json`, o próprio cliente escolhe a permissão do token, o login devolve `500` quando a senha está errada). A lista completa, com o que eu faria diferente em produção, está no fim do [fluxo das requests](docs/fluxo-das-requests.md#-o-que-é-simplificação-de-poc).

## 🙌 Créditos

- Ocelot é mantido pela [ThreeMammals](https://github.com/ThreeMammals/Ocelot). Deixa uma ⭐ lá para apoiar quem mantém.
- Documentação oficial: [ocelot.readthedocs.io](https://ocelot.readthedocs.io/en/latest/index.html)

## 👤 Autor

**Felipe Leão** · [GitHub](https://github.com/LeaoSomogyi) · [LinkedIn](https://www.linkedin.com/in/felipe-leao-somogyi/)

Veja também todos os [contribuidores](https://github.com/LeaoSomogyi/poc-ocelot/graphs/contributors).
