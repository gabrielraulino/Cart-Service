# Cart Service

Serviço responsável por **gerenciamento do carrinho de compras**. Permite adicionar produtos ao carrinho, visualizar itens e realizar checkout.

## 📋 Visão Geral

O Cart Service é responsável por:

- ✅ Gerenciamento de carrinho de compras
- ✅ Adicionar/atualizar itens no carrinho
- ✅ Validação de estoque antes de adicionar itens
- ✅ Checkout (criação de pedido)
- ✅ Limpeza automática do carrinho após checkout
- ✅ Comunicação síncrona com Product Service (validação de estoque)
- ✅ Publicação de eventos RabbitMQ (CheckoutEvent)

## 🚀 Executando

### Com Docker Compose

```bash
docker-compose up -d cart-service
```

### Localmente

```bash
cd cart
mvn spring-boot:run
```

**Dependências**: Service Discovery (Eureka), banco de dados PostgreSQL, RabbitMQ, Product Service e Order Service devem estar rodando.

## 🌐 Acesso

- **Base URL**: http://localhost:8083
- **Porta padrão**: 8083
- **Swagger UI** (via Gateway): http://localhost:8080/cart/swagger-ui.html

## 📡 Endpoints

### GET /carts/user

Retorna o carrinho do usuário atual.

**Autenticação**: USER ou ADMIN

**Response:**
```json
{
  "id": 1,
  "userId": 1,
  "items": [
    {
      "productId": 1,
      "quantity": 2,
      "productName": "Notebook",
      "productPrice": 3000.00,
      "subtotal": 6000.00
    }
  ],
  "totalPrice": 6000.00,
  "totalQuantity": 2,
  "createdAt": "2024-01-01T10:00:00",
  "updatedAt": "2024-01-01T10:00:00"
}
```

### PUT /carts

Adiciona ou atualiza um item no carrinho.

**Autenticação**: USER ou ADMIN

**Request:**
```json
{
  "productId": 1,
  "quantity": 2
}
```

**Response:**
```json
{
  "id": 1,
  "userId": 1,
  "items": [
    {
      "productId": 1,
      "quantity": 2,
      "productName": "Notebook",
      "productPrice": 3000.00,
      "subtotal": 6000.00
    }
  ],
  "totalPrice": 6000.00,
  "totalQuantity": 2
}
```

**Comportamento**:
- Se o produto já existe no carrinho, atualiza a quantidade
- Se o produto não existe, adiciona novo item
- Valida estoque antes de adicionar/atualizar

### POST /carts/checkout

Realiza checkout do carrinho (cria pedido e limpa carrinho).

**Autenticação**: USER ou ADMIN

**Query Parameters:**
- `paymentMethod`: Método de pagamento (CREDIT_CARD, DEBIT_CARD, PIX, BOLETO)

**Response:**
```json
"Checkout initiated. Order will be created shortly."
```

**Fluxo**:
1. Valida estoque (síncrono) via Product Service
2. Publica CheckoutEvent via RabbitMQ (assíncrono)
3. Limpa itens do carrinho

### GET /carts

Lista todos os carrinhos (apenas admin).

**Autenticação**: ADMIN

## 🔄 Eventos RabbitMQ

### CheckoutEvent (Queue: `cart.checkout`)

Publicado quando um checkout é realizado.

**Payload:**
```json
{
  "cartId": 1,
  "userId": 1,
  "paymentMethod": "CREDIT_CARD",
  "items": [
    {
      "productId": 1,
      "quantity": 2
    }
  ]
}
```

**Consumido por**: Order Service (cria pedido)

## ⚙️ Configuração

### application.properties

```properties
spring.application.name=cart
server.port=8083

# Database
spring.datasource.url=jdbc:postgresql://localhost:5434/ms-cart
spring.datasource.username=postgres
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.jpa.hibernate.ddl-auto=update

# RabbitMQ
spring.rabbitmq.addresses=${SPRING_RABBITMQ_ADDRESSES}

# Queue names
broker.queue.cart.checkout.name=cart.checkout

# Eureka
eureka.client.serviceUrl.defaultZone=http://localhost:8761/eureka/
```

### Variáveis de Ambiente

- `SERVER_PORT`: Porta do serviço (padrão: 8083)
- `SPRING_DATASOURCE_URL`: URL do banco de dados PostgreSQL
- `SPRING_DATASOURCE_USERNAME`: Usuário do banco
- `SPRING_DATASOURCE_PASSWORD`: Senha do banco
- `SPRING_RABBITMQ_ADDRESSES`: URL completa do RabbitMQ (obrigatório)
- `EUREKA_SERVER_URL`: URL do Eureka Server

