Welcome to the FastTechFoods.APIGateway wiki!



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