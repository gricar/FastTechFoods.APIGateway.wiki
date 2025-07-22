# Fast Tech Foods

## Diagrama de Arquitetura dos Microserviços

<img width="568" height="489" alt="image" src="https://github.com/user-attachments/assets/287b23a6-deec-4930-af04-5c00c2f053a7" />

## Eventos

<img width="922" height="505" alt="image" src="https://github.com/user-attachments/assets/e7edd00e-85d1-4562-9c47-dff070cb8886" />

***

## API Gateway (YARP):

* Ponto de Entrada Único: Todos os clientes se conectam ao Gateway.
* Reverse Proxy (YARP): Redireciona requisições para os Microserviços corretos de forma transparente.
* Autenticação (Auth):
   * Funcionários: Autenticação via e-mail corporativo e senha (JWT).
   * Clientes: Autenticação via CPF/e-mail e senha (JWT).
   * Centralizada: O Gateway valida o token JWT e o usuário/permissões antes que a requisição chegue ao Microserviço.

* Rate Limiter: Protege os Microserviços contra sobrecarga e ataques, controlando o número de requisições por usuário ou IP.

## Microserviços:

* Ordering API: Gerencia o ciclo de vida dos pedidos.
   * Domínio (DDD): Implementado com agregados (Order, OrderItem), Value Objects (OrderId, CustomerId, ProductId), e eventos de domínio.
   * Persistência: SQL Server (Entity Framework Core).

* Kitchen MS: Gerencia o ciclo de vida dos pedidos/preparo de alimentos.
   * Domínio (DDD): Focado nas operações da cozinha.
   * Persistência: MongoDB (NoSQL) para flexibilidade e escalabilidade em dados de pedidos em preparo.

## Serviços de Infraestrutura:
* SQL Server DB: Banco de dados relacional para dados transacionais e estruturados (ex: pedidos, clientes e produtos referenciais no Ordering MS).
* MongoDB DB: Banco de dados NoSQL para dados flexíveis e de alta performance (ex: status de preparo na cozinha).
* RabbitMQ Message Broker:
   * Mensageria Assíncrona: Habilita a comunicação assíncrona baseada em eventos entre Microserviços (ex: OrderCreatedEvent do Ordering para o Kitchen, OrderAcceptedEvent do Kitchen para o Ordering).
   * Event-Driven Architecture: Essencial para desacoplamento e escalabilidade.
* Mongo Express: Ferramenta de UI para visualização e gerenciamento do MongoDB (principalmente para desenvolvimento/teste).

## Orquestração com Kubernetes (K8s):
* Implantação Contêinerizada: Todos os Microserviços e serviços de infraestrutura são executados como contêineres Docker no Kubernetes.
* Gerenciamento de Recursos: K8s gerencia o ciclo de vida dos contêineres, escalabilidade, rede, armazenamento persistente e resiliência.
* Service Discovery: Microserviços se comunicam usando nomes de serviço K8s (ex: mongodb-svc, ordering-svc).

## Observabilidade:
* Prometheus: Coleta métricas de performance (CPU, memória, requisições, latência) de todos os componentes (Microserviços, Gateway, K8s, RabbitMQ).
* Grafana: Cria dashboards visuais a partir dos dados do Prometheus, permitindo monitoramento em tempo real da saúde e performance do sistema.
* Health Checks: Endpoints /health em cada MS e no Gateway (incluindo dependências como DBs e RabbitMQ) para verificar a saúde dos componentes.

## Pipeline de CI/CD:
* Automação: Garante que o processo de build, teste e implantação de novas versões seja automatizado e consistente.
* Build & Test: Compila o código, executa testes unitários/integração, e gera imagens Docker.
* Container Registry: Armazena as imagens Docker construídas.
* Deploy to Kubernetes: Implanta as novas versões no cluster Kubernetes usando ferramentas como kubectl e Kustomize.


***

## Justificativa Técnica das Decisões Arquiteturais
### Arquitetura de Microserviços
> Permite que equipes pequenas trabalhem em serviços independentes, facilitando o desenvolvimento paralelo, a escalabilidade (cada serviço pode escalar independentemente) e a adoção de diferentes tecnologias para diferentes contextos. Promove resiliência, pois a falha em um serviço não derruba o sistema inteiro.

### API Gateway (YARP)
> Centraliza preocupações cross-cutting (autenticação, autorização, rate limiting, roteamento) que de outra forma teriam que ser implementadas em cada MS. Simplifica a comunicação cliente-servidor e evita expor a topologia interna dos MSs. YARP é um reverse proxy de código aberto e performático da Microsoft, nativo para .NET.

### Domain-Driven Design (DDD)
> Modela o software em torno do domínio de negócio, resultando em um código mais expressivo, robusto e fácil de manter, pois as regras de negócio são centralizadas nos agregados. Garante a consistência dos dados e a execução correta das operações.

### Persistência de dados (SQL Server e MongoDB)
> SQL Server: Ideal para dados transacionais complexos, com forte consistência e relações (pedidos, clientes e produtos referenciais).

> MongoDB: Excelente para dados semi-estruturados, flexíveis e de alta volume (status de preparo na cozinha), oferecendo escalabilidade horizontal e agilidade no desenvolvimento.

### Mensageria Assíncrona (RabbitMQ)
> Desacopla os Microserviços, tornando-os mais independentes e resilientes a falhas de outros serviços. Habilita comunicação assíncrona para eventos de integração (OrderCreatedEvent, OrderCancelledEvent), essencial para manter a consistência eventual em um sistema distribuído.

### Orquestração com Kubernetes (K8s)
> Fornece uma plataforma robusta e escalável para gerenciar contêineres em produção. Automatiza o deployment, escalabilidade, self-healing, service discovery e gerenciamento de volumes, reduzindo a complexidade operacional.