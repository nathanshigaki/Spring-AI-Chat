# Arquitetura Técnica — Smart Budgeting API

Documentação da arquitetura implementada na **Smart Budgeting API** (Java 25, Spring Boot 4 e Spring AI 2.0), estruturada em **Clean Architecture** e **Domain-Driven Design (DDD)**.

---

## 1. Arquitetura em Camadas

O fluxo de dependências aponta exclusivamente de fora para dentro (`infrastructure` -> `application` -> `domain`). O domínio não depende de Spring, JPA ou SDKs de IA.

```mermaid
flowchart TD
    subgraph Infrastructure ["Infraestrutura (dio.budgeting.infrastructure)"]
        direction TB
        subgraph Inbound ["Adaptadores de Entrada"]
            UI["Dashboard Web (HTML/CSS/JS + Chart.js + MediaRecorder)"]
            AC["AssistantController (/api/v1/assistant)"]
            TC["TransactionController (/api/v1/transactions)"]
            SW["SpringDoc OpenAPI 3 / Swagger UI"]
            EX["GlobalExceptionHandler (RFC 7807 ProblemDetail)"]
        end

        subgraph Outbound ["Adaptadores de Saída"]
            JPA_TX["JpaTransactionRepository (Spring Data JPA)"]
            JPA_MEM["JpaChatMemoryRepository (MessageWindowChatMemory)"]
            DB[("MySQL 9.6 (Docker Compose)")]
            GROQ_STT["Groq Whisper Large v3 (TranscriptionModel)"]
            GROQ_LLM["Groq openai/gpt-oss-120b (ChatClient + Tool Calling)"]
        end
    end

    subgraph Application ["Aplicação (dio.budgeting.application)"]
        direction TB
        UC1["RegisterTransactionUseCase (@Tool)"]
        UC2["GetFinancialSummaryUseCase (@Tool)"]
        UC3["ListTransactionsUseCase (@Tool)"]
        UC4["DeleteTransactionUseCase (@Tool)"]
        DTO["DTOs Imutáveis (Java Records)"]
    end

    subgraph Domain ["Domínio Puro (dio.budgeting.domain)"]
        direction TB
        REPO["TransactionRepository (Interface)"]
        AGG["Transaction (Entidade Raiz + Invariantes)"]
        VO["TransactionId · TransactionType · Category · DomainException"]
    end

    UI --> AC
    UI --> TC
    AC --> GROQ_STT
    AC --> GROQ_LLM
    AC --> JPA_MEM
    TC --> UC1
    TC --> UC2
    TC --> UC3
    TC --> UC4
    GROQ_LLM -.->|Invoca @Tool| UC1
    GROQ_LLM -.->|Invoca @Tool| UC2
    GROQ_LLM -.->|Invoca @Tool| UC3
    GROQ_LLM -.->|Invoca @Tool| UC4
    UC1 --> REPO
    UC2 --> REPO
    UC3 --> REPO
    UC4 --> REPO
    UC1 --> AGG
    JPA_TX -.->|Implementa| REPO
    JPA_TX --> DB
    JPA_MEM --> DB
```

---

## 2. Estrutura de Pacotes

```text
src/main/java/dio/budgeting/
├── BudgetingApplication.java
├── domain/
│   ├── exception/DomainException.java
│   ├── model/
│   │   ├── Category.java                # 11 categorias (4 receitas + 7 despesas)
│   │   ├── Transaction.java             # Aggregate Root com validação de invariantes
│   │   ├── TransactionId.java           # Value Object tipado (UUID)
│   │   └── TransactionType.java         # INCOME | EXPENSE
│   └── repository/
│       └── TransactionRepository.java   # Porta de persistência independente de JPA
├── application/
│   ├── dto/                             # Records: RegisterTransactionInput, TransactionOutput, FinancialSummaryOutput
│   └── usecase/
│       ├── RegisterTransactionUseCase.java
│       ├── GetFinancialSummaryUseCase.java
│       ├── ListTransactionsUseCase.java
│       └── DeleteTransactionUseCase.java
└── infrastructure/
    ├── config/
    │   ├── SpringAiConfig.java          # ChatClient, @Tool registration e MessageWindowChatMemory (20 msgs)
    │   ├── OpenApiConfig.java           # Metadados OpenAPI 3 / Swagger UI
    │   └── DemoProfileConfig.java       # Profile @Profile("demo") para transcrição simulada offline
    ├── http/
    │   ├── AssistantController.java     # /api/v1/assistant/{chat,voice,audio}
    │   ├── TransactionController.java   # /api/v1/transactions e /summary
    │   ├── dto/                         # Contratos HTTP com Bean Validation
    │   └── handler/GlobalExceptionHandler.java
    └── persistence/
        ├── entity/                      # TransactionEntity e ChatMessageEntity
        └── repository/                  # JpaTransactionRepository e JpaChatMemoryRepository
```

