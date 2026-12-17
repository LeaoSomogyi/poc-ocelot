# 🔀 Como as requests funcionam

Este documento segue cada request da [collection do Postman](../Poc%20Ocelot.postman_collection.json) desde o cliente, passando pelo gateway, até o serviço e de volta. Tudo aqui sai do código do repositório; os arquivos citados estão linkados em cada seção.

**Sumário**

1. [A ideia em uma frase](#-a-ideia-em-uma-frase)
2. [O que o gateway faz com cada request](#-o-que-o-gateway-faz-com-cada-request)
3. [0 · Auth: pegando o token](#0--auth-pegando-o-token)
4. [1 e 2 · Products e Payments: autenticação só no gateway](#1-e-2--products-e-payments-autenticação-só-no-gateway)
5. [3 · Backoffice: autenticação no gateway, autorização no serviço](#3--backoffice-autenticação-no-gateway-autorização-no-serviço)
6. [Tabela de respostas](#-tabela-de-respostas)
7. [O que é simplificação de POC](#-o-que-é-simplificação-de-poc)

---

## 💡 A ideia em uma frase

> O cliente só conhece **um endereço** (`http://localhost:5000`). O gateway decide, pelo caminho da URL, **para qual serviço** a request vai, e para as rotas protegidas **só deixa passar quem tem um JWT válido**.

## 🦁 O que o gateway faz com cada request

O gateway é um ASP.NET Core quase vazio: carrega o [`ocelot.json`](../src/Poc.Ocelot.Gateway/ocelot.json), registra um esquema de autenticação JWT e entrega o pipeline para o Ocelot ([`Startup.cs`](../src/Poc.Ocelot.Gateway/Startup.cs)).

```mermaid
flowchart TD
    A["Request chega em localhost:5000"] --> B{"Alguma rota do ocelot.json<br/>casa com o caminho e o método?"}
    B -- não --> X["404 Not Found"]
    B -- sim --> C{"A rota tem<br/>AuthenticationOptions?"}
    C -- não --> E
    C -- sim --> D{"O JWT é válido?<br/>assinatura · issuer · audience · expiração"}
    D -- não --> Y["401 Unauthorized<br/>o serviço nem fica sabendo"]
    D -- sim --> E["Monta a URL de destino<br/>DownstreamScheme + Host + DownstreamPathTemplate"]
    E --> F["Encaminha a request ao serviço<br/>com os headers, incluindo Authorization"]
    F --> G["Devolve ao cliente a resposta do serviço<br/>status, headers e body"]
```

### Como uma rota é lida

Pegando a rota de produtos do `ocelot.json`:

```jsonc
{
  "UpstreamPathTemplate": "/api/products/{everything}",   // o que o cliente chama
  "UpstreamHttpMethod": ["GET", "POST", "PUT", "DELETE", "OPTIONS"],
  "DownstreamScheme": "http",
  "DownstreamHostAndPorts": [
    { "Host": "product-service", "Port": 80 },             // nome do container na rede do Docker
    { "Host": "product-service", "Port": 443 }
  ],
  "DownstreamPathTemplate": "/api/products/{everything}", // para onde vai
  "AuthenticationOptions": {
    "AuthenticationProviderKey": "C428A377...",           // nome do esquema JWT registrado no Startup
    "AllowedScopes": []                                   // nenhuma checagem de scope
  }
}
```

- **`{everything}`** é um *placeholder*: o que vier depois de `/api/products/` no upstream é copiado para o mesmo lugar no downstream. `GET /api/products/123` viraria `GET http://product-service/api/products/123`.
- Para cobrir a raiz, existe uma segunda rota sem placeholder (`/api/products/` → `/api/products/`). A collection chama `/api/products` sem a barra final, e o Ocelot trata essa barra como opcional.
- **`DownstreamHostAndPorts`** lista as portas 80 e 443, mas sem um `LoadBalancerOptions` o Ocelot usa só o primeiro host da lista. Na prática tudo vai para a **porta 80, em HTTP**.
- **`AuthenticationProviderKey`** precisa ser exatamente o nome de um esquema registrado no gateway. Aqui o esquema foi registrado com a própria chave de assinatura como nome (`AddJwtBearer(authenticationKey, ...)`), por isso o valor é aquele hash. Funciona, mas veja a [nota sobre isso](#-o-que-é-simplificação-de-poc).

### O que o gateway valida no token

Configurado em [`Startup.cs`](../src/Poc.Ocelot.Gateway/Startup.cs), com os valores de [`appsettings.json`](../src/Poc.Ocelot.Gateway/appsettings.json):

| Checagem | Valor esperado |
|---|---|
| Assinatura | HMAC com a chave `Tokens:Key` |
| Issuer (`iss`) | `http://localhost:5000` |
| Audience (`aud`) | `http://localhost:4000` |
| Expiração | obrigatória, com `ClockSkew = 0` (expirou, morreu, sem tolerância) |

---

## 0 · Auth: pegando o token

**Request:** `POST /api/accounts/token/authorize?permission_claim=Common`
**Rota:** `/api/accounts/token/{everything}` → `http://accounts-service/api/token/{everything}` · **sem autenticação no gateway**
**Código:** [`TokenController.cs`](../src/Poc.Ocelot.Accounts/Controllers/TokenController.cs) · [`AccountService.cs`](../src/Poc.Ocelot.Accounts/Services/AccountService.cs)

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant G as ocelot-gateway
    participant A as accounts-service
    participant DB as sql-database

    C->>G: POST /api/accounts/token/authorize?permission_claim=Common<br/>{ email, password }
    Note over G: rota sem AuthenticationOptions:<br/>passa direto
    G->>A: POST /api/token/authorize?permission_claim=Common
    A->>DB: busca conta por e-mail + hash SHA1 da senha
    DB-->>A: conta encontrada
    Note over A: monta o JWT (HS256)<br/>claims: sub, unique_name, jti, permission
    A-->>G: 200 { access_token, authenticated, created_at, expires_at }
    G-->>C: 200 (mesma resposta)
```

**Body da request**

```json
{
  "email": "<e-mail do seed>",
  "password": "<senha do seed>"
}
```

A única conta que existe é criada pelo seed em [`AccountConfiguration.cs`](../src/Poc.Ocelot.Accounts/Mappings/AccountConfiguration.cs) quando a migration roda no start do `accounts-service`. O e-mail e a senha também estão no body da request 0 da collection.

**Resposta** (o Accounts serializa em `snake_case`):

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "authenticated": true,
  "created_at": "2022-07-08T10:00:00",
  "expires_at": "2022-07-08T16:00:00"
}
```

**O que vai dentro do token**

| Claim | Valor |
|---|---|
| `sub` | Id da conta |
| `unique_name` | E-mail da conta |
| `jti` | Guid novo a cada token |
| `permission` | O que veio no query param `permission_claim` (`Common` se ninguém mandar) |
| `iss` / `aud` | `http://localhost:5000` / `http://localhost:4000` |
| `exp` | Agora + `Tokens:Lifetime` (21600 s = **6 horas**) |

> 🔑 É o `permission_claim` que decide se o token abre ou não o Backoffice: `Common` não abre, `Backoffice` abre.

Na collection, o script de teste da request 0 lê o `access_token` e salva na variável de ambiente `token`, usada como `Bearer {{token}}` nas requests seguintes.

---

## 1 e 2 · Products e Payments: autenticação só no gateway

**Requests:** `GET /api/products` e `GET /api/payments` com `Authorization: Bearer <token>`
**Código:** [`ProductController.cs`](../src/Poc.Ocelot.Products/Controllers/ProductController.cs) · [`PaymentController.cs`](../src/Poc.Ocelot.Payments/Controllers/PaymentController.cs)

Esses dois serviços **não têm** `AddAuthentication`, `[Authorize]` nem nada parecido. Quem barra request sem token é o gateway. Isso só é seguro porque eles **não têm porta publicada** no [`docker-compose.yml`](../docker-compose.yml): de fora da rede do Docker, o único caminho até eles é pelo gateway.

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant G as ocelot-gateway
    participant P as product-service

    rect rgba(46, 160, 67, 0.12)
    Note over C,P: ✅ com token válido
    C->>G: GET /api/products<br/>Authorization: Bearer eyJ...
    Note over G: rota com AuthenticationOptions:<br/>valida assinatura, iss, aud, exp
    G->>P: GET http://product-service:80/api/products/<br/>Authorization repassado
    P-->>G: 200 { "message": "This will return all products" }
    G-->>C: 200
    end

    rect rgba(248, 81, 73, 0.12)
    Note over C,P: ❌ sem token, expirado ou com assinatura errada
    C->>G: GET /api/products
    G-->>C: 401 Unauthorized
    Note over P: nunca recebe a request
    end
```

O fluxo de `payments` é idêntico, trocando o destino para `payment-service` e a mensagem para `"This will list all payment methods"`.

---

## 3 · Backoffice: autenticação no gateway, autorização no serviço

**Request:** `GET /api/backoffice/orders` com `Authorization: Bearer <token>`
**Rota:** `/api/backoffice/orders/{everything}` → `http://backoffice-service/api/orders/{everything}`
**Código:** [`Program.cs` do Backoffice](../src/Poc.Ocelot.Backoffice/Program.cs) · [`AppConstants.cs`](../src/Poc.Ocelot.Backoffice/Constants/AppConstants.cs)

Aqui entram **duas camadas**:

1. **O gateway** checa se o token é válido, igual às rotas anteriores. Ele não olha a claim `permission`: a rota tem `AllowedScopes` vazio e nenhuma regra de claims.
2. **O Backoffice** valida o mesmo token de novo (mesma chave, issuer e audience) e aplica a policy `Backoffice`, que exige `permission = Backoffice`:

```csharp
builder.Services.AddAuthorization(options =>
    options.AddPolicy("Backoffice",
        policy => policy.RequireClaim("permission", "Backoffice")));

app.MapGet("api/orders", () => new { message = "This will list all orders" })
   .RequireAuthorization("Backoffice");
```

O serviço consegue validar porque o Ocelot repassa o header `Authorization` original.

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant G as ocelot-gateway
    participant B as backoffice-service

    C->>G: GET /api/backoffice/orders<br/>Authorization: Bearer eyJ...
    Note over G: 1ª camada: o token é válido?
    alt token inválido ou ausente
        G-->>C: 401 Unauthorized
    else token válido
        G->>B: GET http://backoffice-service:80/api/orders<br/>Authorization repassado
        Note over B: 2ª camada: valida o JWT de novo<br/>e aplica a policy "Backoffice"
        alt permission = Backoffice
            B-->>G: 200 { "message": "This will list all orders" }
            G-->>C: 200
        else permission = Common
            B-->>G: 403 Forbidden
            G-->>C: 403 Forbidden
        end
    end
```

> 🧠 **Por que separar assim?** O gateway responde "**quem é você?**" (autenticação) para todo mundo, de um jeito só. Cada serviço responde "**você pode fazer isso aqui?**" (autorização), porque só ele conhece as próprias regras. É também defesa em profundidade: se alguém alcançar o Backoffice por dentro da rede, sem passar pelo gateway, ele continua protegido.

Para ver as duas respostas: rode a request 0 com `permission_claim=Common` e chame o Backoffice (**403**); rode de novo com `permission_claim=Backoffice` e chame outra vez (**200**).

---

## 📋 Tabela de respostas

| Cenário | Quem responde | Status |
|---|---|---|
| Login com e-mail e senha certos | accounts-service | `200` + token |
| Login com senha errada | accounts-service | `500` (o serviço lança `ArgumentException` e não trata) |
| Products ou Payments sem token, com token expirado ou com assinatura errada | ocelot-gateway | `401` |
| Products ou Payments com token válido | serviço | `200` |
| Backoffice sem token válido | ocelot-gateway | `401` |
| Backoffice com token `permission = Common` | backoffice-service | `403` |
| Backoffice com token `permission = Backoffice` | backoffice-service | `200` |
| Caminho que não está no `ocelot.json` | ocelot-gateway | `404` |

---

## 🧪 O que é simplificação de POC

O objetivo era entender o Ocelot, então várias coisas ficaram no modo mais simples possível. Se isso fosse para produção:

| Na POC | Em produção |
|---|---|
| O **cliente escolhe** a própria permissão via `permission_claim` | A permissão viria do cadastro do usuário (perfil, roles), nunca da request |
| A chave do JWT está em texto no `appsettings.json` de **quatro** projetos | Chave em cofre (Key Vault, Secrets Manager) ou, melhor, assinatura assimétrica (RS256) com o Accounts publicando a chave pública |
| O esquema JWT do gateway tem **a própria chave como nome**, e por isso ela aparece também no `ocelot.json` | Um nome qualquer, como `"GatewayJwt"`, no `AddJwtBearer` e no `AuthenticationProviderKey` |
| Senha guardada como **SHA1 sem salt** | Hash próprio para senha, com salt (PBKDF2 via `PasswordHasher`, bcrypt ou Argon2) |
| Senha errada vira **500** | Retornar `401` com uma mensagem genérica |
| Tudo em **HTTP**, a porta 443 listada nunca é usada | TLS na borda e, conforme o ambiente, também entre gateway e serviços |
| Products e Payments confiam 100% no gateway | Ok dentro de uma rede isolada; em ambientes compartilhados, validar o token também no serviço, como o Backoffice faz |
| `depends_on` sem healthcheck: o Accounts pode subir antes do SQL Server aceitar conexões | Healthcheck no SQL Server e `depends_on: condition: service_healthy` no Accounts |

---

⬅️ Voltar para o [README](../README.md)
