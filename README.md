# 📦 Projeto Mensageria

Este projeto demonstra uma arquitetura de **microserviços com NestJS** utilizando **RabbitMQ** para mensageria e **PostgreSQL** para persistência.  
O fluxo é simples: um pedido é criado na API de Orders, publicado no RabbitMQ, consumido pelo Delivery Service e notificado pelo Email Service.

---

## 📂 Estrutura de Pastas

projeto-mensageria/
├── docker-compose.yml                    # Orquestra todos os serviços
├── api_orders/                 # API principal para criação de pedidos
│   ├── Dockerfile
│   └── src/
├── delivery_micro_service/     # Microserviço de entrega
│   ├── Dockerfile
│   └── src/
└── email_service/              # Microserviço de email
├── Dockerfile
└── src/

Code

---

## 🚀 Serviços

- **api_orders**
  - Exposto em `http://localhost:3001`
  - Endpoint principal: `POST /orders`
  - Persiste no banco `order-db` e publica mensagem `delivery.created_order` no RabbitMQ

- **delivery_micro_service**
  - Consome mensagens da fila `delivery.created_order`
  - Persiste no banco `delivery-db`
  - Publica mensagem `email.created_order` no RabbitMQ

- **email_service**
  - Consome mensagens da fila `email.created_order`
  - Simula envio de email (logando no console: `"Seu pedido foi criado!"`)

- **RabbitMQ**
  - Painel de administração: `http://localhost:15672`
  - Usuário: `admin` / Senha: `admin`

- **PostgreSQL**
  - `order-db` → banco de pedidos
  - `delivery-db` → banco de entregas

---

## 🐳 Como rodar

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/projeto-mensageria.git
   cd projeto-mensageria
Suba os containers:

bash
docker-compose up --build
Teste a API de Orders:

bash
curl -X POST http://localhost:3001/orders \
-H "Content-Type: application/json" \
-d '{"cod_order": 123, "cliente": "João", "endereco": "Rua X"}'
Verifique:

Mensagem publicada no RabbitMQ (delivery.created_order)

Delivery Service consumindo e persistindo

Email Service logando "Seu pedido foi criado!"

📈 Fluxo da Mensageria
Cliente → API Orders: cria pedido via POST /orders

API Orders → RabbitMQ: publica delivery.created_order

Delivery Service → RabbitMQ: consome delivery.created_order, grava no banco e publica email.created_order

Email Service → RabbitMQ: consome email.created_order e simula envio de email

🔧 Tecnologias
NestJS — framework Node.js  para construção de APIs

RabbitMQ — mensageria

PostgreSQL — banco de dados relacional

Docker — containerização

Docker Compose — orquestração

📌 Próximos passos
Implementar persistência real no delivery_micro_service

Adicionar envio de email real no email_service (ex: via SMTP ou serviço externo)

Criar testes automatizados para cada serviço

Code

---

👉 Esse README já explica a **arquitetura**, o **fluxo de mensagens**, como **rodar** e como **testar**.  

Quer que eu também prepare um **diagrama em ASCII** dentro do README para ilustrar o fluxo (cliente → api_orders → RabbitMQ → delivery → email)?