---

## 3. Modelo de Domínio (DDD)

- **`Transaction` (Entidade Raiz):** concentra todas as invariantes no factory method `Transaction.create(...)`, lançando `DomainException` imediatamente em caso de violação:
  - `description` não pode ser nula nem vazia;
  - `amount` (`BigDecimal`) precisa ser estritamente maior que zero;
  - `category` deve ser compatível com `type` (ex.: `SALARIO` só é aceito para `INCOME`; `ALIMENTACAO` só é aceito para `EXPENSE`).
- **`Transaction.reconstitute(...)`:** usado apenas pela camada de persistência para reconstruir transações já gravadas preservando `TransactionId` e `createdAt`.
- **Categorias suportadas:**
  - *Receitas (`INCOME`):* `SALARIO`, `INVESTIMENTOS`, `FREELANCE`, `OUTRAS_RECEITAS`.
  - *Despesas (`EXPENSE`):* `ALIMENTACAO`, `MORADIA`, `TRANSPORTE`, `SAUDE`, `EDUCACAO`, `LAZER`, `OUTRAS_DESPESAS`.

---

## 4. Integração com IA, Tool Calling e Memória

- **Provedor compatível com OpenAI:** Groq Cloud (`https://api.groq.com/openai`), configurável via variáveis de ambiente (`AI_BASE_URL`, `GROQ_API_KEY`, `AI_CHAT_MODEL`, `AI_AUDIO_MODEL`).
- **Modelo de Chat e Tool Calling:** `openai/gpt-oss-120b` com `temperature=0.1` para reduzir variabilidade na escolha de ferramentas e extração de valores financeiros.
- **Transcrição de Áudio (STT):** `whisper-large-v3` configurado para português brasileiro (`language=pt`, `temperature=0`).
- **Prompt de Sistema:** armazenado em `src/main/resources/prompts/system-message.st` e injetado como `defaultSystem` no `ChatClient`.
- **Memória Persistente:** `SpringAiConfig` registra `MessageWindowChatMemory` com janela de **20 mensagens** apoiado em `JpaChatMemoryRepository`, persistindo o histórico por `conversationId` na tabela `chat_messages` do MySQL.
- **Execução Determinística:** o LLM apenas interpreta a intenção e invoca as 4 anotações `@Tool` nos casos de uso; cálculos de balanço, validações de categoria e operações SQL acontecem integralmente em Java.

---

## 5. Decisões Arquiteturais e Trade-offs

| Decisão | Alternativa Descartada | Justificativa |
| :--- | :--- | :--- |
| `@Tool` apenas na camada `application` | Anotar entidades de domínio ou controllers | Mantém `domain` 100% livre de dependências do Spring AI e permite testar regras sem subir contexto Spring. |
| Memória de chat em MySQL (`JpaChatMemoryRepository`) | `InMemoryChatMemoryRepository` | Evita perda de contexto entre reinicializações da JVM e permite escalar instâncias sem estado preso em RAM. |
| Cálculos de saldo em `BigDecimal` no Java | Deixar o LLM somar valores no texto | Elimina alucinação aritmética e erros de ponto flutuante em somas e estornos. |
| Respostas de erro via `ProblemDetail` (RFC 7807) | Exceções cruas ou mapas ad-hoc | Padroniza contratos de erro HTTP entre o frontend, Swagger UI e clientes externos. |
| Perfil `@Profile("demo")` | Acoplar chaves obrigatórias em qualquer execução | Permite validar a UI e o fluxo de voz em demonstrações sem consumir API de transcrição. |

---

## 6. Estratégia de Testes

Os testes rodam com `./gradlew test` sem depender de rede externa nem de MySQL ativo:

- **`TransactionTest` (6 testes):** valida criação de despesas e receitas, rejeição de valor zero/negativo, descrição em branco/nula, incompatibilidade entre `Category` e `TransactionType`, e reconstituição de entidade existente.
- **`ApplicationUseCasesTest` (5 testes com Mockito):** valida `RegisterTransactionUseCase`, cálculo completo de balanço e distribuição por categoria em `GetFinancialSummaryUseCase`, filtragem em `ListTransactionsUseCase`, e remoção / exceção de inexistência em `DeleteTransactionUseCase`.