## 🗄️ Banco de Dados

### Tabela: carts

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | BIGSERIAL | ID único do carrinho |
| user_id | BIGINT | ID do usuário (único por usuário) |
| created_at | TIMESTAMP | Data de criação |
| updated_at | TIMESTAMP | Data de atualização |

### Tabela: cart_items

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | BIGSERIAL | ID único do item |
| cart_id | BIGINT | ID do carrinho (FK) |
| product_id | BIGINT | ID do produto |
| quantity | INTEGER | Quantidade |

## 📁 Estrutura do Projeto

```
cart/
├── src/main/java/com/ms/cart/
│   ├── CartApplication.java
│   ├── controller/
│   │   └── CartController.java        # Endpoints REST
│   ├── service/
│   │   └── CartService.java           # Lógica de negócio
│   ├── repository/
│   │   └── CartRepository.java        # JPA Repository
│   ├── model/
│   │   ├── Cart.java                  # Entidade JPA
│   │   └── CartItem.java              # Entidade JPA
│   ├── dto/
│   │   ├── CartDTO.java               # DTO de resposta
│   │   ├── AddCartItemDTO.java        # DTO de adição de item
│   │   ├── CartItemDTO.java           # DTO de item
│   │   └── CheckoutEvent.java         # Evento de checkout
│   ├── client/
│   │   └── ProductService.java        # Feign Client para Product Service
│   ├── producer/
│   │   └── CartProducer.java          # Publicador RabbitMQ
│   ├── config/
│   │   └── SecurityConfig.java        # Configuração de segurança
│   ├── auth/
│   │   ├── GatewayAuthenticationFilter.java
│   │   └── CurrentUserService.java
│   └── exception/
│       └── InsufficientStockException.java
└── src/main/resources/
    └── application.properties
```

## 🔑 Componentes Principais

### CartService

Lógica de negócio principal:

- `getCartUserById()`: Busca carrinho do usuário (ou cria vazio)
- `addOrUpdateItem()`: Adiciona ou atualiza item no carrinho
  - Valida estoque via Product Service
  - Atualiza quantidade se item já existe
- `checkout()`: Realiza checkout
  - Valida estoque (síncrono)
  - Publica CheckoutEvent (assíncrono)
  - Limpa carrinho

### CartProducer

Publicador RabbitMQ:

- `publishCheckoutEvent()`: Publica evento de checkout

### ProductService (Feign Client)

Cliente para comunicação com Product Service:

- `validateProductsStock()`: Valida estoque de múltiplos produtos
- `getProduct()`: Busca produto por ID
- `findProductsByIds()`: Busca produtos por IDs

## 🔗 Comunicação com Outros Serviços

### Product Service (Síncrono - Feign)

- Validação de estoque antes de adicionar item
- Validação de estoque antes de checkout
- Busca informações de produtos para exibir no carrinho

### Order Service (Assíncrono - RabbitMQ)

- Publica `CheckoutEvent` para criação de pedido

## 🛠️ Tecnologias

- **Spring Boot 3.5.8**
- **Spring Data JPA** - Persistência
- **PostgreSQL** - Banco de dados
- **RabbitMQ** - Message broker (eventos assíncronos)
- **Spring AMQP** - Integração com RabbitMQ
- **Spring Cloud OpenFeign** - Comunicação síncrona
- **Spring Security** - Autenticação e autorização
- **Spring Cloud Netflix Eureka Client** - Service Discovery

## 📝 Exemplos de Uso

### Adicionar Item ao Carrinho

```bash
curl -X PUT http://localhost:8080/cart/carts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "productId": 1,
    "quantity": 2
  }'
```

### Visualizar Carrinho

```bash
curl -X GET http://localhost:8080/cart/carts/user \
  -H "Authorization: Bearer <token>"
```

### Realizar Checkout

```bash
curl -X POST "http://localhost:8080/cart/carts/checkout?paymentMethod=CREDIT_CARD" \
  -H "Authorization: Bearer <token>"
```

## 🔒 Segurança

- Usuários só podem ver/modificar seu próprio carrinho
- Endpoints de listagem requerem role ADMIN
- Validação de estoque antes de adicionar itens

---

**🛒 Serviço de gerenciamento de carrinho de compras**

