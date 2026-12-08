# Smart Budgeting API — Assistente Financeiro com Spring AI

[![Java](https://img.shields.io/badge/Java-25-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring AI](https://img.shields.io/badge/Spring%20AI-2.0.0--M4-blue.svg)](https://docs.spring.io/spring-ai/reference/index.html)
[![Groq](https://img.shields.io/badge/Groq-gpt--oss--120b%20%2B%20Whisper%20v3-purple.svg)](https://groq.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

API REST e dashboard web de gestão financeira pessoal construídos em **Java 25**, **Spring Boot 4** e **Spring AI 2.0**, estruturados em **Clean Architecture** e **Domain-Driven Design (DDD)**. A aplicação interpreta comandos de **voz** e **texto** em linguagem natural e executa operações determinísticas de negócio via **Tool Calling (`@Tool`)** com memória conversacional persistida em **MySQL 9**.

---

## Visão Geral e Fluxo

1. **Entrada multimodal:** o usuário fala pelo microfone na interface web (`MediaRecorder` -> `POST /api/v1/assistant/voice`), envia um arquivo de áudio (`POST /api/v1/assistant/audio`) ou digita no chat (`POST /api/v1/assistant/chat`).
2. **Transcrição e interpretação:** áudios são transcritos em português com **Whisper Large v3** via Groq e interpretados pelo modelo **`openai/gpt-oss-120b`** (`temperature=0.1`).
3. **Execução determinística (`@Tool`):** o LLM não inventa valores nem calcula saldos no texto; ele aciona casos de uso reais da camada de aplicação para registrar, listar, consolidar balanço ou estornar transações no MySQL.
4. **Memória persistente:** o contexto da conversa (`conversationId`) é mantido por janela de 20 mensagens via `MessageWindowChatMemory` respaldado por `JpaChatMemoryRepository` na tabela `chat_messages`.
5. **Visualização em tempo real:** o dashboard exibe saldo líquido, receitas, despesas, histórico recente e gráficos interativos (Chart.js).

---

## Arquitetura em Camadas

O domínio (`dio.budgeting.domain`) permanece isolado de Spring, JPA e SDKs de IA; todas as dependências apontam de `infrastructure` para `application` e `domain`. O detalhamento completo de pacotes, invariantes e fluxos está em [docs/arquitetura.md](./docs/arquitetura.md).

```mermaid
flowchart TD
    subgraph Infrastructure ["Infraestrutura"]
        UI["Dashboard Web + Chart.js"] --> AC["AssistantController (/api/v1/assistant)"]
        UI --> TC["TransactionController (/api/v1/transactions)"]
        SW["SpringDoc OpenAPI 3 / Swagger UI"]
        JPA_TX["JpaTransactionRepository"] --> DB[("MySQL 9.6")]
        JPA_MEM["JpaChatMemoryRepository"] --> DB
        AC --> STT["Groq Whisper Large v3"]
        AC --> LLM["Groq openai/gpt-oss-120b"]
        AC --> JPA_MEM
    end

    subgraph Application ["Aplicação (@Tool Use Cases)"]
        UC["Register · List · GetFinancialSummary · Delete"]
    end

    subgraph Domain ["Domínio Puro (DDD)"]
        MODEL["Transaction · TransactionId · Category · TransactionType"]
        PORT["TransactionRepository (Interface)"]
    end

    TC --> UC
    LLM -.->|"@Tool"| UC
    UC --> MODEL
    UC --> PORT
    JPA_TX -.->|Implementa| PORT
```

---

## Decisões Arquiteturais e Trade-offs

| Decisão | Motivação Técnica |
| :--- | :--- |
| **`@Tool` restrito à camada `application`** | Mantém `domain` em Java puro (sem dependência de Spring AI ou JPA), permitindo validar invariantes de negócio em testes unitários sem subir contexto Spring. |
| **Memória conversacional em MySQL (`JpaChatMemoryRepository`)** | Substitui armazenamento em RAM para preservar sessões entre reinicializações da aplicação e evitar estado preso em instância única. |
| **Cálculos financeiros em `BigDecimal` no backend** | Evita alucinação aritmética do LLM e erros de ponto flutuante em somatórios, percentuais por categoria e estornos. |
| **Erros padronizados com `ProblemDetail` (RFC 7807)** | `GlobalExceptionHandler` devolve payloads consistentes para violações de domínio (`DomainException`) e validação de entrada. |
| **Perfil `@Profile("demo")`** | Permite executar a aplicação e demonstrar fluxos sem depender de chamadas externas de transcrição. |

---

## Endpoints da API e Ferramentas de IA

Documentação interativa disponível em `http://localhost:8080/swagger-ui.html` (OpenAPI 3.1 em `/v3/api-docs`).

### Endpoints REST

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/v1/assistant/chat` | Conversa por texto com memória de sessão (`conversationId`) |
| `POST` | `/api/v1/assistant/voice` | Recebe áudio do microfone (`multipart/form-data`), transcreve via Whisper e devolve transcrição + resposta |
| `POST` | `/api/v1/assistant/audio` | Recebe arquivo de áudio (`m4a`, `mp3`, `wav`) e devolve resposta com headers de transcrição e sessão |
| `POST` | `/api/v1/transactions` | Registra manualmente uma receita (`INCOME`) ou despesa (`EXPENSE`) |
| `GET` | `/api/v1/transactions` | Lista transações com filtros opcionais por `category` e `type` |
| `GET` | `/api/v1/transactions/summary` | Retorna total de receitas, despesas, saldo líquido e distribuição por categoria |
| `DELETE` | `/api/v1/transactions/{id}` | Remove/estorna uma transação pelo UUID |

### Ferramentas (`@Tool`) expostas ao LLM
- `RegisterTransactionUseCase`: registra receitas e despesas validando compatibilidade entre tipo e 11 categorias (`SALARIO`, `INVESTIMENTOS`, `FREELANCE`, `ALIMENTACAO`, `MORADIA`, `TRANSPORTE`, `SAUDE`, `EDUCACAO`, `LAZER`, `OUTRAS_RECEITAS`, `OUTRAS_DESPESAS`).
- `GetFinancialSummaryUseCase`: consolida saldo líquido, totais e distribuição por categoria.
- `ListTransactionsUseCase`: consulta transações com filtro por categoria ou tipo.
- `DeleteTransactionUseCase`: executa estornos verificando existência prévia do registro.

---

## Capturas da Aplicação

### Dashboard Web e Gráficos Analíticos
![Dashboard Smart Budgeting API](./docs/prints/01-dashboard.png)

### Documentação Interativa (OpenAPI 3.1 / Swagger UI)
![Swagger UI Smart Budgeting API](./docs/prints/02-swagger-ui.png)

---

## Stack Técnica

- **Linguagem & Framework:** Java 25 (LTS), Spring Boot 4.0.5, Gradle 9.4
- **IA & Orquestração:** Spring AI 2.0.0-M4 (`ChatClient`, `TranscriptionModel`, `MessageChatMemoryAdvisor`, `@Tool`), Groq Cloud API (`openai/gpt-oss-120b` e `whisper-large-v3`)
- **Persistência (RDBMS):** MySQL 9.6 (Docker Compose), Spring Data JPA / Hibernate
- **Contratos & Frontend:** SpringDoc OpenAPI 3 / Swagger UI, HTML/CSS/JS modular com Chart.js e `MediaRecorder`
- **Testes:** JUnit 5, Mockito e Spring Boot Test

---

## Como Executar Localmente

### Pré-requisitos
- **Java 25**
- **Docker** e **Docker Compose**
- Chave gratuita da Groq em [console.groq.com/keys](https://console.groq.com/keys)

### 1. Subir o MySQL
```bash
docker compose up -d
```
O container expõe o banco `transaction` na porta `3307`.

### 2. Configurar variáveis de ambiente
```bash
cp .env.example .env
# PowerShell: Copy-Item .env.example .env
```
Preencha `GROQ_API_KEY` no arquivo `.env` (o modelo padrão é `openai/gpt-oss-120b`, configurável via `AI_CHAT_MODEL`).

### 3. Iniciar a aplicação
```bash
# Linux / macOS
./gradlew bootRun

# Windows PowerShell
.\gradlew.bat bootRun
```
*(Para execução em modo demonstração com transcrição simulada: `./gradlew bootRun --args="--spring.profiles.active=demo"`.)*

### 4. Testar via interface ou `curl`
- Dashboard Web: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

```bash
curl -X POST "http://localhost:8080/api/v1/assistant/chat" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Paguei 200 reais na conta de luz e internet.",
    "conversationId": "sessao-local-1"
  }'
```

---

## Testes Automatizados

```bash
./gradlew test
# Windows: .\gradlew.bat test
```

A suíte executa **11 testes unitários** de forma isolada (sem rede externa nem MySQL):
- **`TransactionTest` (6 testes):** criação de receitas e despesas válidas, rejeição de valor zero/negativo, descrição vazia/nula, validação de incompatibilidade entre `Category` e `TransactionType`, e reconstituição de entidade existente.
- **`ApplicationUseCasesTest` (5 testes com Mockito):** registro de transação, cálculo de balanço e distribuição por categoria, filtragem por categoria, remoção bem-sucedida e lançamento de `DomainException` ao tentar remover ID inexistente.

---

## Próximos Passos

- Consultas e filtros temporais em linguagem natural (por mês, semana e período customizado) com série temporal no dashboard.
- Autenticação com Spring Security + JWT e isolamento multiusuário.
- Testes de integração com Testcontainers (MySQL) validando persistência JPA e endpoints HTTP.
- Importação de extratos `.CSV`/`.OFX` e exportação de relatórios.

---

## Contexto e Licença

Projeto evoluído a partir do módulo `05-spring-ai` da trilha Java com Inteligência Artificial (DIO), expandido com Clean Architecture/DDD, suporte a receitas/despesas, 4 ferramentas `@Tool`, memória persistente em MySQL, dashboard analítico e integração gratuita via Groq.

Distribuído sob a licença MIT — veja [LICENSE](./LICENSE).
