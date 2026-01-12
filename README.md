# projeto-mensageria
Este projeto demonstra uma arquitetura de **microserviços com NestJS** utilizando **RabbitMQ** para mensageria e **PostgreSQL** para persistência. O fluxo é simples: um pedido é criado na API de Orders, publicado no RabbitMQ, consumido pelo Delivery Service e notificado pelo Email Service.
