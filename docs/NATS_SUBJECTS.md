# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-market-intelligence-hub.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-market-intelligence-hub.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-market-intelligence-hub.state.mcp.create` - Criação de novo MCP
- `mcp-market-intelligence-hub.state.mcp.update` - Atualização de MCP existente
- `mcp-market-intelligence-hub.state.mcp.delete` - Exclusão de MCP
- `mcp-market-intelligence-hub.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-market-intelligence-hub.state.events.>` - Todos os eventos de estado
- `mcp-market-intelligence-hub.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-market-intelligence-hub.state.events.template` - Eventos relacionados a templates
- `mcp-market-intelligence-hub.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-market-intelligence-hub.state.cache.invalidate` - Invalidação de cache
- `mcp-market-intelligence-hub.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-market-intelligence-hub.mcp.generate` - Geração de projeto MCP
- `mcp-market-intelligence-hub.mcp.validate` - Validação de projeto MCP
- `mcp-market-intelligence-hub.mcp.deploy` - Deploy de projeto MCP
- `mcp-market-intelligence-hub.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-market-intelligence-hub.mcp.handlers.>` - Todos os handlers MCP
- `mcp-market-intelligence-hub.mcp.handlers.tools` - Handlers de tools
- `mcp-market-intelligence-hub.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-market-intelligence-hub.ai.chat` - Requisições de chat
- `mcp-market-intelligence-hub.ai.rag` - Operações de RAG
- `mcp-market-intelligence-hub.ai.memory` - Operações de memória
- `mcp-market-intelligence-hub.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-market-intelligence-hub.ai.models.>` - Operações com modelos
- `mcp-market-intelligence-hub.ai.models.load` - Carregamento de modelo
- `mcp-market-intelligence-hub.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-market-intelligence-hub.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-market-intelligence-hub.infrastructure.storage.>` - Operações de storage
- `mcp-market-intelligence-hub.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-market-intelligence-hub.services.orchestration.>` - Operações de orquestração
- `mcp-market-intelligence-hub.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-market-intelligence-hub.monitoring.metrics.>` - Publicação de métricas
- `mcp-market-intelligence-hub.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-market-intelligence-hub.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-market-intelligence-hub.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-market-intelligence-hub.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-market-intelligence-hub.<componente>.<evento>` ou `mcp-market-intelligence-hub.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-market-intelligence-hub-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-market-intelligence-hub.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-market-intelligence-hub.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-market-intelligence-hub.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-market-intelligence-hub.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

