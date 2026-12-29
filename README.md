<div align="center">

# Dark Safe (DarkSafe)

### Plataforma Fintech de Liquidação Digital, Orquestração Multi-Gateway Pix/DePix, Ledger de Partidas Dobradas e Tesouraria Automatizada com Privacidade

[![Status](https://img.shields.io/badge/Status-100%25%20Conclu%C3%ADdo%20%7C%20Em%20Produ%C3%A7%C3%A3o-10B981?style=for-the-badge)](./README.md)
[![NDA](https://img.shields.io/badge/Contrato-Freelance%20NDA%20(Docs%20Only)-DC2626?style=for-the-badge)](./LICENSE-NDA.md)
[![Next.js](https://img.shields.io/badge/Next.js-15%20App%20Router-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Prisma](https://img.shields.io/badge/Prisma%20ORM-6.x-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![Security](https://img.shields.io/badge/Vault-AES--256--GCM%20%2B%20TOTP%202FA-7C3AED?style=for-the-badge&logo=letsencrypt&logoColor=white)](./docs/SECURITY_AND_NDA.md)
[![Docker](https://img.shields.io/badge/Docker-Isolated%20Privacy%20Nodes-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./docs/ARCHITECTURE.md)

</div>

---

> [!IMPORTANT]
> **AVISO DE CONFIDENCIALIDADE (FREELANCE NDA — DOCUMENTATION-ONLY PORTFOLIO)**
>
> O projeto **Dark Safe** foi desenvolvido integralmente sob contrato de **desenvolvimento Freelance (Full-Stack & FinTech Systems Engineering)** protegido por **Contrato de Sigilo (NDA)**. Por razões legais e de segurança operacional, **nenhum código-fonte proprietário, chave privada, seed criptográfica, token de gateway, endpoint produtivo ou dado financeiro real é exposto neste repositório**.
>
> Esta documentação tem caráter exclusivamente arquitetural e de portfólio técnico, apresentando fielmente o desenho de sistemas, invariantes contábeis, máquinas de estados, postura de segurança e decisões de engenharia entregues em produção. Consulte [LICENSE-NDA.md](./LICENSE-NDA.md) e [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md) para detalhes completos de conformidade.

---

## Sumário Executivo

O **Dark Safe** é uma plataforma fintech de infraestrutura financeira e liquidação digital projetada para operar com **alta integridade contábil**, **resiliência multi-gateway** e **privacidade operacional em nível de rede e tesouraria**. A solução unifica em uma única arquitetura full-stack tipada:

1. **Orquestração Multi-Gateway Pix / DePix** por meio de um *Adapter Pattern* plugável (`pix2depix`, `depixapp`, `flipdepix`), com roteamento configurável, fallback automático, geração de QR Code *Pix Copia e Cola* e processamento assíncrono de webhooks com validação de assinatura e idempotência estrita.
2. **Ledger Atômico de Partidas Dobradas (Double-Entry Accounting)** modelado via Prisma ORM, garantindo rastreabilidade matemática imutável de cada centavo movimentado (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`) com cálculo consistente de saldo corrente (`balanceAfter`) por operação.
3. **Motor de Tesouraria Automatizado (`treasuryWorker`)** embutido via *Next.js Instrumentation Hook*, conduzindo uma máquina de estados determinística para conversão multi-etapa de liquidez (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`), integrando serviços especializados (`LiquidWalletService`, `SideSwapService` via WebSocket, `TrocadorService` e `MoneroRpcService` roteado via Tor SOCKS5).
4. **Gestão de Saques P2P com Fluxo de Escrow (`WithdrawalRequest`)** suportando estados auditáveis (`PENDING`, `IN_P2P_ESCROW`, `PAID`, `REJECTED`) e múltiplos canais de liquidação (`ROBOSATS`, `RETOSWAP`, `OTC_MANUAL`).
5. **Segurança Criptográfica e Cofre Interno** baseado em cifragem autenticada **AES-256-GCM** com `iv` e `authTag` exclusivos por registro, sessões JWT Edge-compatible (`jose`), senhas com `bcryptjs`, **2FA TOTP**, controle de acesso baseado em papéis (**RBAC**: `ADMIN` vs `USER`/Operador) e trilha de auditoria imutável (`AuditLog`).
6. **Ecossistema Operacional Completo**: Modo **Sandbox / Simulação Integrado** para testes ponta a ponta sem fundos reais, API externa autenticada para **Bots de Operadores (ex.: Telegram)** e topologia Docker com rede isolada (`darksafe-net`) e perfil opcional de nós de privacidade (`darksafe-tor` e `darksafe-monero-rpc`).

### Status Atual do Projeto

| Dimensão | Status | Observações de Engenharia |
| :--- | :--- | :--- |
| **Entrega & Produção** | **100% Concluído e Operacional** | Plataforma entregue em ambiente produtivo estável, com empacotamento automatizado de releases (`pack-release.ps1` / `pack-release.sh`). |
| **Arquitetura & Modularidade** | **Pronta para Evolução Contínua** | Desacoplamento via adaptadores, serviços de domínio e máquinas de estados permite adicionar novos gateways e rotas de liquidez sem refatoração estrutural. |
| **Manutenção & Segurança** | **Evolução Preventiva Ativa** | Desenhada para manutenção preventiva, otimizações contínuas de tesouraria, ajustes de slippage/roteamento e endurecimento constante de segurança. |
| **Documentação de Portfólio** | **Completa e Sanitizada (NDA)** | Cobertura integral de arquitetura ([ARCHITECTURE.md](./docs/ARCHITECTURE.md)) e segurança ([SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md)). |

---

## Índice de Navegação

- [1. Contexto Fintech e Visão Arquitetural](#1-contexto-fintech-e-visão-arquitetural)
- [2. Arquitetura Completa do Sistema](#2-arquitetura-completa-do-sistema)
  - [2.1 Topologia de Alto Nível](#21-topologia-de-alto-nível)
  - [2.2 Fluxo Ponta a Ponta de Liquidação e Tesouraria](#22-fluxo-ponta-a-ponta-de-liquidação-e-tesouraria)
  - [2.3 Modelagem Relacional e Ledger Contábil (ER Diagram)](#23-modelagem-relacional-e-ledger-contábil-er-diagram)
  - [2.4 Máquinas de Estados de Domínio](#24-máquinas-de-estados-de-domínio)
- [3. Matriz de Stack Tecnológica e Linguagens](#3-matriz-de-stack-tecnológica-e-linguagens)
- [4. Mergulho Profundo nos Módulos Funcionais e Financeiros](#4-mergulho-profundo-nos-módulos-funcionais-e-financeiros)
  - [4.1 Orquestração Multi-Gateway Pix/DePix](#41-orquestração-multi-gateway-pixdepix)
  - [4.2 Ledger Atômico de Partidas Dobradas](#42-ledger-atômico-de-partidas-dobradas)
  - [4.3 Motor de Tesouraria Automatizado (`treasuryWorker`)](#43-motor-de-tesouraria-automatizado-treasuryworker)
  - [4.4 Gestão de Saques P2P e Escrow (`WithdrawalRequest`)](#44-gestão-de-saques-p2p-e-escrow-withdrawalrequest)
  - [4.5 Painéis Administrativo e de Operadores](#45-painéis-administrativo-e-de-operadores)
  - [4.6 Integração para Bots e API Externa](#46-integração-para-bots-e-api-externa)
  - [4.7 Cofre Criptográfico de Credenciais (`PlatformCredential` & `SystemConfig`)](#47-cofre-criptográfico-de-credenciais-platformcredential--systemconfig)
  - [4.8 Modo Sandbox e Simulação Integrada](#48-modo-sandbox-e-simulação-integrada)
- [5. Contratos Conceituais de API e Webhooks](#5-contratos-conceituais-de-api-e-webhooks)
- [6. Arquitetura de Segurança e Criptografia](#6-arquitetura-de-segurança-e-criptografia)
- [7. Topologia Docker, Nós de Privacidade e DevOps](#7-topologia-docker-nós-de-privacidade-e-devops)
- [8. Estratégia de QA, Integridade Financeira e Reconciliação](#8-estratégia-de-qa-integridade-financeira-e-reconciliação)
- [9. Desafios de Engenharia e Soluções Aplicadas](#9-desafios-de-engenharia-e-soluções-aplicadas)
- [10. Changelog de Evolução Contínua (v1.0.0 a v2.4.0) e Roadmap](#10-changelog-de-evolução-contínua-v100-a-v240-e-roadmap)
- [11. Documentação Complementar e Contato](#11-documentação-complementar-e-contato)

---

## 1. Contexto Fintech e Visão Arquitetural

Sistemas modernos de liquidação digital baseados em pagamentos instantâneos (Pix) combinados com trilhos programáveis de ativos digitais (Liquid Network / DePix / L-BTC e redes focadas em privacidade como Monero) enfrentam quatro desafios estruturais críticos que arquiteturas web convencionais falham em resolver:

1. **Dependência de Provedor Único (Single Point of Failure em Gateways):** Gateways Pix/DePix sofrem variações de liquidez, janelas de manutenção e alterações de limites operacionais. Acoplar a aplicação a um único provedor paralisa toda a operação de recebimento.
2. **Inconsistência Contábil sob Concorrência:** Webhooks duplicados, retentativas de rede e solicitações simultâneas de saque podem causar *double-spending* interno ou corrupção de saldos se o sistema depender apenas de colunas mutáveis (`balance += amount`) sem um livro-razão atômico de partidas dobradas.
3. **Complexidade de Tesouraria Multi-Etapa (Multi-Hop Settlement):** Converter recebimentos em DePix para L-BTC, roteá-los para XMR e disponibilizar liquidez para liquidação P2P envolve múltiplos protocolos assíncronos (HTTP REST, WebSockets de liquidez, RPCs de carteiras e proxies Tor). Sem uma máquina de estados persistente e idempotente, qualquer queda de processo deixa fundos em estados ambíguos.
4. **Exposição de Segredos e Metadados de Rede:** Armazenar chaves de gateways, tokens RPC ou credenciais P2P em texto plano no banco de dados ou trafegar chamadas RPC de carteira sem isolamento de rede cria vetores graves de comprometimento.

### Pilares Arquiteturais do Dark Safe

Para endereçar esses desafios de forma definitiva, a engenharia do **Dark Safe** foi estruturada sobre seis pilares fundamentais:

| Pilar | Implementação no Dark Safe | Benefício Direto em Produção |
| :--- | :--- | :--- |
| **Integridade Contábil Absoluta** | Ledger de partidas dobradas (`LedgerEntry`) com transações atômicas e snapshot `balanceAfter`. | Reconciliação determinística; impossibilidade estrutural de saldos "fantasma". |
| **Desacoplamento de Provedores** | *Adapter Pattern* para `pix2depix`, `depixapp` e `flipdepix` com interface unificada. | Troca ou ativação de fallback de gateway em segundos via painel administrativo. |
| **Tesouraria Resiliente a Falhas** | `treasuryWorker` dirigido por Máquina de Estados Finita (FSM) persistida em banco. | Recuperação automática após reinicializações de container sem duplicar swaps. |
| **Privacidade por Design (Network-Level)** | Containers isolados (`darksafe-tor`, `darksafe-monero-rpc`) na rede privada `darksafe-net` e roteamento via `socks-proxy-agent`. | Desacoplamento de metadados de IP e isolamento estrito de superfícies RPC. |
| **Criptografia Autenticada em Repouso** | Cofre interno AES-256-GCM (`iv` + `authTag` únicos por segredo) para `SystemConfig` e `PlatformCredential`. | Proteção contra vazamento de dumps SQL e detecção imediata de adulteração (*tampering*). |
| **Operabilidade & Testabilidade Segura** | Modo Sandbox integrado + Healthcheck `/api/health` + `AuditLog` imutável. | Homologação completa de fluxos financeiros sem risco de perda de fundos reais. |

---
## 2. Arquitetura Completa do Sistema

A arquitetura do **Dark Safe** foi concebida como um **monolito modular full-stack de alta coesão**, combinando a agilidade operacional de uma única unidade de deploy containerizada com fronteiras internas rigorosas entre camadas de apresentação, autenticação na borda (*Edge Middleware*), orquestração de gateways, contabilidade atômica e motor assíncrono de tesouraria.

### 2.1 Topologia de Alto Nível

O diagrama abaixo representa o ecossistema completo do **Dark Safe**, evidenciando o fluxo entre clientes humanos/bots, gateways Pix/DePix, camadas internas da aplicação, banco relacional auditável e a malha isolada de privacidade (`privacy-nodes`).

```mermaid
flowchart TB
    subgraph Clients["Clientes e Integrações"]
        ADMIN["Admin Web UI\n(RBAC: ADMIN + 2FA TOTP)"]
        USER["Operador Web UI\n(RBAC: USER + 2FA TOTP)"]
        BOT["Bots Externos\n(Telegram / Automação via API Token)"]
        PAYER["Pagador Pix\n(QR Code / Copia e Cola)"]
    end

    subgraph Edge["Camada de Borda e Transporte"]
        TLS["Reverse Proxy TLS 1.3"]
        MW["Next.js 15 Edge Middleware\n(JWT jose + RBAC + 2FA Guard)"]
    end

    subgraph Core["Dark Safe Core Container (darksafe-app)"]
        API["REST API & Webhook Handlers\n(Zod Validation + Idempotency)"]
        GW_ADAPTER["Multi-Gateway Adapter Engine\n(pix2depix | depixapp | flipdepix)"]
        LEDGER["Atomic Double-Entry Ledger\n(LedgerEntry + balanceAfter)"]
        VAULT["AES-256-GCM Crypto Vault\n(src/lib/crypto.ts)"]
        SANDBOX["Integrated Sandbox Simulator"]
        WORKER["treasuryWorker\n(Next.js Instrumentation Hook)"]
        AUDIT["Immutable AuditLog Service"]
    end

    subgraph Persistence["Persistência Relacional"]
        DB[("Prisma ORM 6\nSQLite WAL / PostgreSQL")]
    end

    subgraph PrivacyNet["Rede Isolada: darksafe-net (Profile: privacy-nodes)"]
        TOR["darksafe-tor\n(Tor SOCKS5 Proxy)"]
        XMR["darksafe-monero-rpc\n(Monero Wallet RPC)"]
    end

    subgraph External["Ecossistema Financeiro Externo"]
        PIX_GW["Gateways Pix/DePix"]
        LIQUID["LiquidWalletService\n(DePix / L-BTC)"]
        SIDESWAP["SideSwapService\n(WebSocket ws)"]
        TROCADOR["TrocadorService\n(HTTP Swap Aggregator)"]
        P2P["Canais P2P Escrow\n(ROBOSATS | RETOSWAP | OTC_MANUAL)"]
    end

    ADMIN --> TLS
    USER --> TLS
    BOT --> TLS
    TLS --> MW --> API

    PAYER -->|"Pagamento Pix"| PIX_GW
    PIX_GW -->|"Webhook Assinado (/api/webhooks/*)"| API

    API --> GW_ADAPTER --> PIX_GW
    API --> LEDGER --> DB
    API --> VAULT --> DB
    API --> SANDBOX
    API --> AUDIT --> DB

    WORKER --> DB
    WORKER --> VAULT
    WORKER --> LIQUID
    WORKER --> SIDESWAP
    WORKER -->|"via socks-proxy-agent"| TOR
    TOR --> TROCADOR
    WORKER --> XMR
    XMR -->|"Outbound Privado"| TOR
    ADMIN -.->|"Liquidação P2P"| P2P
```

### 2.2 Fluxo Ponta a Ponta de Liquidação e Tesouraria

O diagrama de sequência a seguir detalha o ciclo de vida completo desde a criação de uma cobrança Pix por um operador (ou via bot), passando pela confirmação assíncrona via webhook, lançamento atômico no ledger de partidas dobradas, execução automatizada do pipeline de tesouraria (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`) e liquidação final de um saque P2P.

```mermaid
sequenceDiagram
    autonumber
    participant OP as Operador / Bot API
    participant API as Dark Safe API (Next.js 15)
    participant GW as Gateway Adapter (pix2depix/depixapp/flipdepix)
    participant DB as Prisma DB (Atomic Ledger)
    participant TW as treasuryWorker (FSM)
    participant SS as SideSwapService (WS)
    participant TR as Trocador + MoneroRpc (via Tor)
    participant ADM as Admin (P2P Escrow)

    OP->>API: POST /api/charges (valor, referência)
    API->>API: Valida JWT ou Bot API Token + Zod Schema
    API->>GW: createCharge(amount, metadata)
    GW-->>API: { externalId, qrCodePix, expiresAt }
    API->>DB: Persiste Charge (status: PENDING) + AuditLog
    API-->>OP: 201 Created (QR Code Pix Copia e Cola)

    Note over GW,API: Pagador realiza Pix no banco — Gateway dispara Webhook

    GW->>API: POST /api/webhooks/{provider} (payload + signature)
    API->>API: Verifica Assinatura + Schema Zod + Idempotência
    API->>DB: Transação ACID: Charge -> PAID + LedgerEntry (COMMISSION_CREDIT, balanceAfter) + Enfileira TreasurySwap
    API-->>GW: 200 OK (ACK Idempotente)

    loop Ciclo Assíncrono do treasuryWorker
        TW->>DB: Busca TreasurySwap pendente com lock lógico
        TW->>SS: Etapa 1 (DEPIX_TO_LBTC) via WebSocket ws
        SS-->>TW: L-BTC confirmado na LiquidWalletService
        TW->>DB: Atualiza etapa -> LBTC_TO_XMR
        TW->>TR: Etapa 2 (LBTC_TO_XMR) roteado via Tor SOCKS5
        TR-->>TW: XMR recebido no darksafe-monero-rpc
        TW->>DB: Atualiza etapa -> XMR_TO_LIQUIDITY -> COMPLETED
    end

    OP->>API: POST /api/withdrawals (valor, canal P2P)
    API->>DB: Transação ACID: Valida saldo + LedgerEntry (WITHDRAWAL_DEBIT, balanceAfter) + WithdrawalRequest (PENDING)
    ADM->>API: Move saque para IN_P2P_ESCROW (ROBOSATS/RETOSWAP/OTC_MANUAL)
    ADM->>API: Confirma liquidação -> PAID + AuditLog imutável
```

### 2.3 Modelagem Relacional e Ledger Contábil (ER Diagram)

A modelagem de dados via **Prisma ORM 6** (compatível tanto com SQLite em modo WAL para implantações enxutas quanto com PostgreSQL para alta concorrência) centraliza a rastreabilidade financeira em nove entidades principais, mantendo separação estrita entre dados transacionais, contabilidade imutável, cofres cifrados e auditoria.

```mermaid
erDiagram
    User ||--o{ Charge : "cria cobranças"
    User ||--o{ LedgerEntry : "possui razão contábil"
    User ||--o{ WithdrawalRequest : "solicita saques"
    User ||--o{ AuditLog : "executa ações auditadas"
    Plan ||--o{ User : "define taxas e limites"
    Charge ||--o| TreasurySwap : "origina swap de tesouraria"
    Charge ||--o| LedgerEntry : "gera crédito de comissão"
    WithdrawalRequest ||--o| LedgerEntry : "gera débito de saque"

    User {
        string id PK
        string email UK
        string passwordHash "bcryptjs"
        string role "ADMIN | USER"
        boolean twoFactorEnabled
        string twoFactorSecretEnc "AES-256-GCM"
        string apiTokenHash "SHA-256 lookup"
        string apiTokenEnc "AES-256-GCM"
        string planId FK
        datetime createdAt
    }

    Plan {
        string id PK
        string name UK
        decimal commissionRate "Percentual de comissão"
        decimal fixedFee "Taxa fixa opcional"
        decimal minWithdrawal
        boolean active
    }

    Charge {
        string id PK
        string userId FK
        string gateway "pix2depix | depixapp | flipdepix"
        string externalId UK
        decimal amountBrl
        decimal netAmount
        string status "PENDING | PAID | EXPIRED | FAILED"
        string pixCopiaECola
        boolean isSandbox
        datetime paidAt
        datetime createdAt
    }

    LedgerEntry {
        string id PK
        string userId FK
        string type "COMMISSION_CREDIT | WITHDRAWAL_DEBIT | MANUAL_ADJUSTMENT"
        decimal amount "Positivo ou Negativo"
        decimal balanceAfter "Snapshot atômico pós-lançamento"
        string referenceId "ChargeId ou WithdrawalId"
        string description
        datetime createdAt
    }

    TreasurySwap {
        string id PK
        string chargeId FK
        string stage "DEPIX_TO_LBTC | LBTC_TO_XMR | XMR_TO_LIQUIDITY"
        string status "QUEUED | PROCESSING | COMPLETED | FAILED"
        decimal inputAmount
        decimal outputAmount
        string providerRef "SideSwap / Trocador ID"
        int retryCount
        datetime updatedAt
    }

    WithdrawalRequest {
        string id PK
        string userId FK
        decimal amount
        string channel "ROBOSATS | RETOSWAP | OTC_MANUAL"
        string status "PENDING | IN_P2P_ESCROW | PAID | REJECTED"
        string escrowReference
        string destinationInfoEnc "AES-256-GCM"
        datetime processedAt
    }

    SystemConfig {
        string id PK
        string key UK
        string valueEnc "AES-256-GCM Ciphertext"
        string iv "Unique Initialization Vector"
        string authTag "GCM Authentication Tag"
        boolean isSecret
        datetime updatedAt
    }

    PlatformCredential {
        string id PK
        string name
        string category "CARTEIRA | GATEWAY | PRIVACIDADE | P2P"
        string payloadEnc "AES-256-GCM Ciphertext"
        string iv "Unique Initialization Vector"
        string authTag "GCM Authentication Tag"
        datetime rotatedAt
    }

    AuditLog {
        string id PK
        string actorId FK
        string action "EVENT_TYPE"
        string entityType
        string entityId
        json metadata
        string ipAddress
        datetime createdAt
    }
```

### 2.4 Máquinas de Estados de Domínio

Para eliminar estados inválidos e garantir recuperação determinística após reinicializações de container ou falhas de rede, os três fluxos financeiros críticos do **Dark Safe** são modelados como Máquinas de Estados Finitas (FSM).

#### Máquina de Estados do Pipeline de Tesouraria (`TreasurySwap`)

```mermaid
stateDiagram-v2
    [*] --> QUEUED : Cobrança Pix confirmada (Webhook ACID)
    QUEUED --> DEPIX_TO_LBTC : treasuryWorker adquire lock lógico
    DEPIX_TO_LBTC --> LBTC_TO_XMR : SideSwap WS confirma L-BTC na LiquidWallet
    DEPIX_TO_LBTC --> RETRY_WAIT : Timeout WS / Liquidez temporária
    LBTC_TO_XMR --> XMR_TO_LIQUIDITY : Trocador + MoneroRpc (Tor) confirmam XMR
    LBTC_TO_XMR --> RETRY_WAIT : Latência Tor / Aguardando confirmações
    XMR_TO_LIQUIDITY --> COMPLETED : Liquidez consolidada para cobertura P2P
    RETRY_WAIT --> DEPIX_TO_LBTC : Backoff exponencial (etapa 1)
    RETRY_WAIT --> LBTC_TO_XMR : Backoff exponencial (etapa 2)
    RETRY_WAIT --> FAILED : Limite máximo de retentativas (Alerta Admin)
    FAILED --> QUEUED : Reprocessamento manual auditado (ADMIN)
    COMPLETED --> [*]
```

#### Máquina de Estados de Saques P2P (`WithdrawalRequest`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Operador solicita saque (Débito atômico no Ledger)
    PENDING --> IN_P2P_ESCROW : Admin aloca ordem (ROBOSATS | RETOSWAP | OTC_MANUAL)
    PENDING --> REJECTED : Recusa administrativa (Estorno atômico no Ledger)
    IN_P2P_ESCROW --> PAID : Liquidação P2P confirmada + AuditLog
    IN_P2P_ESCROW --> REJECTED : Escrow cancelado / disputado (Estorno atômico)
    PAID --> [*]
    REJECTED --> [*]
```

---
## 3. Matriz de Stack Tecnológica e Linguagens

A seleção tecnológica do **Dark Safe** priorizou **segurança de tipos ponta a ponta**, **ecossistema criptográfico nativo e auditado**, **alta produtividade de engenharia full-stack** e **portabilidade operacional via containers**.

### 3.1 Linguagens de Programação e Automação

| Linguagem | Papel no Projeto | Escopo de Utilização |
| :--- | :--- | :--- |
| **TypeScript 5.8** | Linguagem Principal (Full-Stack) | 100% da camada de apresentação (React 19), Edge Middleware, Route Handlers, Gateway Adapters, Double-Entry Ledger, `treasuryWorker`, clientes WebSocket/RPC e módulo criptográfico (`src/lib/crypto.ts`). |
| **SQL (via Prisma ORM 6)** | Modelagem Relacional e Transações ACID | Schema relacional normalizado, migrações versionadas, índices compostos de auditoria e suporte dual para **SQLite (WAL)** e **PostgreSQL**. |
| **Bash (`pack-release.sh` & Entrypoints)** | Automação Linux & Containers | Scripts de inicialização segura de container Docker (validação de env, aplicação de migrations Prisma, boot do servidor Next.js) e empacotamento de releases em ambientes Unix/CI. |
| **PowerShell (`pack-release.ps1`)** | Automação Windows & Release Packaging | Empacotamento automatizado de artefatos de release produtiva em estações de engenharia Windows, excluindo segredos locais e artefatos de desenvolvimento. |
| **YAML & Dockerfile** | Infraestrutura como Código (IaC) | Multi-stage builds otimizados, definição de rede privada `darksafe-net`, healthchecks nativos e orquestração opcional do profile `privacy-nodes`. |

### 3.2 Bibliotecas, Frameworks e Serviços de Núcleo

| Camada | Tecnologia | Versão / Padrão | Propósito Técnico Específico no Dark Safe |
| :--- | :--- | :--- | :--- |
| **Framework Full-Stack** | Next.js | 15 (App Router) | Renderização híbrida, API Route Handlers, Edge Middleware de segurança e `instrumentation.ts` para inicialização do `treasuryWorker`. |
| **Biblioteca UI** | React | 19 | Construção de dashboards reativos para `ADMIN` e `USER`, tabelas de auditoria, monitores de tesouraria e formulários controlados. |
| **Estilização** | Tailwind CSS | 3.x | Design system escuro (*dark-first fintech UI*) responsivo, consistente e com baixa pegada de CSS em produção. |
| **Visualização Financeira** | Recharts | Estável | Gráficos interativos de volume transacionado Pix/DePix, evolução de comissões, liquidez de tesouraria e distribuição de saques P2P. |
| **Iconografia** | Lucide React | Estável | Conjunto vetorial consistente para indicadores de status de swaps, cofres, alertas de auditoria e canais P2P. |
| **Validação de Contratos** | Zod | Estável | Validação estrita em tempo de execução para todos os payloads REST, formulários administrativos, variáveis de ambiente e eventos de webhooks. |
| **Persistência & ORM** | Prisma ORM | 6.x | Tipagem gerada do banco de dados, transações interativas ACID para o Ledger e compatibilidade SQLite/PostgreSQL. |
| **Autenticação & JWT** | `jose` | Edge-compatible | Assinatura e verificação criptográfica de tokens JWT diretamente no Edge Middleware do Next.js. |
| **Hashing de Senhas** | `bcryptjs` | Estável | Hash seguro de senhas com salt único e fator de custo ajustável contra ataques offline. |
| **2FA** | TOTP (RFC 6238) | Padrão Aberto | Segundo fator baseado em tempo para login administrativo e de operadores, com segredos cifrados em AES-256-GCM. |
| **Criptografia de Cofre** | Node.js `crypto` (AES-256-GCM) | Nativo OpenSSL | Cifragem autenticada em repouso com `iv` e `authTag` exclusivos por registro em `SystemConfig` e `PlatformCredential`. |
| **Comunicação Real-Time** | `ws` (WebSocket) | Estável | Conexão persistente bidirecional com o `SideSwapService` para cotações e liquidação `DEPIX_TO_LBTC`. |
| **Privacidade de Rede** | `socks-proxy-agent` | Estável | Roteamento de chamadas HTTP/RPC do `TrocadorService` e `MoneroRpcService` através do container `darksafe-tor`. |

---

## 4. Mergulho Profundo nos Módulos Funcionais e Financeiros

Esta seção detalha o funcionamento interno e as decisões de engenharia de cada um dos oito módulos que compõem o núcleo produtivo do **Dark Safe**.

### 4.1 Orquestração Multi-Gateway Pix/DePix

O recebimento de pagamentos instantâneos via Pix convertidos em DePix é a porta de entrada de liquidez da plataforma. Para eliminar o risco de indisponibilidade de um único provedor, o **Dark Safe** implementa o padrão **Adapter + Strategy Router**.

#### Adaptadores Suportados

| Provedor (Adapter) | Responsabilidade | Normalização Entregue ao Núcleo |
| :--- | :--- | :--- |
| **`pix2depix`** | Geração de cobranças Pix com liquidação DePix na Liquid Network. | `externalId`, string *Pix Copia e Cola*, payload para renderização de QR Code, data de expiração e mapeamento de status canônico. |
| **`depixapp`** | Provedor alternativo de liquidação Pix/DePix para redundância e balanceamento. | Interface idêntica de criação, consulta de status e verificação criptográfica de webhook. |
| **`flipdepix`** | Terceiro trilho de liquidação Pix/DePix para alta disponibilidade comercial. | Interface unificada e tradução determinística de códigos de erro/expiração. |

#### Mecanismos de Engenharia do Roteador

- **Roteamento Configurável Dinamicamente:** O administrador define via `SystemConfig` (armazenado com proteção AES-256-GCM) qual gateway opera como primário e a ordem de prioridade para fallback, sem necessidade de rebuild ou restart do container.
- **Fallback Transparente na Criação de Cobrança:** Caso o gateway primário retorne erro de conectividade (`5xx`, timeout ou limite temporário), o roteador aciona automaticamente o próximo adaptador habilitado, registrando o evento de failover no `AuditLog`.
- **Geração Padronizada de QR Code Pix Copia e Cola:** Independentemente do gateway selecionado, a API devolve um contrato consistente contendo o código EMV (*Pix Copia e Cola*) pronto para renderização visual no painel ou envio imediato via bot de Telegram.
- **Endpoints Dedicados de Webhooks (`/api/webhooks/*`):** Cada gateway possui seu endpoint dedicado para isolamento de assinatura e formato de payload. Todos convergem para o mesmo serviço de domínio `confirmChargePayment()`, garantindo que validação de assinatura, checagem `Zod`, idempotência, crédito no ledger e disparo da tesouraria sigam exatamente a mesma regra atômica.

---

### 4.2 Ledger Atômico de Partidas Dobradas

O coração contábil do **Dark Safe** é o seu **Livro-Razão (Ledger) Imutável de Partidas Dobradas**, modelado na entidade `LedgerEntry`. Em vez de mutar uma coluna de saldo de forma não rastreável, toda variação patrimonial de um operador é registrada como um lançamento contábil verificável.

#### Taxonomia de Lançamentos (`LedgerEntry.type`)

| Tipo de Lançamento | Direção | Origem do Evento | Regra Contábil Aplicada |
| :--- | :---: | :--- | :--- |
| **`COMMISSION_CREDIT`** | `+` (Crédito) | Webhook de `Charge` confirmada (`PAID`) | Calcula o valor líquido do operador conforme o `Plan` associado (descontando taxa percentual e eventual taxa fixa da plataforma) e credita atomicamente. |
| **`WITHDRAWAL_DEBIT`** | `-` (Débito) | Criação de `WithdrawalRequest` (`PENDING`) | Bloqueia/debita o valor solicitado imediatamente no momento da requisição, exigindo que o `balanceAfter` resultante seja $\ge 0$. |
| **`MANUAL_ADJUSTMENT`** | `+` / `-` | Ação exclusiva de `ADMIN` (ex.: estorno de saque `REJECTED`, bonificação ou correção operacional) | Exige descrição/justificativa obrigatória e gravação simultânea na trilha `AuditLog` vinculada ao `actorId`. |

#### Garantias de Consistência Matemática

1. **Cálculo Atômico de `balanceAfter`:** Toda inserção no `LedgerEntry` ocorre dentro de uma transação ACID do Prisma que lê o saldo corrente do último lançamento do usuário, aplica o delta exato e persiste o novo `balanceAfter`.
2. **Prevenção de Saldo Negativo e Double-Spend:** Se um operador disparar duas requisições simultâneas de saque para o mesmo saldo disponível, a serialização transacional garante que apenas a primeira seja efetivada; a segunda lê o novo `balanceAfter` insuficiente e é rejeitada com erro de domínio (`409 Conflict` / `422 Unprocessable Entity`).
3. **Estorno Seguro em Saques Rejeitados:** Quando um `WithdrawalRequest` transita para `REJECTED` (seja na triagem inicial ou por cancelamento em escrow P2P), o sistema nunca apaga o `WITHDRAWAL_DEBIT` original — em vez disso, emite um lançamento compensatório auditável que recompõe o `balanceAfter` preservando 100% do histórico contábil.

---

### 4.3 Motor de Tesouraria Automatizado (`treasuryWorker`)

Após a confirmação de uma cobrança Pix e o recebimento correspondente em DePix, a plataforma precisa converter e rotear a liquidez de forma automatizada, resiliente e com foco em privacidade operacional. Essa responsabilidade pertence ao **`treasuryWorker`**, inicializado pelo *Instrumentation Hook* do Next.js 15.

#### Pipeline Multi-Etapa de Conversão

```mermaid
flowchart LR
    S0["Charge PAID\n(DePix Recebido)"] --> S1["Etapa 1: DEPIX_TO_LBTC\nLiquidWalletService +\nSideSwapService (WebSocket ws)"]
    S1 --> S2["Etapa 2: LBTC_TO_XMR\nTrocadorService (via Tor SOCKS5) +\nMoneroRpcService"]
    S2 --> S3["Etapa 3: XMR_TO_LIQUIDITY\nConsolidação no MoneroRpcService\n(darksafe-monero-rpc)"]
    S3 --> S4["Liquidez Disponível\npara Saques P2P"]
```

#### Serviços Especializados Orquestrados pelo Worker

1. **`LiquidWalletService`:** Gerencia a interface com a carteira da rede Liquid, monitorando saldos de DePix e L-BTC, gerando endereços confidenciais de recebimento e assinando/transmitindo transações necessárias para o primeiro salto do pipeline.
2. **`SideSwapService` (via WebSocket `ws`):** Mantém conexão WebSocket resiliente com a API de liquidez do SideSwap para consultar taxas em tempo real, negociar swaps `DEPIX_TO_LBTC` com proteção contra *slippage* excessivo e acompanhar a confirmação da transação na Liquid Network.
3. **`TrocadorService`:** Integra o agregador de swaps para a etapa `LBTC_TO_XMR`, selecionando cotações válidas, criando ordens rastreadas por `providerRef` e monitorando o ciclo de confirmações até a entrega do ativo na carteira Monero da plataforma.
4. **`MoneroRpcService` (via Tor SOCKS5):** Comunica-se com o container isolado `darksafe-monero-rpc` dentro da rede `darksafe-net`, utilizando `socks-proxy-agent` sobre `darksafe-tor` para proteger a privacidade de rede nas interações externas e verificar confirmações de depósitos XMR na etapa `XMR_TO_LIQUIDITY`.

#### Resiliência Operacional do Worker

- **Persistência de Estado Antes de Efeitos Externos:** Cada mudança de etapa (`DEPIX_TO_LBTC`, `LBTC_TO_XMR`, `XMR_TO_LIQUIDITY`) e cada ID de ordem externa são salvos no banco antes de avançar, permitindo retomada limpa após quedas de energia ou deploys.
- **Backoff Exponencial e Circuit Breaking:** Erros transitórios de rede, latência temporária de circuitos Tor ou indisponibilidade momentânea de liquidez colocam o swap em fila de retentativa com intervalo crescente, evitando sobrecarga de APIs externas.
- **Intervenção Administrativa Auditada:** Caso um swap atinja o limite de retentativas (`FAILED`), ele é destacado no painel de tesouraria do `ADMIN`, que pode inspecionar o diagnóstico e acionar reprocessamento controlado com registro no `AuditLog`.

---
### 4.4 Gestão de Saques P2P e Escrow (`WithdrawalRequest`)

A liquidação de comissões acumuladas pelos operadores ocorre por meio de um módulo dedicado de **Saques P2P com Gestão de Escrow**, modelado na entidade `WithdrawalRequest`. Essa abordagem desacopla o débito contábil imediato (no ledger) da liquidação financeira assíncrona nos mercados P2P sem custódia centralizada.

#### Canais de Liquidação Suportados

| Canal (`channel`) | Perfil Operacional | Uso no Dark Safe |
| :--- | :--- | :--- |
| **`ROBOSATS`** | Mercado P2P Lightning/Bitcoin com coordenação via Tor e sistema de *bonds* em escrow. | Liquidação ágil com alta privacidade e governança baseada em ordens rastreadas por `escrowReference`. |
| **`RETOSWAP`** | Protocolo P2P descentralizado focado em swaps envolvendo Monero (XMR) e moeda fiduciária/ativos. | Alinhamento nativo com a liquidez consolidada em XMR pela etapa `XMR_TO_LIQUIDITY` da tesouraria. |
| **`OTC_MANUAL`** | Mesa OTC bilateral para liquidação direta de volumes elevados ou necessidades customizadas. | Flexibilidade operacional com registro integral de comprovantes/referências no `AuditLog`. |

#### Fluxo Operacional e Salvaguardas

1. **Solicitação pelo Operador (`PENDING`):** O operador solicita saque respeitando o mínimo configurado em seu `Plan` (`minWithdrawal`). O sistema valida o saldo em transação atômica, grava o `WITHDRAWAL_DEBIT` no `LedgerEntry` e cifra os dados de destino em `destinationInfoEnc` (AES-256-GCM).
2. **Alocação em Escrow (`IN_P2P_ESCROW`):** O `ADMIN` assume a fila de saques, seleciona o canal (`ROBOSATS`, `RETOSWAP` ou `OTC_MANUAL`), registra o identificador do contrato de escrow (`escrowReference`) e move o estado para `IN_P2P_ESCROW`.
3. **Confirmação de Liquidação (`PAID`):** Confirmado o recebimento pelo operador e a liberação do escrow, o `ADMIN` encerra a solicitação como `PAID`, gravando `processedAt` e trilha imutável no `AuditLog`.
4. **Recusa ou Cancelamento (`REJECTED`):** Em caso de dados inválidos, cancelamento de ordem P2P ou decisão operacional, o `ADMIN` rejeita a solicitação com justificativa obrigatória — o núcleo contábil emite automaticamente um lançamento compensatório no `LedgerEntry` restaurando o `balanceAfter` do operador.

---

### 4.5 Painéis Administrativo e de Operadores

Construídos sobre **React 19**, **Tailwind CSS 3**, **Recharts** e **Lucide React**, os painéis do **Dark Safe** seguem uma estética *dark-first* de alta legibilidade, otimizada para acompanhamento operacional prolongado e decisões rápidas de tesouraria.

#### Visão do Administrador (`ADMIN`)

- **Dashboard Executivo Financeiro:** KPIs em tempo real de volume bruto Pix/DePix, comissões distribuídas, saldo líquido em tesouraria, taxa de sucesso por gateway e gráficos temporais Recharts.
- **Monitor de Tesouraria (`TreasurySwap`):** Visualização em pipeline das conversões `DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`, com alertas visuais para swaps em retentativa ou `FAILED` e botão auditado de reprocessamento.
- **Gestão de Planos e Taxas (`Plan`):** Criação e calibração de faixas de comissão (`commissionRate`), taxa fixa (`fixedFee`) e saque mínimo (`minWithdrawal`) atribuídos a cada operador.
- **Mesa de Saques P2P:** Fila priorizada de `WithdrawalRequest` com filtros por estado (`PENDING`, `IN_P2P_ESCROW`, `PAID`, `REJECTED`) e canal (`ROBOSATS`, `RETOSWAP`, `OTC_MANUAL`).
- **Central de Configurações e Cofre:** Gestão segura de `SystemConfig` (gateway ativo, fallback, parâmetros de tesouraria, toggle do Modo Sandbox) e do cofre `PlatformCredential`.
- **Explorador de Auditoria (`AuditLog`):** Consulta filtrável por ator, ação, entidade e janela temporal para compliance interno.

#### Visão do Operador (`USER`)

- **Emissão Rápida de Cobranças Pix:** Formulário validado com geração imediata de QR Code visual e botão de cópia rápida do *Pix Copia e Cola*.
- **Extrato Contábil Transparente:** Histórico completo e imutável de `LedgerEntry` exibindo tipo (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`), valor e `balanceAfter` linha a linha.
- **Carteira e Solicitação de Saques:** Acompanhamento de status dos próprios saques P2P em tempo real.
- **Central de Automação (Bot API Token) e Segurança:** Gestão de 2FA TOTP e geração/rotação segura do API Token pessoal para bots externos.

---

### 4.6 Integração para Bots e API Externa

Para suportar operações de alto giro onde colaboradores emitem cobranças diretamente pelo celular via **bots de Telegram** ou scripts de atendimento automatizado, o **Dark Safe** disponibiliza uma camada de API externa dedicada sob `/api/bot/*`.

- **Autenticação Criptográfica Híbrida:** Cada operador pode emitir um API Token de alta entropia. O sistema armazena o hash SHA-256 (`apiTokenHash`) para validação em tempo $O(1)$ a cada requisição HTTP e a cópia cifrada AES-256-GCM (`apiTokenEnc`) para gestão controlada no painel autenticado.
- **Escopo Restrito por Design:** Bots autenticados podem apenas criar cobranças Pix (`POST /api/bot/charges`) e consultar o status de cobranças pertencentes ao próprio operador (`GET /api/bot/charges/:id`). Operações sensíveis como saques, leitura de cofre ou alteração de configurações são estritamente inacessíveis via API Token.
- **Sincronização Transparente com o Ledger:** Cobranças originadas via bot passam exatamente pelo mesmo pipeline de gateway, webhook assinado, crédito de comissão no `LedgerEntry` e automação no `treasuryWorker`.

---

### 4.7 Cofre Criptográfico de Credenciais (`PlatformCredential` & `SystemConfig`)

O **Dark Safe** elimina a dependência de editar arquivos `.env` manualmente a cada troca de chave de gateway ou credencial de carteira. Todas as credenciais operacionais vivem em um **Cofre Criptográfico Interno** protegido por **AES-256-GCM** (`src/lib/crypto.ts`).

| Entidade | Propósito | Proteção Aplicada |
| :--- | :--- | :--- |
| **`SystemConfig`** | Parâmetros globais do sistema (gateway primário, ordem de fallback, limites de slippage, flags de Sandbox, endpoints internos). | Campos sensíveis cifrados com AES-256-GCM + `iv` e `authTag` exclusivos por chave. |
| **`PlatformCredential`** | Cofre categorizado para governança de segredos (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`). | Payload integral cifrado com AES-256-GCM, controle de data de rotação (`rotatedAt`), mascaramento na UI e registro em `AuditLog` a cada visualização/rotação. |

---

### 4.8 Modo Sandbox e Simulação Integrada

Desenvolver e evoluir sistemas financeiros exige testes rigorosos sem colocar liquidez real em risco. O **Dark Safe** inclui um **Modo Sandbox nativo** com isolamento completo:

- **Flag de Segregação (`isSandbox`):** Cobranças criadas enquanto o modo Sandbox está ativo são marcadas na persistência e nunca se misturam às métricas financeiras produtivas nem disparam swaps reais no `SideSwapService` ou `TrocadorService`.
- **Simulação Controlada de Pagamento:** Um administrador pode disparar a simulação de liquidação de uma cobrança Sandbox diretamente pela interface/API administrativa, exercitando integralmente a transação ACID do `LedgerEntry`, o cálculo de comissões do `Plan`, a atualização dos gráficos Recharts e a transição simulada da máquina de estados de tesouraria.
- **Validação de Bots em Staging:** Operadores podem testar seus bots de Telegram contra o ambiente em modo Sandbox para validar formatação de QR Code e notificações de status antes de operar em produção.

---
## 5. Contratos Conceituais de API e Webhooks

Todos os endpoints HTTP do **Dark Safe** seguem convenções RESTful estritas sobre Next.js 15 Route Handlers, com validação de entrada via **Zod**, respostas JSON padronizadas, proteção contra *Mass Assignment* e segregação rigorosa de autenticação (Sessão JWT `jose`, Bot API Token ou Assinatura de Webhook).

> [!NOTE]
> Em conformidade com o contrato **NDA**, os contratos abaixo representam a especificação conceitual das rotas, cabeçalhos, regras de validação e semântica de status HTTP, omitindo payloads proprietários específicos de parceiros externos.

### 5.1 Autenticação, Sessão e 2FA TOTP (`/api/auth/*`)

| Método | Rota Conceitual | Autenticação | Validação Zod & Regras de Negócio | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Pública | Valida `email` e `password` via `bcryptjs`; emite cookie `HttpOnly` JWT (`jose`); se 2FA ativo, marca sessão como pendente de desafio TOTP. | `200`, `400`, `401`, `429` |
| `POST` | `/api/auth/2fa/verify` | JWT (pré-2FA) | Valida código TOTP de 6 dígitos (RFC 6238) contra segredo decifrado do cofre AES-256-GCM; promove sessão para `twoFactorVerified: true` e grava `AuditLog`. | `200`, `400`, `401` |
| `POST` | `/api/auth/2fa/setup` | JWT (`USER` \| `ADMIN`) | Gera novo segredo TOTP, retorna URI `otpauth://` para pareamento e aguarda confirmação antes de cifrar e ativar `twoFactorEnabled`. | `200`, `401`, `409` |
| `POST` | `/api/auth/logout` | JWT | Expira cookie de sessão imediatamente e registra encerramento de sessão. | `200` |
| `GET` | `/api/auth/me` | JWT | Retorna perfil sanitizado (`id`, `email`, `role`, `plan`, `twoFactorEnabled`) sem expor hashes ou segredos cifrados. | `200`, `401` |

### 5.2 Cobranças Pix/DePix (`/api/charges/*`)

| Método | Rota Conceitual | Autenticação | Descrição & Regras de Domínio | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/charges` | JWT (`USER` \| `ADMIN`) | Valida `amountBrl` (> 0, dentro dos limites do `Plan`), seleciona gateway ativo (`pix2depix` \| `depixapp` \| `flipdepix`) ou fallback, persiste `Charge (PENDING)` e retorna QR Code *Pix Copia e Cola*. | `201`, `400`, `401`, `502` |
| `GET` | `/api/charges` | JWT (`USER` \| `ADMIN`) | Lista paginada com filtros por `status`, `gateway`, período e flag `isSandbox`. `USER` visualiza estritamente suas próprias cobranças; `ADMIN` possui visão global. | `200`, `401` |
| `GET` | `/api/charges/:id` | JWT (`USER` \| `ADMIN`) | Detalhes completos da cobrança, status atual e vínculo de liquidação. Aplica validação anti-IDOR (`userId === session.userId` para `USER`). | `200`, `403`, `404` |
| `POST` | `/api/charges/:id/simulate-pay` | JWT (`ADMIN`) | Disponível **exclusivamente** para cobranças com `isSandbox: true` e Modo Sandbox ativo; executa o pipeline completo de confirmação (Ledger + Tesouraria simulada). | `200`, `400`, `403`, `409` |

### 5.3 Webhooks Multi-Gateway (`/api/webhooks/*`)

| Método | Rota Conceitual | Autenticação | Garantias de Segurança e Idempotência | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/webhooks/pix2depix` | Assinatura Criptográfica do Provedor | Valida assinatura sobre *raw body* usando segredo do cofre AES-256-GCM; valida payload com `Zod`; executa transição atômica `PENDING -> PAID`; credita `COMMISSION_CREDIT` e cria `TreasurySwap`. | `200`, `400`, `401` |
| `POST` | `/api/webhooks/depixapp` | Assinatura Criptográfica do Provedor | Normaliza evento específico do adaptador `depixapp` para o serviço canônico de confirmação com deduplicação idempotente por `externalId`. | `200`, `400`, `401` |
| `POST` | `/api/webhooks/flipdepix` | Assinatura Criptográfica do Provedor | Normaliza evento do adaptador `flipdepix`; protege contra replay retornando `200 OK` sem efeito colateral caso a `Charge` já esteja em estado terminal. | `200`, `400`, `401` |

### 5.4 Ledger Contábil de Partidas Dobradas (`/api/ledger/*`)

| Método | Rota Conceitual | Autenticação | Descrição & Regras Contábeis | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/ledger` | JWT (`USER` \| `ADMIN`) | Extrato cronológico imutável de `LedgerEntry` contendo `type`, `amount`, `balanceAfter`, `referenceId` e `description`. Suporta filtros por tipo e janela de datas. | `200`, `401` |
| `GET` | `/api/ledger/summary` | JWT (`USER` \| `ADMIN`) | Retorna saldo atual verificado (último `balanceAfter`), total acumulado em `COMMISSION_CREDIT`, total debitado em `WITHDRAWAL_DEBIT` e pendências em escrow. | `200`, `401` |
| `POST` | `/api/admin/ledger/adjust` | JWT (`ADMIN`) | Emite lançamento `MANUAL_ADJUSTMENT` (positivo ou negativo) em transação ACID com justificativa obrigatória, recálculo de `balanceAfter` e gravação simultânea em `AuditLog`. | `201`, `400`, `403`, `422` |

### 5.5 Motor de Tesouraria Automatizada (`/api/admin/treasury/*`)

| Método | Rota Conceitual | Autenticação | Descrição & Controle Operacional | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/treasury/swaps` | JWT (`ADMIN`) | Lista execuções de `TreasurySwap` filtráveis por `stage` (`DEPIX_TO_LBTC`, `LBTC_TO_XMR`, `XMR_TO_LIQUIDITY`) e `status` (`QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`). | `200`, `403` |
| `GET` | `/api/admin/treasury/metrics` | JWT (`ADMIN`) | Consolida volumes por etapa, taxa média de conversão, latência de confirmação e disponibilidade de liquidez em Liquid/Monero. | `200`, `403` |
| `POST` | `/api/admin/treasury/swaps/:id/retry` | JWT (`ADMIN`) | Reenfileira um swap em estado `FAILED` para reavaliação idempotente pelo `treasuryWorker` (respeitando `providerRef` existente) e registra evento em `AuditLog`. | `200`, `403`, `409` |

### 5.6 Saques P2P e Escrow (`/api/withdrawals/*` & `/api/admin/withdrawals/*`)

| Método | Rota Conceitual | Autenticação | Descrição & Regras de Transição | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/withdrawals` | JWT (`USER` \| `ADMIN`) | Valida valor $\ge$ `Plan.minWithdrawal`, verifica saldo em transação ACID, registra `WITHDRAWAL_DEBIT`, cifra dados de destino (`destinationInfoEnc`) e cria `WithdrawalRequest (PENDING)`. | `201`, `400`, `422` |
| `GET` | `/api/withdrawals` | JWT (`USER` \| `ADMIN`) | Lista solicitações de saque (próprias para `USER`, globais para `ADMIN`) com status e canal P2P. | `200`, `401` |
| `PATCH` | `/api/admin/withdrawals/:id/escrow` | JWT (`ADMIN`) | Transita `PENDING -> IN_P2P_ESCROW`, vinculando `channel` (`ROBOSATS` \| `RETOSWAP` \| `OTC_MANUAL`) e `escrowReference`, com gravação no `AuditLog`. | `200`, `403`, `409` |
| `PATCH` | `/api/admin/withdrawals/:id/complete` | JWT (`ADMIN`) | Transita `IN_P2P_ESCROW -> PAID`, grava `processedAt` e finaliza trilha auditável. | `200`, `403`, `409` |
| `PATCH` | `/api/admin/withdrawals/:id/reject` | JWT (`ADMIN`) | Transita `PENDING` ou `IN_P2P_ESCROW -> REJECTED`, emitindo lançamento compensatório atômico no `LedgerEntry` + motivo obrigatório no `AuditLog`. | `200`, `400`, `403`, `409` |

### 5.7 Cofre de Credenciais, Configurações e Planos (`/api/admin/*`)

| Método | Rota Conceitual | Autenticação | Descrição & Segurança | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `GET` / `PUT` | `/api/admin/config` | JWT (`ADMIN`) | Leitura (mascarada para segredos) e atualização cifrada (AES-256-GCM) de `SystemConfig` (roteamento de gateway, fallback, parâmetros de tesouraria, Modo Sandbox). | `200`, `400`, `403` |
| `GET` / `POST` / `PUT` | `/api/admin/credentials` | JWT (`ADMIN`) | Gestão do cofre `PlatformCredential` por categoria (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`) com geração de novo `iv` + `authTag` a cada rotação e registro em `AuditLog`. | `200`, `201`, `403` |
| `GET` / `POST` / `PUT` | `/api/admin/plans` | JWT (`ADMIN`) | CRUD de planos de comissão (`Plan`) com validação de faixas percentuais e impacto auditado. | `200`, `201`, `403` |
| `GET` | `/api/admin/audit-logs` | JWT (`ADMIN`) | Consulta paginada e filtrável da trilha imutável `AuditLog` (somente leitura). | `200`, `403` |

### 5.8 API Externa para Bots (`/api/bot/*`) e Healthcheck (`/api/health`)

| Método | Rota Conceitual | Autenticação | Descrição | Códigos HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/bot/charges` | Header `X-API-Key` (SHA-256 lookup) | Cria cobrança Pix em nome do operador dono do API Token, retornando `chargeId`, *Pix Copia e Cola* e `expiresAt` prontos para envio no Telegram. | `201`, `400`, `401`, `502` |
| `GET` | `/api/bot/charges/:id` | Header `X-API-Key` (SHA-256 lookup) | Consulta estado atual (`PENDING`, `PAID`, `EXPIRED`) de cobrança pertencente ao operador do token. | `200`, `401`, `404` |
| `POST` | `/api/user/api-token/rotate` | JWT (`USER` \| `ADMIN`) | Revoga token anterior, gera novo token criptográfico de alta entropia, grava `apiTokenHash` + `apiTokenEnc` e registra em `AuditLog`. | `200`, `401` |
| `GET` | `/api/health` | Pública (leve / sem segredos) | Sonda oficial do Docker `HEALTHCHECK`: verifica DB, estado do `treasuryWorker` e conectividade opcional do profile `privacy-nodes`. | `200`, `503` |

### 5.9 Padrão de Erros HTTP e Respostas Consistentes

Todas as rotas da plataforma retornam erros estruturados sem vazar stack traces, queries SQL ou detalhes internos de infraestrutura:

| Código HTTP | Semântica no Dark Safe | Ação Esperada do Cliente / Integrador |
| :---: | :--- | :--- |
| `400 Bad Request` | Falha na validação estrita de schema `Zod` (campos ausentes, tipos inválidos ou valores fora de faixa). | Corrigir payload antes de reenviar. |
| `401 Unauthorized` | Sessão JWT ausente/expirada, desafio 2FA pendente, API Token inválido ou assinatura de webhook rejeitada. | Reautenticar ou verificar credenciais/assinatura. |
| `403 Forbidden` | Usuário autenticado sem papel `ADMIN` ou tentativa de acesso a recurso de outro operador (anti-IDOR). | Operação bloqueada e registrada para monitoramento. |
| `409 Conflict` | Violação de máquina de estados (ex.: tentar pagar saque já `REJECTED` ou simular cobrança não-Sandbox). | Recarregar estado atual da entidade. |
| `422 Unprocessable Entity` | Regra de domínio financeira violada (ex.: saldo insuficiente no `LedgerEntry` ou saque abaixo do `minWithdrawal`). | Ajustar valor ou aguardar novas comissões. |
| `502 Bad Gateway` | Indisponibilidade simultânea dos gateways Pix/DePix configurados após esgotamento do fallback. | Retentar com backoff exponencial. |

---
## 6. Arquitetura de Segurança e Criptografia

A postura de segurança do **Dark Safe** segue o paradigma **Security by Design & Defense-in-Depth**, assumindo que qualquer componente externo (gateways, redes P2P, clientes HTTP ou bots) é potencialmente hostil e que credenciais em repouso devem permanecer indecifráveis mesmo diante de acesso indevido ao armazenamento.

> Para o modelo completo de ameaças **STRIDE**, matriz **OWASP ASVS**, análise de vetores de ataque fintech e playbook de resposta a incidentes, consulte [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md).

### 6.1 Camadas de Proteção Criptográfica e Controle de Acesso

| Camada | Mecanismo Implementado | Escopo de Proteção |
| :--- | :--- | :--- |
| **Autenticação de Borda** | JWT via `jose` (Edge-compatible) em cookie `HttpOnly`, `Secure`, `SameSite=Lax`. | Interceptação de 100% das rotas protegidas no `middleware.ts` antes de atingir a camada de aplicação. |
| **Proteção de Senhas** | `bcryptjs` com salt exclusivo e fator de custo calibrado. | Resistência a ataques de dicionário, rainbow tables e força bruta offline. |
| **Segundo Fator (MFA)** | **2FA TOTP (RFC 6238)** com segredo cifrado em AES-256-GCM. | Proteção contra credential stuffing, phishing e comprometimento de senha de contas `ADMIN` e `USER`. |
| **Autorização (RBAC)** | Segregação estrita `ADMIN` vs `USER` (Operador) + checagem de posse anti-IDOR. | Impede operadores de acessar tesouraria, cofre, logs de auditoria ou recursos de terceiros. |
| **Cofre em Repouso** | **AES-256-GCM** (`src/lib/crypto.ts`) com `iv` (96-bit) e `authTag` (128-bit) exclusivos por registro. | Confidencialidade e detecção imediata de adulteração (*tampering*) em `SystemConfig` e `PlatformCredential`. |
| **Integridade de Webhooks** | Verificação de assinatura por gateway sobre *raw body* + validação `Zod` + idempotência ACID. | Bloqueia webhooks forjados, payloads malformados e ataques de replay financeiro. |
| **API para Bots** | Token de 256 bits com busca via SHA-256 (`apiTokenHash`) + cópia cifrada (`apiTokenEnc`) e escopo mínimo. | Automação segura para bots de Telegram sem expor sessão humana nem habilitar saques. |
| **Auditoria Forense** | Trilha imutável `AuditLog` (*append-only*) com política estrita *zero-secret*. | Rastreabilidade completa de ações administrativas, rotações de chaves e movimentações financeiras. |

### 6.2 Fluxo de Proteção de Credenciais no Cofre Interno

```mermaid
sequenceDiagram
    autonumber
    participant ADM as Admin Autenticado (JWT + 2FA)
    participant API as /api/admin/credentials
    participant CRY as src/lib/crypto.ts (AES-256-GCM)
    participant DB as Prisma DB (PlatformCredential)
    participant AUD as AuditLog

    ADM->>API: PUT credencial (categoria: GATEWAY | CARTEIRA | PRIVACIDADE | P2P)
    API->>API: Valida RBAC === ADMIN + Zod Schema
    API->>CRY: encrypt(payload, MASTER_KEY_ENV)
    CRY->>CRY: Gera IV CSPRNG (96 bits) + Ciphertext + AuthTag (128 bits)
    CRY-->>API: { payloadEnc, iv, authTag }
    API->>DB: Transação: Atualiza PlatformCredential + rotatedAt
    API->>AUD: Registra CREDENTIAL_ROTATED (sem valor em texto plano)
    API-->>ADM: 200 OK (retorno mascarado)
```

---

## 7. Topologia Docker, Nós de Privacidade e DevOps

A infraestrutura do **Dark Safe** foi projetada para ser **reproduzível, isolada e modular**, permitindo operar desde ambientes enxutos de homologação/Sandbox até topologias produtivas completas com roteamento de privacidade via Tor e nó RPC dedicado de Monero.

### 7.1 Arquitetura de Containers e Rede Privada (`darksafe-net`)

```mermaid
flowchart LR
    subgraph Public["Borda Externa"]
        PROXY["Reverse Proxy TLS 1.3\n(HTTPS 443 -> darksafe-app)"]
    end

    subgraph DockerNet["Docker Bridge Isolada: darksafe-net"]
        subgraph CoreSvc["Serviço Principal (Sempre Ativo)"]
            APP["darksafe-app\nNext.js 15 + Prisma + treasuryWorker\nHealthcheck: GET /api/health"]
            VOL[("Volume Persistente\nDB / Migrations")]
        end

        subgraph PrivacySvc["Profile Opcional: --profile privacy-nodes"]
            TOR["darksafe-tor\nTor SOCKS5 Proxy Interno\n(Sem exposição ao host)"]
            MONERO["darksafe-monero-rpc\nmonero-wallet-rpc Isolado\n(Sem exposição ao host)"]
        end
    end

    PROXY --> APP
    APP --> VOL
    APP -->|"socks-proxy-agent"| TOR
    APP -->|"JSON-RPC Interno"| MONERO
    MONERO -->|"Outbound via Tor"| TOR
```

### 7.2 Detalhamento dos Serviços Docker Compose

| Serviço / Recurso | Profile | Função Arquitetural | Isolamento & Saúde |
| :--- | :--- | :--- | :--- |
| **`darksafe-app`** | Padrão | Executa o servidor Next.js 15 (UI + API + Edge Middleware) e inicializa o `treasuryWorker` via *Instrumentation Hook*. | Monitorado continuamente pelo `HEALTHCHECK` nativo consultando `GET /api/health`. |
| **`darksafe-net`** | Padrão | Rede Docker bridge interna dedicada à comunicação privada entre aplicação e nós de tesouraria. | Impede acesso lateral de outros containers do host. |
| **`darksafe-tor`** | `privacy-nodes` | Proxy Tor SOCKS5 isolado consumido pelo `socks-proxy-agent` no `TrocadorService` e no tráfego outbound do Monero RPC. | Nenhuma porta SOCKS/Control publicada na interface pública do host. |
| **`darksafe-monero-rpc`** | `privacy-nodes` | Instância dedicada de `monero-wallet-rpc` usada pelo `MoneroRpcService` para confirmar liquidez XMR (`XMR_TO_LIQUIDITY`). | Acessível apenas via DNS interno de `darksafe-net`, autenticada com credenciais do cofre AES-256-GCM. |

### 7.3 Automação de Empacotamento de Releases (`pack-release`)

Para garantir entregas limpas, reprodutíveis e livres de vazamento acidental de arquivos locais entre ambiente de desenvolvimento e servidor produtivo, o projeto conta com automação dual-plataforma:

- **Windows (`pack-release.ps1`):** Script PowerShell que valida a árvore de arquivos, aplica filtros de exclusão estritos (removendo `.env*`, bancos locais SQLite de dev, `node_modules`, `.next`, logs e artefatos temporários) e gera o pacote versionado pronto para deploy.
- **Linux / macOS / CI (`pack-release.sh`):** Script Bash equivalente garantindo paridade completa entre estações de engenharia e pipelines de entrega.
- **Docker Entrypoint Determinístico:** No boot do container `darksafe-app`, o entrypoint valida a presença das variáveis críticas (como a Master Key do cofre AES-256-GCM e o segredo JWT), aplica migrações Prisma pendentes de forma segura e inicia o servidor Next.js com tratamento adequado de sinais (`SIGTERM`/`SIGINT`) para *graceful shutdown* do `treasuryWorker`.

### 7.4 Matriz Conceitual de Variáveis de Ambiente (Zero Segredos Expostos)

| Categoria | Variável Conceitual | Obrigatoriedade | Descrição de Governança |
| :--- | :--- | :---: | :--- |
| **Banco de Dados** | `DATABASE_URL` | Obrigatória | String de conexão Prisma (SQLite WAL ou PostgreSQL). |
| **Criptografia de Cofre** | `ENCRYPTION_MASTER_KEY` | Obrigatória | Chave de 256 bits (hex/base64) usada exclusivamente em memória pelo `src/lib/crypto.ts`. |
| **Sessão Edge** | `JWT_SECRET` | Obrigatória | Segredo criptográfico para assinatura e verificação de tokens `jose` no Edge Middleware. |
| **Privacidade (Opcional)** | `TOR_SOCKS_PROXY_URL` | Profile `privacy-nodes` | Endpoint interno do container `darksafe-tor` na rede `darksafe-net`. |
| **Tesouraria (Opcional)** | `MONERO_RPC_INTERNAL_URL` | Profile `privacy-nodes` | Endpoint interno do container `darksafe-monero-rpc` na rede `darksafe-net`. |
| **Runtime** | `NODE_ENV` | Obrigatória | Define comportamento produtivo (cookies `Secure`, otimizações Next.js, logs estruturados). |

---
## 8. Estratégia de QA, Integridade Financeira e Reconciliação

Em uma plataforma fintech que movimenta pagamentos instantâneos, comissões em partidas dobradas e liquidez automatizada em múltiplos protocolos, testes superficiais de UI são insuficientes. A estratégia de Garantia de Qualidade (QA) do **Dark Safe** prioriza **invariantes matemáticos, testes de concorrência, resiliência de rede e validação ponta a ponta em Modo Sandbox**.

### 8.1 Pirâmide de Validação Fintech

| Nível de Teste | Escopo Validado | Garantias Verificadas |
| :--- | :--- | :--- |
| **Testes Unitários de Domínio e Criptografia** | `src/lib/crypto.ts` (AES-256-GCM), cálculos de `Plan`, validadores `Zod`, normalizadores de gateways (`pix2depix`, `depixapp`, `flipdepix`). | Round-trip de cifragem/decifragem, rejeição imediata quando `authTag` ou `iv` é alterado em 1 bit, precisão numérica de comissões e rejeição de payloads malformados. |
| **Testes de Invariantes Contábeis e Concorrência** | Transações ACID do `LedgerEntry` (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`). | Disparo paralelo de múltiplos saques simultâneos confirmando que `balanceAfter` nunca fica negativo; disparo paralelo de webhooks duplicados confirmando crédito único. |
| **Testes de Máquina de Estados (`TreasurySwap` & `WithdrawalRequest`)** | Transições válidas e inválidas nas FSMs de cobranças, swaps e escrow P2P. | Bloqueio (`409 Conflict`) de transições proibidas (ex.: `REJECTED -> PAID`), estorno automático no ledger ao rejeitar saque e retomada idempotente via `providerRef`. |
| **Testes de Integração Ponta a Ponta (Modo Sandbox)** | Fluxo completo: Login + 2FA -> Criação de Cobrança (UI & Bot API) -> Simulação Sandbox -> Crédito no Ledger -> Pipeline Simulado -> Saque P2P -> `AuditLog`. | Validação integral da jornada sem movimentar fundos reais, garantindo isolamento absoluto da flag `isSandbox: true`. |
| **Injeção de Falhas e Caos Controlado** | Simulação de queda de gateway primário, desconexão WebSocket (`ws`), timeout Tor SOCKS5 e reinício abrupto do container. | Acionamento do fallback de gateway, reconexão automática do `SideSwapService`, backoff exponencial no `treasuryWorker` e recuperação via *lease timeout*. |

### 8.2 Invariantes de Reconciliação Contínua

Para manutenção preventiva e auditoria operacional em produção, o modelo de dados do **Dark Safe** permite validar continuamente quatro invariantes determinísticos:

1. **Invariante de Razão Contábil:** Para todo `User`, a soma algébrica de todos os seus lançamentos em `LedgerEntry` é estritamente igual ao campo `balanceAfter` do seu lançamento mais recente.
2. **Invariante de Comissão 1:1:** Toda `Charge` produtiva (`isSandbox: false`) em estado `PAID` possui exatamente um lançamento `COMMISSION_CREDIT` correspondente no `LedgerEntry` e exatamente um `TreasurySwap` originado.
3. **Invariante de Saque e Estorno:** Todo `WithdrawalRequest` possui exatamente um `WITHDRAWAL_DEBIT` associado; quando em estado `REJECTED`, possui obrigatoriamente um lançamento compensatório positivo equivalente restaurando o saldo do operador.
4. **Invariante de Rastreabilidade Administrativa:** Toda operação sensível (`MANUAL_ADJUSTMENT`, alteração em `SystemConfig`, rotação em `PlatformCredential`, transição de `WithdrawalRequest` ou reprocessamento de `TreasurySwap`) possui registro correspondente em `AuditLog`.

---

## 9. Desafios de Engenharia e Soluções Aplicadas

Durante o desenvolvimento e a estabilização produtiva do **Dark Safe**, oito desafios complexos de engenharia de sistemas financeiros foram enfrentados e resolvidos com soluções arquiteturais limpas e sustentáveis:

### Desafio 1: Prevenção de *Race Conditions* em Webhooks Simultâneos e Saques Concorrentes
- **Problema:** Gateways Pix frequentemente disparam retentativas quase simultâneas de webhooks; adicionalmente, usuários podem clicar múltiplas vezes ou automatizar solicitações paralelas de saque tentando drenar o mesmo saldo.
- **Solução Aplicada:** Implementação de transações ACID no Prisma combinadas com atualização condicional (`where: { id, status: 'PENDING' }`) para webhooks e cálculo atômico de `balanceAfter` em `LedgerEntry` append-only. Apenas a primeira transação comita a mudança de estado; chamadas concorrentes são absorvidas de forma idempotente ou rejeitadas com `422`.

### Desafio 2: Heterogeneidade dos Gateways Pix/DePix (`pix2depix`, `depixapp`, `flipdepix`)
- **Problema:** Cada provedor possui formatos próprios de autenticação, criação de QR Code, códigos de erro e esquemas de assinatura de webhook, criando alto risco de acoplamento no núcleo de negócios.
- **Solução Aplicada:** Desenho de um *Adapter Pattern* rigoroso com interface canônica de domínio, roteamento dinâmico controlado por `SystemConfig` (com fallback transparente) e endpoints dedicados `/api/webhooks/*` que normalizam eventos para um único caso de uso atômico de liquidação.

### Desafio 3: Resiliência de Conexão WebSocket (`ws`) no `SideSwapService`
- **Problema:** Conexões WebSocket de longa duração para cotações `DEPIX_TO_LBTC` sofrem quedas silenciosas (*half-open TCP sockets*) e oscilações temporárias de liquidez.
- **Solução Aplicada:** Construção de cliente WebSocket gerenciado com *heartbeat* (`ping/pong`), reconexão com backoff exponencial + jitter, correlação de requisições por ID com timeout individual e validação de banda de *slippage* antes de confirmar qualquer swap.

### Desafio 4: Privacidade de Rede via Tor SOCKS5 sem Degradar a Estabilidade da Tesouraria
- **Problema:** Rotear `TrocadorService` e `MoneroRpcService` pela rede Tor introduz latência variável e ocasionais quedas de circuito que, em clientes HTTP convencionais, causam falhas em cascata ou duplicação de ordens.
- **Solução Aplicada:** Isolamento dos containers `darksafe-tor` e `darksafe-monero-rpc` no profile Docker `privacy-nodes` dentro da rede privada `darksafe-net`, integração via `socks-proxy-agent`, calibração de timeouts específicos para circuitos Tor e persistência antecipada do `providerRef` antes de qualquer envio de L-BTC.

### Desafio 5: Execução Confiável do `treasuryWorker` Integrado ao Next.js 15
- **Problema:** Executar workers contínuos dentro de uma aplicação Next.js exige evitar inicializações duplicadas, isolar o Edge Runtime do Node.js Runtime e garantir encerramento limpo durante deploys.
- **Solução Aplicada:** Uso oficial do hook `instrumentation.ts` (`register()`) guardado por `NEXT_RUNTIME === 'nodejs'`, controle de singleton em processo, *lease timeout* lógico no banco de dados para recuperação pós-crash e tratamento de sinais `SIGTERM`/`SIGINT` para drenamento ordenado.

### Desafio 6: Proteção de Segredos Dinâmicos com Rotação Online (Zero Re-Deploy)
- **Problema:** Editar arquivos `.env` e reiniciar containers a cada rotação de chave de gateway ou credencial RPC prejudica a disponibilidade, enquanto salvar segredos em texto plano no banco é inaceitável.
- **Solução Aplicada:** Cofre criptográfico `src/lib/crypto.ts` baseado em **AES-256-GCM** com `iv` (96 bits) e `authTag` (128 bits) únicos por registro, atendendo tanto `SystemConfig` quanto o cofre categorizado `PlatformCredential` (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`), com rotação online auditada via painel `ADMIN`.

### Desafio 7: Testabilidade Ponta a Ponta sem Exposição de Liquidez Real
- **Problema:** Homologar alterações em regras de `Plan`, webhooks, ledger e bots de Telegram diretamente com fundos reais é lento, caro e arriscado.
- **Solução Aplicada:** Modo Sandbox nativo integrado à arquitetura, com flag `isSandbox` propagada até a persistência, bloqueio rígido no `treasuryWorker` para impedir chamadas reais e endpoint administrativo exclusivo para simulação controlada de pagamentos.

### Desafio 8: Autenticação de Baixa Latência e Alta Segurança para Bots de Operadores
- **Problema:** Bots externos (ex.: Telegram) precisam gerar cobranças rapidamente sem contornar o 2FA da sessão web nem obter privilégios de saque.
- **Solução Aplicada:** Arquitetura híbrida de API Token armazenando `apiTokenHash` (SHA-256 para validação rápida em tempo constante) + `apiTokenEnc` (AES-256-GCM para gestão segura no painel), com escopo estritamente limitado à criação e leitura de cobranças do operador proprietário.

---
---

## 10. Especificação Conceitual de Payloads e Modelos de Troca (Sanitizados / NDA)

Para demonstrar a clareza de design de API e a consistência estrutural dos contratos validados por **Zod** no **Dark Safe**, esta seção apresenta os **modelos conceituais sanitizados** de requisição e resposta utilizados entre a interface web, bots externos, gateways e o motor de tesouraria.

> [!NOTE]
> Todos os valores abaixo são **100% fictícios e ilustrativos**, elaborados exclusivamente para demonstrar a ergonomia de contratos REST, a separação de dados sensíveis e a padronização de respostas.

### 10.1 Criação de Cobrança Pix (`POST /api/charges` e `POST /api/bot/charges`)

#### Request Conceitual (Validado via Zod)
```json
{
  "amountBrl": 250.00,
  "description": "Liquidação Pedido #8492",
  "externalReference": "bot-order-8492",
  "preferredGateway": null
}
```

#### Response Conceitual (`201 Created`)
```json
{
  "ok": true,
  "data": {
    "chargeId": "chg_01J9EXAMPLE0001",
    "status": "PENDING",
    "gateway": "pix2depix",
    "amountBrl": "250.00",
    "estimatedNetCommission": "242.50",
    "pixCopiaECola": "00020126580014br.gov.bcb.pix...EXEMPLO_SANITIZADO...",
    "isSandbox": false,
    "expiresAt": "2026-01-15T18:30:00.000Z",
    "createdAt": "2026-01-15T18:15:00.000Z"
  }
}
```

### 10.2 Evento Canônico Interno de Webhook Normalizado

Independentemente de o pagamento chegar por `/api/webhooks/pix2depix`, `/api/webhooks/depixapp` ou `/api/webhooks/flipdepix`, o adaptador converte o payload específico do provedor para um evento canônico validado antes de acionar a transação ACID do ledger:

```json
{
  "provider": "depixapp",
  "externalId": "gw_tx_992817263",
  "eventType": "PAYMENT_CONFIRMED",
  "paidAmountBrl": "250.00",
  "settledAsset": "DEPIX",
  "receivedAt": "2026-01-15T18:16:12.400Z",
  "signatureVerified": true,
  "idempotencyKey": "depixapp:gw_tx_992817263:PAID"
}
```

### 10.3 Extrato do Ledger Atômico de Partidas Dobradas (`GET /api/ledger`)

Cada linha do extrato evidencia a imutabilidade do livro-razão e o encadeamento matemático exato via `balanceAfter`:

```json
{
  "ok": true,
  "summary": {
    "currentBalance": "1485.00",
    "totalCommissionCredits": "2985.00",
    "totalWithdrawalDebits": "1500.00",
    "pendingEscrowAmount": "500.00"
  },
  "entries": [
    {
      "id": "ldg_01J9EXAMPLE0103",
      "type": "WITHDRAWAL_DEBIT",
      "amount": "-500.00",
      "balanceAfter": "1485.00",
      "referenceId": "wdr_01J9EXAMPLE0042",
      "description": "Solicitação de saque P2P (Canal: RETOSWAP)",
      "createdAt": "2026-01-15T18:20:00.000Z"
    },
    {
      "id": "ldg_01J9EXAMPLE0102",
      "type": "COMMISSION_CREDIT",
      "amount": "+242.50",
      "balanceAfter": "1985.00",
      "referenceId": "chg_01J9EXAMPLE0001",
      "description": "Comissão líquida cobrança Pix #chg_01J9EXAMPLE0001 (Plano Pro)",
      "createdAt": "2026-01-15T18:16:13.012Z"
    },
    {
      "id": "ldg_01J9EXAMPLE0101",
      "type": "MANUAL_ADJUSTMENT",
      "amount": "+100.00",
      "balanceAfter": "1742.50",
      "referenceId": "adj_01J9EXAMPLE0009",
      "description": "Estorno compensatório de saque rejeitado #wdr_01J9EXAMPLE0031",
      "createdAt": "2026-01-15T17:40:00.000Z"
    }
  ]
}
```

### 10.4 Estado do Pipeline de Tesouraria (`GET /api/admin/treasury/swaps`)

```json
{
  "ok": true,
  "data": {
    "swapId": "swp_01J9EXAMPLE0077",
    "chargeId": "chg_01J9EXAMPLE0001",
    "stage": "LBTC_TO_XMR",
    "status": "PROCESSING",
    "inputAsset": "L-BTC",
    "targetAsset": "XMR",
    "providerRef": "trc_order_sanitized_8841",
    "routedViaTor": true,
    "retryCount": 0,
    "timeline": [
      {
        "stage": "DEPIX_TO_LBTC",
        "service": "SideSwapService (WS)",
        "status": "COMPLETED",
        "completedAt": "2026-01-15T18:17:04.000Z"
      },
      {
        "stage": "LBTC_TO_XMR",
        "service": "TrocadorService (Tor SOCKS5)",
        "status": "PROCESSING",
        "startedAt": "2026-01-15T18:17:06.000Z"
      },
      {
        "stage": "XMR_TO_LIQUIDITY",
        "service": "MoneroRpcService (darksafe-monero-rpc)",
        "status": "PENDING"
      }
    ]
  }
}
```

### 10.5 Solicitação e Gestão de Saque P2P (`WithdrawalRequest`)

```json
{
  "ok": true,
  "data": {
    "withdrawalId": "wdr_01J9EXAMPLE0042",
    "userId": "usr_01J9OPERATOR01",
    "amount": "500.00",
    "channel": "RETOSWAP",
    "status": "IN_P2P_ESCROW",
    "escrowReference": "reto-offer-sanitized-441",
    "destinationMasked": "****-****-ENCRYPTED",
    "createdAt": "2026-01-15T18:20:00.000Z",
    "updatedAt": "2026-01-15T18:25:41.000Z"
  }
}
```

### 10.6 Sonda de Saúde Operacional (`GET /api/health`)

```json
{
  "status": "healthy",
  "timestamp": "2026-01-15T18:30:00.000Z",
  "components": {
    "database": {
      "status": "up",
      "latencyMs": 3
    },
    "treasuryWorker": {
      "status": "running",
      "mode": "production",
      "activeSwaps": 2
    },
    "privacyNodes": {
      "enabled": true,
      "torSocks5": "reachable",
      "moneroWalletRpc": "synced"
    }
  }
}
```

### 10.7 Envelope Padronizado de Erro (Zero Vazamento de Stack Trace)

```json
{
  "ok": false,
  "error": {
    "code": "INSUFFICIENT_LEDGER_BALANCE",
    "message": "Saldo disponível insuficiente para a solicitação de saque.",
    "statusCode": 422,
    "requestId": "req_01J9TRACE9912"
  }
}
```
---

## 11. Guia de Operação e Fluxos de Trabalho por Persona

A arquitetura de interfaces e permissões do **Dark Safe** foi desenhada para reduzir atrito operacional sem abrir mão do rigor de auditoria. Abaixo estão os fluxos completos executados no dia a dia por cada persona do sistema.

### 11.1 Jornada Operacional do Administrador (`ADMIN`)

#### A. Configuração Inicial e Governança de Gateways
1. Autenticação no painel administrativo com validação obrigatória de senha (`bcryptjs`) + **2FA TOTP**.
2. Cadastro das credenciais dos gateways Pix/DePix (`pix2depix`, `depixapp`, `flipdepix`) no cofre `PlatformCredential` sob a categoria `GATEWAY` (automaticamente cifradas via AES-256-GCM com `iv` e `authTag` exclusivos).
3. Definição do gateway primário e da cadeia de fallback em `SystemConfig`, além da ativação opcional do **Modo Sandbox** para validação pré-produção.
4. Configuração das credenciais de tesouraria (`CARTEIRA` para Liquid/Monero, `PRIVACIDADE` para Tor SOCKS5 e `P2P` para canais de liquidação).

#### B. Gestão de Planos (`Plan`) e Onboarding de Operadores
1. Criação de planos comerciais segmentados (`commissionRate`, `fixedFee`, `minWithdrawal`).
2. Provisionamento de contas `USER` vinculadas ao `Plan` adequado, orientando a ativação imediata do 2FA TOTP.
3. Monitoramento contínuo do volume e desempenho de cada operador nos gráficos **Recharts** do painel executivo.

#### C. Operação da Tesouraria Automatizada (`TreasurySwap`)
1. Acompanhamento em tempo real do pipeline `DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`.
2. Verificação de saúde dos serviços integrados (`LiquidWalletService`, `SideSwapService`, `TrocadorService`, `MoneroRpcService`) e do endpoint `/api/health`.
3. Em caso de anomalia externa (ex.: oscilação severa de liquidez ou queda de circuito Tor excedendo o limite de retentativas), análise do diagnóstico estruturado e acionamento de reprocessamento idempotente auditado.

#### D. Mesa de Saques P2P (`WithdrawalRequest`)
1. Triagem de solicitações `PENDING` com visualização de saldo verificado no ledger e dados de destino decifrados sob demanda.
2. Alocação da ordem em `IN_P2P_ESCROW` selecionando o canal ideal (`ROBOSATS`, `RETOSWAP` ou `OTC_MANUAL`) e registrando o `escrowReference`.
3. Encerramento como `PAID` após confirmação da liquidação ou `REJECTED` com justificativa obrigatória (disparando estorno atômico no `LedgerEntry`).

### 11.2 Jornada Operacional do Operador / Colaborador (`USER`)

1. **Acesso Seguro:** Login com 2FA TOTP e acesso imediato ao dashboard pessoal (escopo estritamente isolado ao próprio `userId`).
2. **Emissão de Cobranças (Web ou Bot):**
   - *Via Web:* Informe o valor em BRL e receba instantaneamente o QR Code visual e o texto *Pix Copia e Cola*.
   - *Via Bot (ex.: Telegram):* Gere ou rotacione o Bot API Token na aba de segurança, configure o bot para chamar `POST /api/bot/charges` com header `X-API-Key` e automatize o atendimento ao cliente final.
3. **Acompanhamento Contábil em Tempo Real:** Assim que o Pix é pago e o webhook é confirmado, o extrato `LedgerEntry` exibe o `COMMISSION_CREDIT` com o novo `balanceAfter` calculado automaticamente segundo o `Plan` vigente.
4. **Solicitação de Saque:** Ao atingir `minWithdrawal`, o operador solicita saque informando o canal P2P preferencial e os dados de recebimento (cifrados em repouso), acompanhando a evolução `PENDING -> IN_P2P_ESCROW -> PAID`.

---

## 12. Changelog de Evolução Contínua (`v1.0.0` a `v2.4.0`) e Roadmap Estratégico

O **Dark Safe** encontra-se **100% concluído, entregue e operacional em produção**, tendo atravessado um ciclo disciplinado de entregas incrementais e hardening contínuo. Sua arquitetura modular permanece estruturada para **manutenção preventiva, otimizações de tesouraria e aprimoramentos constantes de segurança**.

### 12.1 Histórico de Releases Entregues

#### `v2.4.0` — Endurecimento de Tesouraria, Reconciliação e Observabilidade de Privacidade
- Refinamento do *lease timeout* no `treasuryWorker` para recuperação pós-crash ainda mais rápida sem duplicar ordens no `TrocadorService`.
- Ampliação do endpoint `/api/health` reportando status granular de `database`, `treasuryWorker` e conectividade opcional de `darksafe-tor` e `darksafe-monero-rpc`.
- Otimização de índices compostos em `LedgerEntry` e `AuditLog` para consultas de longo prazo em alto volume.
- Aprimoramento dos scripts `pack-release.ps1` e `pack-release.sh` com checagens extras de higienização de artefatos.

#### `v2.3.0` — Cofre Categorizado `PlatformCredential` e Rotação Online
- Introdução da entidade dedicada `PlatformCredential` segregada nas categorias `CARTEIRA`, `GATEWAY`, `PRIVACIDADE` e `P2P`.
- Rotação online de segredos com geração obrigatória de novo `iv` (96-bit) e `authTag` (128-bit) AES-256-GCM e rastreamento de `rotatedAt`.
- Registro automático de eventos `CREDENTIAL_VIEWED` e `CREDENTIAL_ROTATED` na trilha imutável `AuditLog`.

#### `v2.2.0` — API Externa para Bots de Operadores (Telegram Ready)
- Lançamento das rotas `/api/bot/charges` com autenticação híbrida de alta performance (`apiTokenHash` SHA-256 + `apiTokenEnc` AES-256-GCM).
- Escopo estrito de menor privilégio (bots criam e consultam cobranças, sem acesso a saques ou painel administrativo).
- Rotação instantânea de API Token pelo próprio operador no painel.

#### `v2.1.0` — Modo Sandbox e Simulação Integrada Ponta a Ponta
- Adição da flag `isSandbox` isolada em toda a camada de persistência, dashboards Recharts e filtros do `treasuryWorker`.
- Endpoint administrativo controlado para simulação de liquidação de cobranças Sandbox exercitando Ledger, `Plan`, Webhooks e FSM de tesouraria sem fundos reais.

#### `v2.0.0` — Motor de Tesouraria Multi-Etapa e Profile Docker `privacy-nodes`
- Lançamento do `treasuryWorker` embarcado via Next.js 15 `instrumentation.ts` (`register()`).
- Integração completa do pipeline `DEPIX_TO_LBTC` (`LiquidWalletService` + `SideSwapService` via WebSocket `ws`) -> `LBTC_TO_XMR` (`TrocadorService`) -> `XMR_TO_LIQUIDITY` (`MoneroRpcService`).
- Introdução da rede Docker isolada `darksafe-net` e do profile opcional `privacy-nodes` (`darksafe-tor` + `darksafe-monero-rpc`) com `socks-proxy-agent`.

#### `v1.4.0` — Gestão de Saques P2P com Escrow Multi-Canal
- Implementação da entidade `WithdrawalRequest` com máquina de estados `PENDING -> IN_P2P_ESCROW -> PAID | REJECTED`.
- Suporte aos canais `ROBOSATS`, `RETOSWAP` e `OTC_MANUAL`, com estorno compensatório atômico no `LedgerEntry` em caso de rejeição.

#### `v1.3.0` — Orquestração Multi-Gateway Pix/DePix (Adapter Pattern)
- Expansão do adaptador inicial para arquitetura plugável suportando `pix2depix`, `depixapp` e `flipdepix`.
- Roteamento dinâmico via `SystemConfig`, fallback automático em caso de indisponibilidade e endpoints dedicados `/api/webhooks/*` com verificação de assinatura.

#### `v1.2.0` — Segurança Avançada: 2FA TOTP, Cofre AES-256-GCM e `AuditLog`
- Implementação do módulo `src/lib/crypto.ts` com cifragem autenticada AES-256-GCM para `SystemConfig`.
- Integração de **2FA TOTP (RFC 6238)** integrado ao fluxo de sessão JWT `jose` no Edge Middleware.
- Lançamento da trilha forense `AuditLog` para ações administrativas e ajustes manuais do ledger.

#### `v1.1.0` — Ledger Atômico de Partidas Dobradas e Planos Comerciais (`Plan`)
- Introdução de `LedgerEntry` append-only com cálculo transacional de `balanceAfter` (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`).
- Modelagem da entidade `Plan` e dashboards analíticos com **Recharts** para `ADMIN` e `USER`.

#### `v1.0.0` — Fundação Full-Stack Next.js 15, Prisma ORM 6 e Autenticação Edge
- Estruturação da base TypeScript 5.8 + Next.js 15 App Router + React 19 + Tailwind CSS 3.
- Autenticação JWT via `jose`, senhas com `bcryptjs`, RBAC (`ADMIN` vs `USER`) e primeira integração Pix/DePix com Dockerização inicial.

---

### 12.2 Roadmap de Evolução Contínua e Manutenção Preventiva

Com a plataforma consolidada em produção, a arquitetura modular está preparada para evoluções incrementais contínuas nas seguintes frentes:

| Frente de Evolução | Iniciativas Planejadas | Benefício Estratégico |
| :--- | :--- | :--- |
| **Otimização de Tesouraria** | Roteamento inteligente baseado em comparação dinâmica de *spread* e profundidade de liquidez entre provedores de swap; agrupamento (*batching*) configurável de saídas L-BTC para redução de taxas de rede. | Redução de custos operacionais de conversão e melhor eficiência de capital. |
| **Expansão Multi-Gateway** | Plug-in de novos provedores Pix/DePix no *Adapter Pattern* com score de saúde em tempo real (circuit breaker automático por janela deslizante). | Maior resiliência comercial e menor latência de emissão de cobranças. |
| **Segurança Contínua** | Suporte futuro a chaves de hardware WebAuthn/Passkeys para contas `ADMIN`, alertas proativos em tempo real para eventos críticos do `AuditLog` e rotação assistida de Master Key. | Elevação contínua da postura contra ameaças sofisticadas. |
| **Observabilidade & Escala** | Exportação opcional de métricas no formato OpenTelemetry/Prometheus e extração opcional do `treasuryWorker` para serviço independente caso o volume cresça para arquitetura multi-réplica. | Escalabilidade horizontal sem refatoração do domínio contábil. |
---

## 13. Matriz Completa de Regras de Negócio, Invariantes e Guia Operacional

Esta seção consolida as regras de negócio críticas que governam cada domínio do **Dark Safe**, servindo como referência técnica para revisores de arquitetura que avaliam a maturidade de engenharia do sistema.

### 13.1 Regras de Negócio por Domínio

#### Domínio A — Cobranças Pix/DePix (`Charge`)
1. **Valor Estritamente Positivo e Limitado:** Toda cobrança criada via UI ou `/api/bot/charges` deve passar por validação `Zod` exigindo valor monetário estritamente positivo e dentro dos limites operacionais configurados no sistema.
2. **Seleção Determinística de Gateway:** A cobrança utiliza o gateway primário ativo em `SystemConfig` (`pix2depix`, `depixapp` ou `flipdepix`), acionando fallback automático apenas diante de indisponibilidade real de rede ou erro `5xx` do provedor primário.
3. **Imutabilidade de Provedor Pós-Emissão:** Uma vez persistida com `gateway` e `externalId`, a cobrança só pode ser liquidada pelo endpoint de webhook correspondente ao seu gateway emissor.
4. **Expiração Sem Efeito Financeiro:** Cobranças que atingem `expiresAt` sem pagamento transitam para `EXPIRED` e nunca geram lançamentos no `LedgerEntry` nem ordens no `TreasurySwap`.
5. **Isolamento Absoluto de Sandbox:** Cobranças criadas sob Modo Sandbox recebem `isSandbox: true` de forma imutável, não podendo ser liquidadas por webhooks reais nem disparar swaps em `SideSwapService`/`TrocadorService`.

#### Domínio B — Planos Comerciais (`Plan`) e Comissionamento
6. **Cálculo Determinístico no Momento da Confirmação:** A comissão líquida do operador é calculada a partir da taxa percentual (`commissionRate`) e taxa fixa (`fixedFee`) do `Plan` vigente no instante da confirmação do pagamento, sendo gravada de forma imutável.
7. **Proteção Retroativa de Histórico:** Alterações futuras nas taxas de um `Plan` não recalculam nem distorcem lançamentos históricos já persistidos em `LedgerEntry`.
8. **Piso de Saque por Plano:** Toda solicitação em `WithdrawalRequest` é validada contra o campo `minWithdrawal` do `Plan` associado ao operador.

#### Domínio C — Livro-Razão Atômico (`LedgerEntry`)
9. **Natureza Append-Only:** Lançamentos contábeis nunca são editados ou excluídos pela aplicação. Correções operacionais ocorrem exclusivamente via novo registro `MANUAL_ADJUSTMENT`.
10. **Invariante de Saldo Corrente:** Em toda transação ACID, `balanceAfter` é obrigatoriamente igual ao `balanceAfter` anterior somado ao `amount` do novo lançamento.
11. **Proibição Estrutural de Saldo Negativo:** Nenhum débito automático (`WITHDRAWAL_DEBIT`) pode ser comitado se o `balanceAfter` resultante for menor que zero.
12. **Correlação Obrigatória:** Todo `COMMISSION_CREDIT` referencia uma `Charge`; todo `WITHDRAWAL_DEBIT` referencia um `WithdrawalRequest`; todo `MANUAL_ADJUSTMENT` exige descrição justificativa e registro simultâneo no `AuditLog`.

#### Domínio D — Tesouraria Automatizada (`TreasurySwap`)
13. **Gatilho Único por Cobrança Produtiva:** Apenas cobranças produtivas (`isSandbox: false`) confirmadas como `PAID` originam um `TreasurySwap` inicial em estado `QUEUED`.
14. **Sequenciamento Obrigatório de Etapas:** A máquina de estados progride estritamente na ordem `DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY` -> `COMPLETED`.
15. **Persistência Prévia de `providerRef`:** O identificador externo da ordem no SideSwap ou Trocador é salvo em banco antes de qualquer movimentação de fundos subsequente, garantindo retomada idempotente pós-crash.
16. **Proteção de Privacidade no Transporte:** Comunicações com `TrocadorService` e saídas do `MoneroRpcService` respeitam a política de roteamento via Tor SOCKS5 (`socks-proxy-agent` -> `darksafe-tor`) quando o profile `privacy-nodes` está ativo.

#### Domínio E — Saques P2P e Escrow (`WithdrawalRequest`)
17. **Reserva Contábil Imediata:** O saldo é debitado no momento da criação (`PENDING`), impedindo que o operador comprometa o mesmo recurso em múltiplas solicitações simultâneas.
18. **Governança Exclusiva de `ADMIN`:** Apenas administradores autenticados com 2FA podem mover saques para `IN_P2P_ESCROW` (informando `ROBOSATS`, `RETOSWAP` ou `OTC_MANUAL`), finalizar como `PAID` ou cancelar como `REJECTED`.
19. **Estorno Automático Garantido:** Toda transição para `REJECTED` (seja a partir de `PENDING` ou `IN_P2P_ESCROW`) executa atomicamente o crédito compensatório no `LedgerEntry`.
20. **Sigilo de Dados de Destino:** Informações sensíveis de destino de saque são armazenadas cifradas em `destinationInfoEnc` via AES-256-GCM.

#### Domínio F — Cofre, Bots e Auditoria
21. **Cifragem Autenticada Obrigatória:** Todo segredo em `SystemConfig` e `PlatformCredential` exige geração de novo `iv` (96-bit) e gravação de `authTag` (128-bit) a cada escrita.
22. **Escopo Mínimo de Bots:** Tokens de `/api/bot/*` jamais autorizam saques, alterações de configuração ou leitura de recursos de outros operadores.
23. **Política Zero-Secret em Logs:** Nenhum segredo decifrado, senha, segredo TOTP ou token JWT pode aparecer em `AuditLog.metadata` ou em logs de stdout/stderr.

---

### 13.2 Guia Rápido de Operação e Diagnóstico em Produção

A matriz abaixo sintetiza os procedimentos operacionais padronizados para a equipe que opera o **Dark Safe** em produção:

| Sintoma / Cenário Observado | Ponto de Verificação Inicial | Diagnóstico Provável | Ação Operacional Segura |
| :--- | :--- | :--- | :--- |
| **Cobranças Pix falhando no gateway primário** | `AuditLog` (`GATEWAY_FAILOVER_TRIGGERED`) + painel de gateways | Instabilidade ou janela de manutenção no provedor primário (`pix2depix` / `depixapp` / `flipdepix`) | Verificar se o fallback assumiu automaticamente; caso necessário, promover o gateway secundário como primário em `SystemConfig`. |
| **Webhook retornando `401 Unauthorized`** | Logs HTTP do Reverse Proxy + `PlatformCredential (GATEWAY)` | Rotação de *webhook signing secret* no provedor não refletida no cofre | Atualizar o segredo no cofre `PlatformCredential` (re-cifrado automaticamente em AES-256-GCM) e solicitar reenvio do webhook pelo provedor. |
| **Swap parado em `DEPIX_TO_LBTC`** | Painel `TreasurySwap` + logs do `SideSwapService` | Queda momentânea de WebSocket (`ws`) ou *spread* acima da banda de slippage configurada | Aguardar reconexão/backoff automático; se exceder o limite (`FAILED`), verificar liquidez Liquid e acionar retry auditado. |
| **Swap parado em `LBTC_TO_XMR`** | `GET /api/health` (`privacyNodes.torSocks5`) | Latência elevada no circuito Tor ou aguardando confirmação do depósito L-BTC no `TrocadorService` | Confirmar saúde do container `darksafe-tor`; nunca recriar ordem manualmente antes de consultar o `providerRef` salvo. |
| **Saldo XMR não liberado em `XMR_TO_LIQUIDITY`** | `GET /api/health` (`privacyNodes.moneroWalletRpc`) | Blocos de confirmação Monero ainda em andamento (*locked balance*) | Comportamento esperado do protocolo Monero; o `MoneroRpcService` concluirá automaticamente ao atingir o número mínimo de confirmações. |
| **Erro de decifragem (`authTag` inválida)** | Logs de inicialização / erro de cofre | Divergência na `ENCRYPTION_MASTER_KEY` de ambiente ou corrupção/adulteração de registro no banco | Operação bloqueada em modo *fail-closed*; validar integridade da Master Key e executar procedimento de verificação do playbook de incidentes. |
| **Operador relata erro `401` no Bot Telegram** | Painel do operador (aba API Token) | Token antigo revogado após rotação ou header `X-API-Key` ausente | Gerar/copiar o token vigente (após autenticação web + 2FA) e atualizar a variável de ambiente do bot externo. |
| **Necessidade de testar novo `Plan` sem risco** | `SystemConfig` -> Toggle Modo Sandbox | Homologação de nova taxa de comissão ou integração de bot | Habilitar Modo Sandbox em ambiente de homologação, criar cobrança simulada e usar `/api/charges/:id/simulate-pay` para validar o ledger completo. |

---
---

## 14. Glossário Arquitetural e Fintech do Dark Safe

Esta seção padroniza a terminologia técnica e financeira utilizada em toda a documentação do **Dark Safe**:

- **Adapter Pattern (Multi-Gateway):** Padrão estrutural que encapsula as APIs heterogêneas de `pix2depix`, `depixapp` e `flipdepix` sob uma interface única de domínio, permitindo roteamento dinâmico e failover transparente.
- **AES-256-GCM (AEAD):** Modo de cifragem autenticada com chave de 256 bits, vetor de inicialização (`iv`) único de 96 bits e tag de autenticação (`authTag`) de 128 bits utilizado no módulo `src/lib/crypto.ts` para proteger `SystemConfig` e `PlatformCredential`.
- **AuditLog Imutável:** Trilha forense *append-only* que registra ator, ação, entidade afetada, IP e metadados sanitizados para toda operação financeira ou administrativa crítica.
- **DePix:** Ativo digital pareado ao Real Brasileiro (BRL) emitido na **Liquid Network**, utilizado como trilho de liquidação programável após recebimento Pix.
- **Double-Entry Ledger (`LedgerEntry`):** Livro-razão contábil imutável em que cada crédito (`COMMISSION_CREDIT`), débito (`WITHDRAWAL_DEBIT`) ou ajuste (`MANUAL_ADJUSTMENT`) persiste o saldo resultante exato (`balanceAfter`) dentro de uma transação ACID.
- **Edge Middleware (`jose`):** Camada de proteção na borda do Next.js 15 que valida sessões JWT assinadas, papéis RBAC (`ADMIN` vs `USER`) e status de verificação 2FA antes de qualquer processamento de rota.
- **Escrow P2P (`WithdrawalRequest`):** Fluxo de liquidação descentralizada em que solicitações de saque transitam por `PENDING` -> `IN_P2P_ESCROW` -> `PAID` (ou `REJECTED` com estorno atômico) através de canais como `ROBOSATS`, `RETOSWAP` e `OTC_MANUAL`.
- **Instrumentation Hook (`instrumentation.ts`):** Mecanismo oficial do Next.js 15 utilizado para inicializar o `treasuryWorker` uma única vez no runtime Node.js com suporte a *graceful shutdown*.
- **L-BTC (Liquid Bitcoin):** Ativo de liquidez na Liquid Network utilizado na ponte intermediária `DEPIX_TO_LBTC` -> `LBTC_TO_XMR`.
- **Modo Sandbox (`isSandbox`):** Ambiente de simulação nativo integrado à plataforma para testar fluxos completos (Pix, webhooks, ledger, tesouraria e bots) sem movimentação de fundos reais.
- **Monero (`XMR`) & `Unlocked Balance`:** Rede focada em privacidade transacional integrada via container isolado `darksafe-monero-rpc` na etapa `XMR_TO_LIQUIDITY`; o `MoneroRpcService` aguarda confirmações suficientes até o desbloqueio efetivo do saldo.
- **Pix Copia e Cola:** Payload padronizado EMV retornado pelos adaptadores de gateway, renderizável como QR Code na web ou enviável como texto puro por bots de Telegram.
- **Privacy Nodes (`privacy-nodes`):** Profile opcional do Docker Compose que provisiona `darksafe-tor` e `darksafe-monero-rpc` na rede interna isolada `darksafe-net`, sem expor portas RPC ao host.
- **SideSwap (`SideSwapService`):** Provedor de liquidez da Liquid Network integrado via WebSocket persistente (`ws`) para execução da etapa `DEPIX_TO_LBTC`.
- **Trocador (`TrocadorService`):** Agregador de swaps utilizado na etapa `LBTC_TO_XMR`, com requisições roteadas via `socks-proxy-agent` através do container `darksafe-tor`.

---

## 15. Perguntas Frequentes para Recrutadores e Tech Leads (Technical FAQ)

Esta seção responde de forma direta às perguntas arquiteturais mais frequentes em entrevistas técnicas e revisões de portfólio sobre o **Dark Safe**.

### 1. Por que Next.js 15 Full-Stack com `instrumentation.ts` em vez de separar API, Frontend e Worker em três repositórios?
Para uma fintech entregue em regime ágil e operada com alta exigência de confiabilidade por uma equipe enxuta, o **monolito modular tipado** elimina três classes inteiras de bugs: dessincronização de schemas entre serviços, sobrecarga de filas distribuídas desnecessárias e ampliação da superfície de rede interna. Ao mesmo tempo, o `treasuryWorker`, os adaptadores de gateway e o motor contábil vivem em módulos de domínio desacoplados — permitindo extração horizontal futura sem reescrever regras de negócio.

### 2. Como o sistema garante que dois webhooks simultâneos ou dois saques paralelos nunca corrompam o saldo?
Pela combinação de dois mecanismos: (a) **atualização condicional atômica** na confirmação de cobrança (`where: { id, status: 'PENDING' }` dentro da transação ACID do Prisma), garantindo que apenas a primeira entrega do webhook gere `COMMISSION_CREDIT` e `TreasurySwap`; e (b) **Ledger append-only (`LedgerEntry`)** onde toda solicitação de saque lê o último `balanceAfter`, valida `balanceAfter - amount >= 0` e persiste o `WITHDRAWAL_DEBIT` dentro da mesma transação serializada.

### 3. Por que usar AES-256-GCM próprio no módulo `src/lib/crypto.ts` em vez de apenas variáveis `.env`?
Gateways Pix/DePix, credenciais RPC e canais P2P exigem **rotação frequente e troca dinâmica** pelo administrador via painel sem re-deploy do container. Persistir essas configurações no banco exige criptografia autenticada (AEAD) para que um eventual vazamento de backup SQL não exponha nenhum segredo e para que qualquer adulteração direta no banco seja detectada imediatamente via `authTag` inválida (*fail-closed*).

### 4. Como o `treasuryWorker` lida com quedas abruptas de container (`SIGKILL`) no meio de um swap multi-etapa?
Cada transição (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`) e cada identificador externo (`providerRef` do SideSwap/Trocador) são gravados no banco **antes** de efetuar envios irreversíveis. Após um restart, o worker detecta swaps em `PROCESSING` cujo *lease* (`updatedAt`) expirou e consulta primeiro o status do `providerRef` existente em vez de criar uma nova ordem, garantindo idempotência estrita.

### 5. Qual é o papel real do profile Docker `privacy-nodes` (`darksafe-tor` e `darksafe-monero-rpc`)?
Ele aplica **isolamento de privacidade em nível de rede**: o nó RPC de Monero e o proxy Tor SOCKS5 ficam confinados à bridge interna `darksafe-net` (zero portas publicadas no host). A aplicação conversa com serviços sensíveis de liquidez através de `socks-proxy-agent`, desacoplando o IP público da VPS das movimentações de tesouraria, enquanto ambientes de desenvolvimento/Sandbox podem subir rapidamente sem esse profile.

### 6. Por que armazenar o Bot API Token em dupla forma (`apiTokenHash` + `apiTokenEnc`)?
Porque resolve simultaneamente desempenho e governança: no caminho quente das requisições dos bots (`/api/bot/*`), o sistema autentica via índice `apiTokenHash` (SHA-256 + comparação em tempo constante) em $O(1)$ sem decifrar registros; já `apiTokenEnc` (AES-256-GCM) permite que o operador autenticado com 2FA gerencie ou consulte seu token no painel de forma segura.

### 7. Como o Modo Sandbox evita contaminar dados financeiros reais?
Todas as cobranças criadas em modo Sandbox recebem a flag imutável `isSandbox: true`. Dashboards financeiros separam métricas reais de simuladas, webhooks reais ignoram cobranças Sandbox, a rota `/api/charges/:id/simulate-pay` bloqueia qualquer cobrança produtiva (`isSandbox: false`) e o `treasuryWorker` nunca aciona Liquid, SideSwap, Trocador ou Monero RPC para registros simulados.

### 8. Como o suporte dual a SQLite (WAL) e PostgreSQL é mantido sem divergências?
Todo o acesso a dados passa pelo **Prisma ORM 6**, sem queries SQL proprietárias nos serviços de domínio, com precisão monetária rigorosa e transações curtas (nenhuma chamada HTTP externa ocorre dentro de transações abertas no banco). Assim, o mesmo artefato de release roda tanto em deploys compactos SQLite WAL quanto em PostgreSQL para alta concorrência.

---

## 16. Índice de Documentação Técnica e Contato

### Mapa Completo deste Repositório (NDA-Compliant)

| Documento | Conteúdo Principal | Público-Alvo |
| :--- | :--- | :--- |
| **[README.md](./README.md)** | Visão executiva, arquitetura completa com diagramas Mermaid, stack, módulos funcionais, contratos conceituais, QA, desafios e changelog (`v1.0.0`–`v2.4.0`). | Recrutadores, CTOs, Tech Leads e Engenheiros |
| **[docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)** | Modelo C4 (L1–L3), 9 ADRs detalhados, dicionário de dados Prisma, FMEA (15 modos de falha), contratos de fronteira, troubleshooting e escala horizontal. | Arquitetos de Software e Senior Engineers |
| **[docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md)** | Política NDA, modelo STRIDE, matriz OWASP ASVS, engenharia AES-256-GCM, JWT/2FA/RBAC, 20 testes de segurança e playbook de incidentes. | AppSec, DevSecOps e Liderança Técnica |
| **[LICENSE-NDA.md](./LICENSE-NDA.md)** | Termos de confidencialidade (Freelance NDA), propriedade intelectual e garantias de sanitização. | Jurídico, Recrutadores e Avaliadores |

---

### Sobre o Engenheiro & Contato

Este projeto foi arquitetado, desenvolvido e entregue em produção sob contrato **Freelance de Engenharia Full-Stack & Sistemas Fintech**, cobrindo integralmente o ciclo de vida: levantamento de requisitos financeiros, modelagem contábil de partidas dobradas, engenharia criptográfica, integrações multi-protocolo (REST, WebSockets, JSON-RPC, Tor SOCKS5), containerização Docker, automação de releases e hardening contínuo.

- **Especialidades Demonstradas neste Projeto:**
  - Full-Stack TypeScript (`Next.js 15`, `React 19`, `Prisma ORM 6`, `Tailwind CSS 3`, `Zod`)
  - Engenharia Fintech & Contabilidade Atômica (`Double-Entry Ledger`, Idempotência, Reconciliação, Multi-Gateway Adapters)
  - Criptografia Aplicada & Segurança Web (`AES-256-GCM`, `jose` Edge JWT, `bcryptjs`, `TOTP 2FA`, `RBAC`, `STRIDE`, `OWASP ASVS`)
  - Sistemas Assíncronos & Privacidade de Rede (`FSM Workers`, `WebSocket ws`, `Tor SOCKS5`, `Docker Network Isolation`)

> **Interessado em discutir esta arquitetura em detalhe ou contratar para projetos Fintech / Full-Stack Senior?**
> Entre em contato pelo perfil do GitHub ou LinkedIn associado a este portfólio para agendar um **Architecture Walkthrough** técnico dentro das diretrizes éticas de confidencialidade (NDA).

---

<div align="center">

**Dark Safe (DarkSafe)** — *Fintech Privacy & Digital Treasury Architecture*
Documentação Técnica Sanitizada • Freelance NDA Compliant • 100% Concluído e Operacional em Produção

</div>
---

## Apêndices Técnicos de Referência

Os apêndices a seguir aprofundam a demonstração prática da arquitetura do **Dark Safe**, oferecendo um rastreamento cronológico ponta a ponta, o mapeamento da camada de interface React 19 / Recharts e um comparativo de decisões de engenharia.

---

## Apêndice A — Walkthrough Cronológico Ponta a Ponta (Ciclo Completo de Liquidação)

Para ilustrar como todos os módulos do **Dark Safe** cooperam de forma determinística em produção, este walkthrough acompanha uma transação sanitizada fictícia de **R\$ 500,00** desde a chamada inicial de um bot de Telegram até a liquidação P2P final.

### Fase 1 — Emissão da Cobrança via Bot Externo (`T + 00m00s`)

1. **Requisição do Bot:** O bot de atendimento do operador envia `POST /api/bot/charges` com header `X-API-Key` e payload `{ amountBrl: 500.00, externalReference: "tg-90412" }`.
2. **Autenticação Híbrida:** O Route Handler computa o SHA-256 do token recebido, localiza o `User` via índice `apiTokenHash` com comparação em tempo constante (`timingSafeEqual`) e verifica se a conta está ativa.
3. **Validação `Zod`:** O schema confirma que `amountBrl` é numérico, positivo e compatível com os limites da plataforma.
4. **Roteamento Multi-Gateway:** O *Gateway Router* consulta `SystemConfig` (decifrando credenciais via `src/lib/crypto.ts` em AES-256-GCM), seleciona o gateway primário `pix2depix` e solicita a geração do QR Code.
5. **Persistência Inicial:** O registro `Charge` é salvo com `status: 'PENDING'`, `gateway: 'pix2depix'`, `externalId`, `pixCopiaECola` e `isSandbox: false`.
6. **Retorno ao Bot:** A API devolve `201 Created` em milissegundos; o bot entrega o código *Pix Copia e Cola* ao pagador final.

### Fase 2 — Pagamento Pix e Liquidação Atômica no Ledger (`T + 01m14s`)

7. **Recebimento do Webhook:** O pagador conclui o Pix; o gateway dispara `POST /api/webhooks/pix2depix` contendo o payload e a assinatura criptográfica.
8. **Barreira de Segurança:** O handler lê o *raw body*, decifra o *webhook signing secret* no cofre `PlatformCredential (GATEWAY)` (validando a `authTag` de 128 bits), verifica a assinatura HMAC em tempo constante e valida o JSON com `Zod`.
9. **Transação ACID no Prisma:**
   - Executa `UPDATE Charge SET status = 'PAID', paidAt = NOW() WHERE externalId = ? AND status = 'PENDING'`.
   - Confirma `count === 1` (garantindo idempotência caso chegue um replay simultâneo).
   - Consulta o `Plan` do operador (ex.: taxa de 3% -> comissão líquida de R\$ 485,00).
   - Lê o último `LedgerEntry.balanceAfter` do operador (ex.: R\$ 1.000,00).
   - Insere `LedgerEntry` do tipo `COMMISSION_CREDIT`, `amount: +485.00`, `balanceAfter: 1485.00`, `referenceId: charge.id`.
   - Insere `TreasurySwap` inicial vinculado ao `charge.id` com `stage: 'DEPIX_TO_LBTC'` e `status: 'QUEUED'`.
   - Insere `AuditLog` com ação `CHARGE_CONFIRMED_WEBHOOK`.
10. **Confirmação ao Gateway:** Após o commit, retorna `200 OK`.

### Fase 3 — Pipeline Automatizado de Tesouraria (`T + 01m20s` a `T + 14m30s`)

11. **Aquisição pelo `treasuryWorker`:** No ciclo seguinte do worker (iniciado via `instrumentation.ts`), o swap é reivindicado atomicamente (`QUEUED -> PROCESSING`).
12. **Etapa 1 — `DEPIX_TO_LBTC` (`T + 01m25s`):**
    - `SideSwapService` (sobre WebSocket `ws` persistente) consulta cotação em tempo real e valida o *spread* contra a banda de slippage em `SystemConfig`.
    - `LiquidWalletService` verifica saldo DePix, assina a transação parcial (PSET) e conclui o swap para L-BTC na Liquid Network.
    - O registro `TreasurySwap` é atualizado com `stage: 'LBTC_TO_XMR'`.
13. **Etapa 2 — `LBTC_TO_XMR` (`T + 03m10s`):**
    - `TrocadorService` abre requisição HTTP tunelada via `socks-proxy-agent` através do container isolado `darksafe-tor` na rede `darksafe-net`.
    - A ordem de swap é criada e seu `providerRef` é persistido imediatamente no banco **antes** do envio de L-BTC pela `LiquidWalletService`.
    - O worker monitora periodicamente o status do `providerRef` até a transmissão do depósito XMR para a carteira da plataforma.
14. **Etapa 3 — `XMR_TO_LIQUIDITY` (`T + 14m30s`):**
    - `MoneroRpcService` consulta o container interno `darksafe-monero-rpc` (inacessível pela internet) até atingir o número mínimo de confirmações e liberação do *unlocked balance*.
    - O `TreasurySwap` transita para `COMPLETED` e grava evento `TREASURY_SWAP_STAGE_ADVANCED` no `AuditLog`.

### Fase 4 — Solicitação de Saque e Liquidação P2P em Escrow (`T + 18m00s` a `T + 25m00s`)

15. **Solicitação do Operador (`T + 18m00s`):** Autenticado com JWT (`jose`) + 2FA TOTP, o operador solicita saque de R\$ 1.000,00 informando preferência pelo canal `RETOSWAP`.
16. **Reserva Contábil Atômica:** Dentro de transação ACID, o sistema valida `1000.00 >= Plan.minWithdrawal` e `1485.00 - 1000.00 >= 0`, grava `LedgerEntry` (`WITHDRAWAL_DEBIT`, `-1000.00`, `balanceAfter: 485.00`), cifra os dados de destino em `destinationInfoEnc` (AES-256-GCM) e cria `WithdrawalRequest (PENDING)`.
17. **Alocação em Escrow (`T + 20m15s`):** O `ADMIN` assume a solicitação no painel, abre a ordem P2P no canal `RETOSWAP`, registra o `escrowReference` e transita o saque para `IN_P2P_ESCROW` (`AuditLog`: `WITHDRAWAL_MOVED_TO_ESCROW`).
18. **Liquidação Final (`T + 25m00s`):** Confirmado o pagamento P2P, o `ADMIN` marca o saque como `PAID`, gravando `processedAt` e encerrando o ciclo com 100% de rastreabilidade contábil e forense.

---

## Apêndice B — Arquitetura de Interface (UI/UX Dark-First) e Mapeamento de Telas

A camada visual do **Dark Safe** foi construída com **React 19**, **Tailwind CSS 3**, **Recharts** e **Lucide React**, priorizando densidade informacional equilibrada, contraste confortável para monitoramento prolongado e feedback explícito de estado financeiro.

### B.1 Mapa de Rotas de Interface por Perfil RBAC

| Rota Conceitual | Perfil Autorizado | Objetivo da Tela | Componentes-Chave |
| :--- | :---: | :--- | :--- |
| `/login` | Público | Autenticação inicial (`bcryptjs` + JWT `jose`). | Formulário validado, tratamento de erro anti-enumeração. |
| `/2fa` | Pré-2FA | Desafio obrigatório de código TOTP de 6 dígitos. | Input numérico focado, feedback de expiração de janela. |
| `/dashboard` | `USER` | Visão resumida do operador (saldo atual, cobranças recentes, volume do período). | Cards de KPI, gráfico temporal **Recharts**, atalho de nova cobrança. |
| `/charges` | `USER` | Emissão de novas cobranças Pix e histórico com filtros. | Gerador de QR Code *Pix Copia e Cola*, badge `Sandbox`, tabela paginada. |
| `/ledger` | `USER` | Extrato contábil auditável de partidas dobradas. | Tabela cronológica com `type`, `amount` colorido (+/-) e `balanceAfter`. |
| `/withdrawals` | `USER` | Solicitação de saques P2P e acompanhamento de status. | Formulário com validação de `minWithdrawal`, badges `PENDING` / `IN_P2P_ESCROW` / `PAID` / `REJECTED`. |
| `/settings/security` | `USER` / `ADMIN` | Gestão de 2FA TOTP e Bot API Token (Telegram). | Setup QR Code TOTP, revelação controlada e rotação de API Token. |
| `/admin` | `ADMIN` | Cockpit executivo financeiro e operacional da plataforma. | Múltiplos gráficos **Recharts** (volume por gateway, receita líquida, saúde da tesouraria). |
| `/admin/treasury` | `ADMIN` | Monitor em tempo real do `treasuryWorker` e `TreasurySwap`. | Pipeline visual `DEPIX_TO_LBTC -> LBTC_TO_XMR -> XMR_TO_LIQUIDITY`, botão de retry auditado. |
| `/admin/withdrawals` | `ADMIN` | Mesa de operações P2P (`ROBOSATS`, `RETOSWAP`, `OTC_MANUAL`). | Fluxo de aprovação/escrow/rejeição com justificativa obrigatória. |
| `/admin/plans` | `ADMIN` | Gestão de `Plan` (taxas percentuais, fixas e saques mínimos). | CRUD validado via `Zod` com confirmação explícita. |
| `/admin/vault` | `ADMIN` | Cofre `PlatformCredential` (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`) e `SystemConfig`. | Valores mascarados por padrão, indicador de `rotatedAt`, toggle de Modo Sandbox. |
| `/admin/audit` | `ADMIN` | Explorador forense de `AuditLog` (somente leitura). | Filtros por ator, tipo de evento, entidade e inspeção de metadados sanitizados. |

### B.2 Catálogo de Visualizações Financeiras (`Recharts`)

- **Curva de Volume Diário/Mensal Pix/DePix:** Gráfico de área comparando volume bruto recebido versus comissões líquidas creditadas no ledger.
- **Distribuição por Gateway:** Gráfico comparativo da participação de `pix2depix`, `depixapp` e `flipdepix`, evidenciando imediatamente eventos de failover.
- **Funil de Conversão de Tesouraria:** Acompanhamento visual de swaps em `DEPIX_TO_LBTC`, `LBTC_TO_XMR`, `XMR_TO_LIQUIDITY` e `COMPLETED`.
- **Mix de Canais P2P:** Distribuição de liquidações concluídas entre `ROBOSATS`, `RETOSWAP` e `OTC_MANUAL`.

---
---

## Apêndice C — Comparativo Arquitetural: Dark Safe vs Abordagens Convencionais

Para destacar o nível de maturidade de engenharia aplicado no **Dark Safe**, a matriz abaixo contrasta as decisões implementadas no projeto com abordagens simplificadas frequentemente encontradas em sistemas financeiros menos robustos:

| Dimensão Arquitetural | Abordagem Convencional (Frágil) | Arquitetura Implementada no Dark Safe | Impacto Direto em Produção |
| :--- | :--- | :--- | :--- |
| **Controle de Saldo** | Coluna mutável `user.balance += val` sujeita a sobrescrita concorrente. | **Double-Entry Ledger (`LedgerEntry`)** append-only com `balanceAfter` em transação ACID. | Zero saldos negativos, reconciliação determinística e trilha contábil imutável. |
| **Integração Pix/DePix** | Acoplamento direto a um único provedor espalhado pelas rotas HTTP. | **Multi-Gateway Adapter Pattern** (`pix2depix`, `depixapp`, `flipdepix`) com roteamento e fallback dinâmicos. | Continuidade operacional imediata mesmo diante de quedas de provedores externos. |
| **Gestão de Segredos** | Chaves estáticas em `.env` exigindo re-deploy ou gravadas em texto plano no banco. | **Cofre Criptográfico AES-256-GCM** (`src/lib/crypto.ts`) com `iv` e `authTag` exclusivos por registro em `SystemConfig` e `PlatformCredential`. | Rotação online segura, proteção contra dump SQL e detecção instantânea de adulteração (*fail-closed*). |
| **Processamento de Tesouraria** | Scripts cron soltos sem controle de estado ou idempotência. | **`treasuryWorker`** via Next.js 15 `instrumentation.ts` dirigido por FSM persistida (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`) com *lease timeout* e `providerRef`. | Retomada limpa após quedas de container sem jamais duplicar swaps de liquidez. |
| **Privacidade de Rede** | Chamadas RPC de carteira expostas no host ou saindo pelo IP público da VPS. | **Rede isolada `darksafe-net`** + profile opcional **`privacy-nodes`** (`darksafe-tor` + `darksafe-monero-rpc`) com `socks-proxy-agent`. | Zero portas RPC expostas à internet e desacoplamento de metadados de rede na tesouraria. |
| **Autenticação de Borda** | Verificação de sessão apenas dentro de páginas client-side ou sem 2FA. | **Edge Middleware (`jose`)** + `bcryptjs` + **2FA TOTP (RFC 6238)** + RBAC (`ADMIN` vs `USER`) em dupla camada. | Bloqueio na borda antes de tocar em dados e proteção forte contra escalação de privilégio. |
| **Automação para Bots** | Compartilhamento de login/senha do operador ou tokens sem escopo. | **Bot API (`/api/bot/*`)** com armazenamento híbrido (`apiTokenHash` SHA-256 + `apiTokenEnc` AES-256-GCM) e escopo mínimo. | Autenticação $O(1)$ de baixa latência sem conceder permissão de saque ao bot. |
| **Homologação & QA** | Testes feitos manualmente em produção com pequenos valores reais. | **Modo Sandbox Integrado (`isSandbox`)** com simulação administrativa controlada de liquidação. | Validação completa de planos, ledger, dashboards e bots sem risco financeiro. |

---

## Apêndice D — Estrutura Modular Conceitual do Projeto (Blueprint Sanitizado)

Embora o código-fonte proprietário permaneça estritamente protegido sob **Freelance NDA**, o blueprint conceitual abaixo ilustra a organização limpa de diretórios e a separação de responsabilidades aplicada no repositório produtivo do **Dark Safe**:

```text
dark-safe/  (Estrutura Conceitual Sanitizada — NDA Compliant)
├── prisma/
│   ├── schema.prisma                   # Entidades: User, Plan, Charge, LedgerEntry, TreasurySwap,
│   │                                   # WithdrawalRequest, SystemConfig, PlatformCredential, AuditLog
│   └── migrations/                     # Histórico versionado de migrações SQL (SQLite WAL / PostgreSQL)
├── src/
│   ├── instrumentation.ts              # Next.js 15 Hook: inicializa treasuryWorker em NEXT_RUNTIME='nodejs'
│   ├── middleware.ts                   # Edge Middleware: validação JWT (jose), RBAC e guarda 2FA TOTP
│   ├── app/
│   │   ├── (auth)/                     # Telas de Login e desafio 2FA TOTP
│   │   ├── (dashboard)/                # Painéis React 19 + Tailwind CSS 3 + Recharts (USER e ADMIN)
│   │   │   ├── charges/                # Emissão de QR Code Pix Copia e Cola e histórico
│   │   │   ├── ledger/                 # Extrato contábil imutável com balanceAfter
│   │   │   ├── withdrawals/            # Solicitação e acompanhamento de saques P2P
│   │   │   └── admin/                  # Tesouraria, Escrow P2P, Planos, Cofre, Sandbox e AuditLog
│   │   └── api/
│   │       ├── health/                 # Sonda oficial GET /api/health (Docker HEALTHCHECK)
│   │       ├── auth/                   # Login, Logout, Setup e Verificação 2FA TOTP
│   │       ├── charges/                # CRUD de cobranças + simulação Sandbox controlada
│   │       ├── webhooks/               # Endpoints dedicados: pix2depix, depixapp, flipdepix
│   │       ├── ledger/                 # Extrato, resumo e ajustes manuais auditados
│   │       ├── withdrawals/            # Fluxo PENDING -> IN_P2P_ESCROW -> PAID | REJECTED
│   │       ├── bot/                    # API externa autenticada via X-API-Key (SHA-256 lookup)
│   │       └── admin/                  # Configs, PlatformCredential, TreasurySwaps, Plans, AuditLog
│   ├── lib/
│   │   ├── crypto.ts                   # Cofre AES-256-GCM (iv + authTag exclusivos) e hashing seguro
│   │   ├── auth.ts                     # Emissão/verificação JWT (jose), bcryptjs e TOTP RFC 6238
│   │   ├── prisma.ts                   # Singleton Prisma ORM 6 Client
│   │   └── validators/                 # Schemas estritos Zod por domínio e webhook
│   └── services/
│       ├── gateways/                   # Adapter Pattern: pix2depix, depixapp, flipdepix + Router/Fallback
│       ├── ledger/                     # Motor atômico de partidas dobradas e reconciliação
│       ├── treasury/                   # treasuryWorker (FSM), LiquidWalletService, SideSwapService (ws),
│       │                               # TrocadorService (Tor SOCKS5), MoneroRpcService
│       ├── withdrawals/                # Orquestração de canais P2P (ROBOSATS, RETOSWAP, OTC_MANUAL)
│       └── audit/                      # Serviço append-only de gravação sanitizada em AuditLog
├── scripts/
│   ├── docker-entrypoint.sh            # Validação fail-fast de env, prisma migrate deploy e boot seguro
│   ├── pack-release.ps1                # Empacotamento higienizado de release (Windows / PowerShell)
│   └── pack-release.sh                 # Empacotamento higienizado de release (Linux / Bash)
├── Dockerfile                          # Multi-stage build otimizado (non-root)
└── docker-compose.yml                  # darksafe-app, darksafe-net + profile privacy-nodes (tor, monero-rpc)
```

---
---

## Apêndice E — Guia de Revisão Técnica para Entrevistas (Architecture Review Checklist)

Este guia foi estruturado para **CTOs, Staff/Principal Engineers, Tech Leads e Recrutadores Técnicos** que desejam avaliar rapidamente a profundidade de engenharia aplicada no **Dark Safe** em cinco pilares de competência sênior.

### Pilar 1 — Engenharia Full-Stack TypeScript & Next.js 15
- **Arquitetura Unificada Tipada:** Uso avançado de Next.js 15 App Router, React 19 e TypeScript 5.8 com fronteiras claras entre apresentação, Edge Middleware (`middleware.ts`), Route Handlers (`/api/*`) e serviços de domínio.
- **Execução Background Nativa:** Inicialização disciplinada do `treasuryWorker` via hook oficial `instrumentation.ts` (`register()`), isolado no runtime Node.js (`NEXT_RUNTIME === 'nodejs'`) com suporte a *graceful shutdown* (`SIGTERM`/`SIGINT`).
- **Validação de Contratos em Runtime:** 100% das bordas HTTP (painel web, API de bots e webhooks de gateways) protegidas por schemas `Zod` estritos.
- **Visualização Financeira:** Dashboards reativos construídos com Tailwind CSS 3, Recharts e Lucide React separando claramente métricas reais de métricas Sandbox.

### Pilar 2 — Engenharia Contábil e Consistência Financeira
- **Ledger de Partidas Dobradas (`LedgerEntry`):** Adoção de livro-razão imutável (*append-only*) com cálculo atômico de `balanceAfter` para `COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT` e `MANUAL_ADJUSTMENT`.
- **Prevenção de *Race Conditions*:** Transações ACID no Prisma ORM 6 impedindo *double-spending* em saques paralelos e créditos duplicados sob rajadas de webhooks.
- **Estorno Compensatório Auditado:** Rejeições de saques P2P (`WithdrawalRequest -> REJECTED`) nunca apagam registros históricos; emitem lançamentos compensatórios rastreáveis.
- **Portabilidade Dual-Database:** Schema e transações projetados para operar tanto em SQLite (Modo WAL) quanto em PostgreSQL sem refatoração da lógica contábil.

### Pilar 3 — Sistemas Distribuídos, Integrações Multi-Protocolo e Resiliência
- **Adapter Pattern Multi-Gateway:** Desacoplamento completo dos provedores `pix2depix`, `depixapp` e `flipdepix` com roteamento configurável, fallback transparente e endpoints dedicados `/api/webhooks/*`.
- **Pipeline Assíncrono Multi-Etapa (`TreasurySwap`):** Máquina de estados finita (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`) integrando quatro protocolos distintos: HTTP REST, WebSocket persistente (`SideSwapService` via `ws`), agregador roteado via Tor (`TrocadorService`) e JSON-RPC privado (`MoneroRpcService`).
- **Idempotência Pós-Crash:** Persistência antecipada de `providerRef` e mecanismo de *lease timeout* permitindo recuperação limpa após reinicializações abruptas sem duplicar envios de liquidez.
- **Gestão de Escrow P2P:** Fluxo auditável (`PENDING` -> `IN_P2P_ESCROW` -> `PAID` | `REJECTED`) suportando `ROBOSATS`, `RETOSWAP` e `OTC_MANUAL`.

### Pilar 4 — Criptografia Aplicada e Segurança Web (OWASP ASVS)
- **Cofre Criptográfico AEAD (`src/lib/crypto.ts`):** Cifragem autenticada **AES-256-GCM** com `iv` (96-bit CSPRNG) e `authTag` (128-bit) exclusivos por registro em `SystemConfig` e `PlatformCredential` (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`).
- **Identidade e Borda:** JWT Edge-compatible via `jose`, senhas com `bcryptjs`, **2FA TOTP (RFC 6238)** e RBAC (`ADMIN` vs `USER`) em dupla camada com proteção anti-IDOR.
- **API de Bots com Menor Privilégio:** Autenticação híbrida (`apiTokenHash` SHA-256 em tempo constante + `apiTokenEnc` AES-256-GCM) restrita exclusivamente à criação e consulta de cobranças do operador proprietário.
- **Trilha Forense (`AuditLog`):** Registro imutável de 30 tipos de eventos críticos com política rigorosa *zero-secret*.

### Pilar 5 — Infraestrutura Docker, Privacidade de Rede e DevOps
- **Segmentação de Rede:** Bridge privada `darksafe-net` e profile opcional `privacy-nodes` subindo `darksafe-tor` e `darksafe-monero-rpc` sem nenhuma porta RPC exposta ao host.
- **Roteamento Privado:** Uso de `socks-proxy-agent` para tunelar comunicações sensíveis de tesouraria pelo proxy Tor interno.
- **Observabilidade e Empacotamento:** Sonda oficial `GET /api/health` integrada ao Docker `HEALTHCHECK` e scripts higienizados de release para Windows (`pack-release.ps1`) e Linux/macOS (`pack-release.sh`).

---
---

## Apêndice F — Matriz de Casos de Uso e Cenários de Borda Verificados (45 Cenários)

Esta matriz consolida 45 cenários funcionais e de borda cobertos pela engenharia do **Dark Safe** em produção, demonstrando completude de requisitos de negócio, resiliência e integridade financeira.

### F.1 Autenticação, 2FA TOTP e Sessão Edge (`UC-01` a `UC-05`)

- **`UC-01` — Login com Credenciais Válidas sem 2FA:** Valida `bcryptjs`, emite cookie JWT `HttpOnly`/`Secure` via `jose`, registra `AUTH_LOGIN_SUCCESS` em `AuditLog` e redireciona ao dashboard do papel correspondente.
- **`UC-02` — Login com 2FA TOTP Habilitado:** Emite sessão restrita (`twoFactorVerified: false`); Edge Middleware bloqueia todas as rotas até validação do código RFC 6238 em `/2fa`.
- **`UC-03` — Tentativa de Login com Senha Incorreta:** Registra `AUTH_LOGIN_FAILED` e retorna `401` genérico sem revelar se o e-mail existe na base.
- **`UC-04` — Ativação de 2FA TOTP pelo Usuário:** Gera segredo CSPRNG, exibe URI `otpauth://`, exige confirmação de código válido e somente então persiste `twoFactorSecretEnc` cifrado em AES-256-GCM.
- **`UC-05` — Acesso de `USER` a Rota `/admin/*`:** Bloqueado na borda pelo Edge Middleware (`middleware.ts`) com `403 Forbidden` antes de atingir qualquer Route Handler.

### F.2 Orquestração Multi-Gateway Pix/DePix (`UC-06` a `UC-10`)

- **`UC-06` — Emissão via Gateway Primário (`pix2depix`):** Valida `Zod`, gera QR Code *Pix Copia e Cola*, grava `Charge (PENDING)` e devolve payload padronizado.
- **`UC-07` — Failover Transparente para Gateway Secundário (`depixapp` / `flipdepix`):** Diante de timeout ou `5xx` no primário, aciona automaticamente o adaptador de fallback e grava `GATEWAY_FAILOVER_TRIGGERED`.
- **`UC-08` — Indisponibilidade Simultânea de Todos os Gateways:** Retorna `502 Bad Gateway` padronizado sem persistir cobranças órfãs corrompidas.
- **`UC-09` — Troca Dinâmica de Gateway Primário pelo `ADMIN`:** Atualização em `SystemConfig` passa a valer imediatamente para novas cobranças sem reiniciar o container `darksafe-app`.
- **`UC-10` — Expiração de Cobrança Pix Não Paga:** Transita `PENDING -> EXPIRED` sem gerar crédito no `LedgerEntry` nem criar `TreasurySwap`.

### F.3 Webhooks Assinados e Idempotência (`UC-11` a `UC-15`)

- **`UC-11` — Webhook `PAID` Válido (Primeira Entrega):** Verifica assinatura HMAC sobre *raw body*, valida `Zod`, transita `Charge` atomicamente para `PAID`, credita `COMMISSION_CREDIT` e cria `TreasurySwap (QUEUED)`.
- **`UC-12` — Webhook `PAID` Duplicado (Replay Tardio):** Identifica `Charge` já em `PAID`, retorna `200 OK` idempotente sem gerar novo lançamento contábil nem novo swap.
- **`UC-13` — Rajada Simultânea de Webhooks Idênticos:** Transação condicional `where: { externalId, status: 'PENDING' }` garante exatamente 1 execução efetiva e absorve as concorrentes como no-op.
- **`UC-14` — Webhook com Assinatura Inválida:** Rejeitado imediatamente com `401 Unauthorized` sem abrir transação Prisma.
- **`UC-15` — Webhook com Payload Malformado:** Rejeitado com `400 Bad Request` pelo validador `Zod`.

### F.4 Ledger Atômico de Partidas Dobradas (`UC-16` a `UC-20`)

- **`UC-16` — Cálculo de Comissão Segundo `Plan` Vigente:** Aplica `commissionRate` e `fixedFee` do plano do operador e grava `balanceAfter` exato.
- **`UC-17` — Alteração Posterior de `Plan`:** Novas taxas incidem apenas sobre cobranças futuras; lançamentos históricos em `LedgerEntry` permanecem inalterados.
- **`UC-18` — Ajuste Manual Administrativo (`MANUAL_ADJUSTMENT`):** Exige papel `ADMIN`, justificativa obrigatória, recálculo atômico de `balanceAfter` e gravação simultânea em `AuditLog`.
- **`UC-19` — Tentativa de Saque Acima do Saldo Disponível:** Rejeitada atomicamente com `422 Unprocessable Entity` preservando invariante `balanceAfter >= 0`.
- **`UC-20` — Reconciliação Contábil Integral:** Soma algébrica de todos os `LedgerEntry.amount` de cada usuário converge exatamente para o `balanceAfter` mais recente.

### F.5 Tesouraria Automatizada (`treasuryWorker` — `UC-21` a `UC-26`)

- **`UC-21` — Etapa 1 (`DEPIX_TO_LBTC`):** `LiquidWalletService` + `SideSwapService` (WebSocket `ws`) negociam cotação dentro da banda de slippage e liquidam L-BTC.
- **`UC-22` — Queda Temporária de WebSocket no SideSwap:** Cliente `ws` detecta via heartbeat `ping/pong`, reconecta com backoff exponencial e retoma o swap sem duplicação.
- **`UC-23` — Etapa 2 (`LBTC_TO_XMR` via Tor):** `TrocadorService` cria ordem via `socks-proxy-agent` (`darksafe-tor`), persiste `providerRef` antes do envio de L-BTC e acompanha conclusão.
- **`UC-24` — Etapa 3 (`XMR_TO_LIQUIDITY`):** `MoneroRpcService` valida confirmações e *unlocked balance* no `darksafe-monero-rpc` antes de concluir `COMPLETED`.
- **`UC-25` — Recuperação Pós-Crash (`SIGKILL`):** Após restart do container, *lease timeout* detecta swaps em `PROCESSING` e consulta o `providerRef` salvo antes de decidir o próximo passo.
- **`UC-26` — Reprocessamento Manual Auditado:** `ADMIN` reencaminha swap em `FAILED` pelo painel de tesouraria registrando `TREASURY_SWAP_MANUAL_RETRY` no `AuditLog`.

### F.6 Saques P2P e Escrow (`UC-27` a `UC-32`)

- **`UC-27` — Solicitação de Saque Válido (`PENDING`):** Debita `WITHDRAWAL_DEBIT` atomicamente, cifra `destinationInfoEnc` (AES-256-GCM) e cria `WithdrawalRequest`.
- **`UC-28` — Saques Paralelos Concorrentes:** Serialização ACID garante aprovação de apenas 1 saque quando o saldo cobre somente uma requisição.
- **`UC-29` — Alocação em Escrow P2P (`IN_P2P_ESCROW`):** `ADMIN` vincula canal (`ROBOSATS`, `RETOSWAP` ou `OTC_MANUAL`) e `escrowReference`.
- **`UC-30` — Conclusão de Liquidação (`PAID`):** `ADMIN` finaliza o saque gravando `processedAt` e trilha `WITHDRAWAL_PAID`.
- **`UC-31` — Rejeição com Estorno Automático (`REJECTED`):** Rejeição a partir de `PENDING` ou `IN_P2P_ESCROW` emite crédito compensatório atômico no `LedgerEntry`.
- **`UC-32` — Bloqueio de Transição Inválida:** Tentativa de mover saque `PAID` ou `REJECTED` para outro estado retorna `409 Conflict`.

### F.7 API Externa para Bots (`UC-33` a `UC-36`)

- **`UC-33` — Criação de Cobrança via Bot Telegram (`POST /api/bot/charges`):** Autentica via `apiTokenHash` (SHA-256 em tempo constante) e devolve *Pix Copia e Cola*.
- **`UC-34` — Consulta de Status pelo Bot (`GET /api/bot/charges/:id`):** Retorna status apenas de cobranças pertencentes ao operador dono do token (anti-IDOR).
- **`UC-35` — Rotação Instantânea de API Token:** Invalida imediatamente o hash anterior, grava novo par (`apiTokenHash`, `apiTokenEnc`) e registra `API_TOKEN_ROTATED`.
- **`UC-36` — Tentativa de Uso de Bot Token em Rota Administrativa ou de Saque:** Bloqueada com `401`/`403` (escopo mínimo estrito).

### F.8 Cofre Criptográfico, Modo Sandbox e Infraestrutura (`UC-37` a `UC-45`)

- **`UC-37` — Cadastro de Credencial em `PlatformCredential`:** Cifrado com AES-256-GCM (`iv` + `authTag` únicos) nas categorias `CARTEIRA`, `GATEWAY`, `PRIVACIDADE` ou `P2P`.
- **`UC-38` — Rotação Online de Credencial:** Re-cifra com novo `iv`, atualiza `rotatedAt` e grava `CREDENTIAL_ROTATED` sem expor segredos no `AuditLog`.
- **`UC-39` — Detecção de Adulteração no Banco (`authTag` Inválida):** Decifragem aborta em modo *fail-closed* antes de executar qualquer operação financeira.
- **`UC-40` — Simulação de Pagamento em Modo Sandbox:** `ADMIN` simula liquidação de cobrança `isSandbox: true`, validando Ledger e dashboards sem tocar em fundos reais.
- **`UC-41` — Bloqueio de Simulação em Cobrança Real:** Rota `/api/charges/:id/simulate-pay` rejeita qualquer `Charge` com `isSandbox: false`.
- **`UC-42` — Isolamento de Métricas Sandbox:** Gráficos Recharts produtivos excluem automaticamente registros `isSandbox: true`.
- **`UC-43` — Sonda `/api/health` Saudável:** Retorna `200 OK` confirmando conectividade Prisma, estado do `treasuryWorker` e alcance opcional de `privacy-nodes`.
- **`UC-44` — Boot com Profile `privacy-nodes`:** Sobe `darksafe-tor` e `darksafe-monero-rpc` confinados à bridge `darksafe-net` sem portas públicas.
- **`UC-45` — Empacotamento Higienizado de Release:** `pack-release.ps1` e `pack-release.sh` produzem pacote produtivo livre de `.env*`, bancos locais e caches.

---
---

## Apêndice G — Fichas Técnicas das 9 Entidades do Modelo Relacional (Prisma ORM 6)

Para oferecer aos avaliadores técnicos uma visão clara e estruturada da camada de dados sem expor o arquivo `schema.prisma` proprietário, cada entidade central do **Dark Safe** é detalhada abaixo em sua ficha técnica conceitual.

---

### G.1 Entidade `User`
- **Papel no Domínio:** Representa os atores autenticados da plataforma — Administradores (`ADMIN`) e Operadores/Colaboradores (`USER`).
- **Relacionamentos Principais:** `1:N` com `Charge`, `LedgerEntry`, `WithdrawalRequest` e `AuditLog`; `N:1` com `Plan`.
- **Atributos-Chave Conceituais:** `id`, `email` (`UNIQUE`), `passwordHash`, `role`, `twoFactorEnabled`, `twoFactorSecretEnc`, `apiTokenHash` (`UNIQUE`), `apiTokenEnc`, `planId`.
- **Invariantes e Regras:**
  - E-mail normalizado em minúsculas antes de persistência e busca.
  - Senhas sempre armazenadas via `bcryptjs`; segredos 2FA e cópia recuperável de Bot API Token cifrados em AES-256-GCM.
- **Estratégia de Indexação:** Índices únicos em `email` e `apiTokenHash`, garantindo login e autenticação de bots em tempo $O(1)$.

---

### G.2 Entidade `Plan`
- **Papel no Domínio:** Define a política comercial de comissionamento e liquidação aplicável a um conjunto de operadores.
- **Relacionamentos Principais:** `1:N` com `User`.
- **Atributos-Chave Conceituais:** `id`, `name` (`UNIQUE`), `commissionRate`, `fixedFee`, `minWithdrawal`, `active`.
- **Invariantes e Regras:**
  - `commissionRate` estritamente validado entre $0\%$ e $100\%$; `minWithdrawal > 0`.
  - Atualizações em um `Plan` não alteram valores históricos já registrados em `Charge` ou `LedgerEntry`.
- **Estratégia de Indexação:** Índice único em `name` e filtro rápido por `active`.

---

### G.3 Entidade `Charge`
- **Papel no Domínio:** Registro canônico de cobranças Pix/DePix geradas via interface web ou API externa de bots.
- **Relacionamentos Principais:** `N:1` com `User`; `1:1` opcional com `LedgerEntry` (`COMMISSION_CREDIT`) e `TreasurySwap`.
- **Atributos-Chave Conceituais:** `id`, `userId`, `gateway` (`pix2depix` \| `depixapp` \| `flipdepix`), `externalId`, `amountBrl`, `netAmount`, `status` (`PENDING` \| `PAID` \| `EXPIRED` \| `FAILED`), `pixCopiaECola`, `isSandbox`, `paidAt`.
- **Invariantes e Regras:**
  - Chave composta `(gateway, externalId)` única para impedir colisão entre provedores.
  - Transição `PENDING -> PAID` protegida por atualização condicional ACID (idempotência de webhook).
- **Estratégia de Indexação:** Índices em `(gateway, externalId)`, `(userId, createdAt DESC)` e `(status, isSandbox)`.

---

### G.4 Entidade `LedgerEntry`
- **Papel no Domínio:** Livro-razão contábil imutável de partidas dobradas que fundamenta todo saldo na plataforma.
- **Relacionamentos Principais:** `N:1` com `User`; referência rastreável (`referenceId`) a `Charge` ou `WithdrawalRequest`.
- **Atributos-Chave Conceituais:** `id`, `userId`, `type` (`COMMISSION_CREDIT` \| `WITHDRAWAL_DEBIT` \| `MANUAL_ADJUSTMENT`), `amount`, `balanceAfter`, `referenceId`, `description`, `createdAt`.
- **Invariantes e Regras:**
  - Estritamente *append-only* na aplicação (proibição de `UPDATE` e `DELETE`).
  - `balanceAfter` sempre calculado atomicamente na transação de escrita; débitos automáticos exigem `balanceAfter >= 0`.
- **Estratégia de Indexação:** Índice composto `(userId, createdAt DESC)` otimizando consulta do saldo atual e paginação do extrato.

---

### G.5 Entidade `TreasurySwap`
- **Papel no Domínio:** Máquina de estados persistida do motor de tesouraria (`treasuryWorker`) para conversões multi-etapa de liquidez.
- **Relacionamentos Principais:** `1:1` com `Charge` produtiva (`isSandbox: false`).
- **Atributos-Chave Conceituais:** `id`, `chargeId`, `stage` (`DEPIX_TO_LBTC` \| `LBTC_TO_XMR` \| `XMR_TO_LIQUIDITY`), `status` (`QUEUED` \| `PROCESSING` \| `COMPLETED` \| `FAILED`), `inputAmount`, `outputAmount`, `providerRef`, `retryCount`, `updatedAt`.
- **Invariantes e Regras:**
  - `providerRef` salvo antes de envios irreversíveis para garantir retomada idempotente após reinicializações.
  - `updatedAt` atua como âncora de *lease timeout* para recuperação automática pós-crash.
- **Estratégia de Indexação:** Índice composto `(status, stage, updatedAt)` otimizando o polling do `treasuryWorker`.

---

### G.6 Entidade `WithdrawalRequest`
- **Papel no Domínio:** Gerencia solicitações de saque de operadores e coordenação administrativa de liquidação P2P em escrow.
- **Relacionamentos Principais:** `N:1` com `User`; vinculado ao `LedgerEntry` (`WITHDRAWAL_DEBIT` e eventual estorno compensatório).
- **Atributos-Chave Conceituais:** `id`, `userId`, `amount`, `channel` (`ROBOSATS` \| `RETOSWAP` \| `OTC_MANUAL`), `status` (`PENDING` \| `IN_P2P_ESCROW` \| `PAID` \| `REJECTED`), `escrowReference`, `destinationInfoEnc`, `processedAt`.
- **Invariantes e Regras:**
  - Débito no ledger ocorre atomicamente na criação (`PENDING`); rejeição dispara crédito compensatório obrigatório.
  - Dados sensíveis de destino cifrados em `destinationInfoEnc` via AES-256-GCM.
- **Estratégia de Indexação:** Índices em `(status, createdAt DESC)` para fila administrativa e `(userId, createdAt DESC)` para histórico do operador.

---

### G.7 Entidade `SystemConfig`
- **Papel no Domínio:** Armazena configurações operacionais dinâmicas (gateway primário, fallback, parâmetros de tesouraria e flag de Modo Sandbox).
- **Atributos-Chave Conceituais:** `id`, `key` (`UNIQUE`), `valueEnc`, `iv`, `authTag`, `isSecret`, `updatedAt`.
- **Invariantes e Regras:**
  - Campos marcados como `isSecret` cifrados via `src/lib/crypto.ts` (AES-256-GCM com `iv` e `authTag` exclusivos).
  - Alterações auditadas automaticamente no `AuditLog` sem registrar valores secretos em texto plano.
- **Estratégia de Indexação:** Índice único em `key`.

---

### G.8 Entidade `PlatformCredential`
- **Papel no Domínio:** Cofre criptográfico categorizado para governança de segredos de integrações externas e infraestrutura.
- **Atributos-Chave Conceituais:** `id`, `name`, `category` (`CARTEIRA` \| `GATEWAY` \| `PRIVACIDADE` \| `P2P`), `payloadEnc`, `iv`, `authTag`, `rotatedAt`.
- **Invariantes e Regras:**
  - Todo registro possui `iv` (96-bit CSPRNG) e `authTag` (128-bit) únicos; rotação online gera novo par e atualiza `rotatedAt`.
  - Leitura explícita e rotação restritas a `ADMIN` com 2FA e auditadas em `AuditLog`.
- **Estratégia de Indexação:** Índice em `category` para carregamento seletivo por subsistema.

---

### G.9 Entidade `AuditLog`
- **Papel no Domínio:** Trilha forense imutável cobrindo 30 eventos padronizados de autenticação, contabilidade, tesouraria, saques P2P e cofre.
- **Relacionamentos Principais:** `N:1` opcional com `User` (`actorId`).
- **Atributos-Chave Conceituais:** `id`, `actorId`, `action`, `entityType`, `entityId`, `metadata`, `ipAddress`, `createdAt`.
- **Invariantes e Regras:**
  - Política estrita *append-only* e *zero-secret* (nenhuma senha, token ou segredo decifrado em `metadata`).
- **Estratégia de Indexação:** Índices compostos `(actorId, createdAt DESC)`, `(entityType, entityId)` e `(action, createdAt DESC)`.

---
---

## Apêndice H — Fichas de Engenharia dos 8 Serviços de Domínio e Adaptadores

Esta seção detalha o comportamento operacional, o protocolo de transporte, o tratamento de falhas e a integração com o cofre criptográfico de cada um dos oito serviços internos que compõem o motor transacional do **Dark Safe**.

---

### H.1 `Pix2DepixAdapter` (Gateway Pix/DePix)
- **Responsabilidade:** Emissão de cobranças Pix com liquidação DePix e verificação de webhooks em `/api/webhooks/pix2depix`.
- **Protocolo e Transporte:** HTTPS REST com validação estrita de payload via `Zod`.
- **Integração com Cofre:** Carrega API Key e *webhook signing secret* de `PlatformCredential (GATEWAY)` via AES-256-GCM.
- **Resiliência:** Em caso de timeout ou HTTP `5xx`, sinaliza erro recuperável ao *Gateway Router* para acionar fallback automático.
- **Modo Sandbox:** Substituído pelo simulador interno quando `isSandbox: true` (zero chamadas externas).

---

### H.2 `DepixAppAdapter` (Gateway Pix/DePix)
- **Responsabilidade:** Provedor secundário/alternativo de liquidação Pix/DePix com endpoint dedicado `/api/webhooks/depixapp`.
- **Protocolo e Transporte:** HTTPS REST normalizado para a mesma interface canônica `PaymentGatewayAdapter`.
- **Integração com Cofre:** Credenciais e segredo HMAC armazenados separadamente em `PlatformCredential (GATEWAY)`.
- **Resiliência:** Participa da cadeia de roteamento dinâmico definida em `SystemConfig`, garantindo continuidade de emissão de QR Codes.
- **Idempotência:** Traduz `externalId` do provedor para chave composta `(gateway: 'depixapp', externalId)`.

---

### H.3 `FlipDepixAdapter` (Gateway Pix/DePix)
- **Responsabilidade:** Terceiro adaptador Pix/DePix ampliando a redundância comercial e operacional da plataforma (`/api/webhooks/flipdepix`).
- **Protocolo e Transporte:** HTTPS REST com tradução determinística de estados (`PENDING`, `PAID`, `EXPIRED`, `FAILED`).
- **Integração com Cofre:** Segredos isolados em `PlatformCredential (GATEWAY)` com rotação online auditada.
- **Resiliência:** Permite balanceamento ou failover administrativo instantâneo sem alterar nenhuma linha do núcleo contábil.

---

### H.4 `AtomicLedgerEngine` (Motor Contábil de Partidas Dobradas)
- **Responsabilidade:** Executar todos os créditos (`COMMISSION_CREDIT`), débitos (`WITHDRAWAL_DEBIT`) e ajustes (`MANUAL_ADJUSTMENT`) em `LedgerEntry`.
- **Protocolo e Persistência:** Transações ACID interativas no Prisma ORM 6 (compatível com SQLite WAL e PostgreSQL).
- **Invariantes Garantidos:**
  - Cálculo atômico de `balanceAfter` a partir do último lançamento confirmado do usuário.
  - Bloqueio estrutural de saldo negativo (`balanceAfter >= 0`) em solicitações de saque.
  - Estorno compensatório automático quando um `WithdrawalRequest` transita para `REJECTED`.
- **Auditoria:** Acoplado ao `AuditLog` para registrar autoria e justificativa de todo ajuste manual.

---

### H.5 `LiquidWalletService` (Camada Liquid Network — DePix / L-BTC)
- **Responsabilidade:** Interface operacional com a Liquid Network para gestão de saldos DePix/L-BTC, assinatura de PSETs e envio de L-BTC.
- **Protocolo e Transporte:** RPC / biblioteca Liquid sobre rede privada, sem exposição pública.
- **Integração com Cofre:** Credenciais de carteira armazenadas na categoria `CARTEIRA` em `PlatformCredential` (AES-256-GCM).
- **Papel no Pipeline:** Atua diretamente nas transições `DEPIX_TO_LBTC` (junto ao `SideSwapService`) e no envio inicial de L-BTC para a ordem criada pelo `TrocadorService`.

---

### H.6 `SideSwapService` (Liquidez Liquid via WebSocket `ws`)
- **Responsabilidade:** Negociação automatizada de cotações e liquidação da etapa `DEPIX_TO_LBTC`.
- **Protocolo e Transporte:** Conexão WebSocket persistente (`ws`) com *heartbeat* `ping/pong` e correlação de mensagens por ID.
- **Resiliência:** Reconexão automática com backoff exponencial + jitter, timeout por requisição e proteção contra *slippage* fora da banda configurada em `SystemConfig`.
- **Graceful Shutdown:** Envia frame de fechamento limpo (`1000 Normal Closure`) quando o container recebe `SIGTERM`.

---

### H.7 `TrocadorService` (Agregador Swap `LBTC_TO_XMR` via Tor)
- **Responsabilidade:** Execução da conversão intermediária `LBTC_TO_XMR` preservando privacidade de rede do servidor.
- **Protocolo e Transporte:** HTTP sobre **`socks-proxy-agent`** apontando para o container interno `darksafe-tor` na bridge `darksafe-net`.
- **Idempotência Crítica:** Persiste `providerRef` no registro `TreasurySwap` **antes** de instruir o envio de L-BTC; em retomadas pós-crash, consulta sempre o `providerRef` salvo.
- **Integração com Cofre:** Parâmetros de API e privacidade armazenados em `PlatformCredential (PRIVACIDADE)` e `SystemConfig`.

---

### H.8 `MoneroRpcService` (Confirmação de Liquidez `XMR_TO_LIQUIDITY`)
- **Responsabilidade:** Monitorar recebimentos XMR, confirmações de bloco e desbloqueio de saldo (*unlocked balance*) no container `darksafe-monero-rpc`.
- **Protocolo e Transporte:** JSON-RPC interno na rede privada `darksafe-net` (zero portas publicadas no host), com tráfego outbound da carteira tunelado via `darksafe-tor`.
- **Integração com Cofre:** Credenciais RPC gerenciadas na categoria `CARTEIRA` em `PlatformCredential` (AES-256-GCM).
- **Observabilidade:** Reporta estado de sincronização sanitizado ao endpoint `GET /api/health`.

---
---

## Apêndice I — Protocolo de Manutenção Preventiva, Otimização de Tesouraria e Releases

Embora o **Dark Safe** esteja **100% concluído, entregue e operacional em produção**, sistemas fintech de alta disponibilidade exigem disciplina contínua de operação, manutenção preventiva e evolução incremental.

### I.1 Rotina de Manutenção Preventiva em Produção

#### Rotina Diária (Monitoramento Ativo)
- Verificar `GET /api/health` confirmando conectividade Prisma, status `running` do `treasuryWorker` e saúde dos nós do profile `privacy-nodes` (`darksafe-tor` e `darksafe-monero-rpc`).
- Inspecionar fila de `TreasurySwap` garantindo ausência de swaps acumulados em `RETRY_WAIT` ou `FAILED`.
- Conferir fila de `WithdrawalRequest` em `PENDING` e `IN_P2P_ESCROW` nos canais `ROBOSATS`, `RETOSWAP` e `OTC_MANUAL`.
- Revisar eventos de alerta no `AuditLog` (`GATEWAY_FAILOVER_TRIGGERED`, `AUTH_LOGIN_FAILED`, `TREASURY_SWAP_FAILED`).

#### Rotina Semanal (Integridade Contábil e Liquidez)
- Executar validação de reconciliação integral do `LedgerEntry`: confirmar que para 100% dos usuários a soma algébrica de todos os lançamentos equivale exatamente ao último `balanceAfter`.
- Confrontar o volume total de `Charge (PAID, isSandbox: false)` por gateway (`pix2depix`, `depixapp`, `flipdepix`) com os lançamentos `COMMISSION_CREDIT`.
- Avaliar taxa média de conversão e *slippage* observado no `SideSwapService` (`DEPIX_TO_LBTC`) e no `TrocadorService` (`LBTC_TO_XMR`), ajustando parâmetros de tolerância em `SystemConfig` quando necessário.
- Verificar integridade e testabilidade dos snapshots cifrados de backup (SQLite WAL ou PostgreSQL).

#### Rotina Mensal e Trimestral (Segurança e Evolução)
- Auditar dependências críticas (`next`, `react`, `prisma`, `jose`, `bcryptjs`, `zod`, `ws`, `socks-proxy-agent`) para aplicação preventiva de patches de segurança.
- Executar rotação periódica de credenciais no cofre `PlatformCredential` (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`) registrando `CREDENTIAL_ROTATED` no `AuditLog`.
- Revisar contas ativas (`ADMIN` e `USER`), validando adesão integral ao **2FA TOTP** e revogando acessos obsoletos.

---

### I.2 Checklist Oficial de Empacotamento e Deploy de Nova Release

1. **Validação em Modo Sandbox:** Exercitar criação de cobranças (Web + Bot API), simulação de pagamento (`/api/charges/:id/simulate-pay`), cálculo de `Plan`, `LedgerEntry`, fluxo de `WithdrawalRequest` e `AuditLog`.
2. **Verificação de Contratos e Tipos:** Executar checagem estrita de TypeScript 5.8 (`tsc --noEmit`) e validação dos schemas Prisma.
3. **Empacotamento Higienizado:** Rodar `pack-release.ps1` (Windows) ou `pack-release.sh` (Linux/macOS), confirmando exclusão total de `.env*`, bancos locais e artefatos temporários.
4. **Backup Pré-Upgrade:** Realizar snapshot cifrado do banco de dados antes de aplicar qualquer nova migração.
5. **Atualização Ordenada:** Enviar `SIGTERM` para *graceful drain* do `treasuryWorker`, subir a nova imagem Docker mantendo o volume persistente e a rede `darksafe-net`.
6. **Sonda Pós-Deploy:** Confirmar `200 OK` em `GET /api/health`, leitura íntegra do cofre AES-256-GCM e normalidade nos logs de inicialização.

---

## Apêndice J — Mapa Completo de Competências e Entregas de Engenharia (Resumo de Portfólio)

Este resumo consolida os dez domínios de engenharia full-stack, fintech, criptografia e infraestrutura efetivamente arquitetados e entregues em produção no projeto **Dark Safe**:

---

### 1. Engenharia Full-Stack Moderna (Next.js 15 + React 19 + TypeScript 5.8)
- Arquitetura full-stack fortemente tipada utilizando App Router, Server/Client Components, Route Handlers RESTful, Edge Middleware (`middleware.ts`) e hook `instrumentation.ts`.
- Interfaces *dark-first* responsivas em Tailwind CSS 3 com visualizações financeiras interativas em **Recharts** e iconografia **Lucide React**.
- Validação de fronteira 100% coberta por schemas **Zod**.

---

### 2. Modelagem Relacional Auditável (Prisma ORM 6)
- Desenho de schema relacional normalizado com nove entidades centrais (`User`, `Plan`, `Charge`, `LedgerEntry`, `TreasurySwap`, `WithdrawalRequest`, `SystemConfig`, `PlatformCredential`, `AuditLog`).
- Estratégia dual-database suportando **SQLite (Modo WAL)** e **PostgreSQL** sem SQL proprietário na camada de domínio.
- Índices compostos desenhados para paginação escalável de extratos, auditoria e polling do motor de tesouraria.

---

### 3. Contabilidade Atômica de Partidas Dobradas (Double-Entry Ledger)
- Implementação de `LedgerEntry` imutável (*append-only*) com cálculo transacional ACID de `balanceAfter` para `COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT` e `MANUAL_ADJUSTMENT`.
- Eliminação estrutural de saldos negativos, *double-spending* sob concorrência e divergências contábeis.
- Estorno compensatório automático e auditável em rejeições de saques P2P.

---

### 4. Orquestração Multi-Gateway Pix/DePix (Adapter Pattern)
- Integração plugável dos provedores **`pix2depix`**, **`depixapp`** e **`flipdepix`** sob interface canônica unificada.
- Roteamento dinâmico e failover transparente configuráveis em tempo real via `SystemConfig`.
- Geração padronizada de QR Code *Pix Copia e Cola* e endpoints dedicados `/api/webhooks/*` com verificação HMAC e idempotência estrita.

---

### 5. Motor de Tesouraria Automatizado (`treasuryWorker` & FSM)
- Máquina de estados persistida gerenciando conversões multi-etapa (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`).
- Orquestração de quatro serviços especializados: **`LiquidWalletService`**, **`SideSwapService`** (WebSocket `ws`), **`TrocadorService`** e **`MoneroRpcService`**.
- Recuperação idempotente pós-crash baseada em persistência prévia de `providerRef`, *lease timeout* e backoff exponencial.

---

### 6. Gestão de Saques P2P e Escrow Multi-Canal (`WithdrawalRequest`)
- Ciclo de vida auditável (`PENDING` -> `IN_P2P_ESCROW` -> `PAID` | `REJECTED`) suportando **`ROBOSATS`**, **`RETOSWAP`** e **`OTC_MANUAL`**.
- Cifragem em repouso de dados de destino (`destinationInfoEnc`) e rastreamento completo via `escrowReference` e `AuditLog`.

---

### 7. Cofre Criptográfico AEAD AES-256-GCM (`src/lib/crypto.ts`)
- Implementação de cifragem autenticada **AES-256-GCM** com `iv` CSPRNG (96 bits) e `authTag` (128 bits) exclusivos por registro.
- Proteção integral de `SystemConfig` e do cofre categorizado `PlatformCredential` (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`) com rotação online e postura *fail-closed*.

---

### 8. Identidade, Autenticação de Borda e Governança RBAC
- Sessões JWT Edge-compatible via **`jose`** em cookies `HttpOnly`/`Secure`/`SameSite=Lax`.
- Senhas com **`bcryptjs`**, suporte completo a **2FA TOTP (RFC 6238)** e controle de acesso em dupla camada (`ADMIN` vs `USER`/Operador) com prevenção de IDOR.
- Trilha forense imutável **`AuditLog`** com 30 eventos padronizados e política *zero-secret*.

---

### 9. Automação para Bots Externos e Modo Sandbox Integrado
- API externa `/api/bot/*` para bots de operadores (ex.: Telegram) usando autenticação híbrida (`apiTokenHash` SHA-256 em tempo constante + `apiTokenEnc` AES-256-GCM) com escopo de menor privilégio.
- **Modo Sandbox nativo (`isSandbox`)** permitindo simular liquidações Pix ponta a ponta com total isolamento de fundos reais.

---

### 10. Infraestrutura Docker, Privacidade de Rede e DevOps
- Containerização multi-stage com rede privada isolada **`darksafe-net`** e sonda oficial **`GET /api/health`**.
- Profile opcional **`privacy-nodes`** provisionando **`darksafe-tor`** (proxy Tor SOCKS5 consumido via `socks-proxy-agent`) e **`darksafe-monero-rpc`** sem nenhuma porta RPC exposta ao host.
- Scripts de empacotamento automatizado multi-plataforma (**`pack-release.ps1`** e **`pack-release.sh`**).

---
---

## Apêndice K — Catálogo Canônico de Códigos de Erro e Síntese das ADRs (001–009)

Para consolidar a referência rápida da plataforma em um único documento executivo, este apêndice reúne o catálogo canônico de códigos de erro de domínio retornados pelas APIs do **Dark Safe** e o resumo das nove Decisões Arquiteturais (ADRs) detalhadas em [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

---

### K.1 Catálogo Canônico de Códigos de Erro de Domínio

Todas as falhas de validação, autorização, contabilidade ou integração são mapeadas para códigos simbólicos estáveis, permitindo que o frontend React 19 e bots externos (Telegram) tratem erros de maneira determinística sem depender de mensagens de texto livres.

#### Erros de Autenticação, Sessão e Permissão
- **`AUTH_INVALID_CREDENTIALS`** (`401`): E-mail ou senha incorretos (mensagem uniforme anti-enumeração).
- **`AUTH_SESSION_EXPIRED`** (`401`): Cookie JWT (`jose`) ausente, adulterado ou expirado.
- **`AUTH_2FA_REQUIRED`** (`401`): Primeiro fator válido, porém desafio **2FA TOTP** ainda pendente.
- **`AUTH_2FA_INVALID_CODE`** (`401`): Código TOTP fora da janela RFC 6238 permitida.
- **`AUTH_BOT_TOKEN_INVALID`** (`401`): Header `X-API-Key` ausente, revogado ou divergente do `apiTokenHash`.
- **`AUTH_FORBIDDEN_ROLE`** (`403`): Usuário autenticado sem papel `ADMIN` tentando acessar rota administrativa.
- **`AUTH_RESOURCE_FORBIDDEN`** (`403`): Bloqueio anti-IDOR ao tentar acessar entidade pertencente a outro operador.

#### Erros de Validação e Webhooks
- **`VALIDATION_SCHEMA_FAILED`** (`400`): Payload rejeitado pelo schema `Zod` (campo obrigatório ausente, tipo inválido ou valor fora de faixa).
- **`WEBHOOK_SIGNATURE_INVALID`** (`401`): Falha na verificação HMAC em tempo constante sobre o *raw body* do gateway (`pix2depix`, `depixapp`, `flipdepix`).
- **`WEBHOOK_PROVIDER_UNKNOWN`** (`400`): Provedor não registrado no *Adapter Pattern*.

#### Erros Financeiros, Ledger e Saques P2P
- **`CHARGE_AMOUNT_OUT_OF_RANGE`** (`400`): Valor em BRL abaixo do mínimo ou acima do teto operacional configurado.
- **`CHARGE_GATEWAY_UNAVAILABLE`** (`502`): Indisponibilidade simultânea do gateway primário e da cadeia de fallback.
- **`CHARGE_SANDBOX_VIOLATION`** (`409`): Tentativa de simular liquidação em cobrança produtiva (`isSandbox: false`) ou com Modo Sandbox desabilitado.
- **`LEDGER_INSUFFICIENT_BALANCE`** (`422`): Solicitação de saque excede o último `balanceAfter` disponível no `LedgerEntry`.
- **`WITHDRAWAL_BELOW_PLAN_MINIMUM`** (`422`): Valor solicitado inferior ao `Plan.minWithdrawal` do operador.
- **`WITHDRAWAL_INVALID_TRANSITION`** (`409`): Violação da FSM de saque (`PENDING` -> `IN_P2P_ESCROW` -> `PAID` | `REJECTED`).
- **`WITHDRAWAL_REJECTION_REASON_REQUIRED`** (`400`): Rejeição administrativa submetida sem justificativa obrigatória para o `AuditLog`.

#### Erros de Tesouraria e Cofre Criptográfico
- **`TREASURY_SWAP_INVALID_STATE`** (`409`): Tentativa de reprocessar swap que não se encontra em estado `FAILED`.
- **`TREASURY_SLIPPAGE_EXCEEDED`** (`503`): Cotação do `SideSwapService` ou `TrocadorService` fora da banda de tolerância configurada em `SystemConfig`.
- **`CRYPTO_INTEGRITY_FAILURE`** (`500`): Falha *fail-closed* na validação da `authTag` (128 bits) AES-256-GCM ao decifrar `SystemConfig` ou `PlatformCredential`.
- **`PRIVACY_NODE_UNREACHABLE`** (`503`): Proxy `darksafe-tor` ou `darksafe-monero-rpc` temporariamente indisponível na rede `darksafe-net`.

---

### K.2 Síntese Executiva das 9 Decisões Arquiteturais (ADRs 001–009)

#### ADR-001 — Next.js 15 Full-Stack App Router + Instrumentation Hook
- **Escolha:** Unificar Web UI, API REST/Webhooks, Edge Middleware e inicialização do `treasuryWorker` (`instrumentation.ts` em `NEXT_RUNTIME='nodejs'`).
- **Ganho:** Tipagem compartilhada ponta a ponta, deploy compacto em container único (`darksafe-app`) e zero sobrecarga de brokers externos desnecessários.

#### ADR-002 — Double-Entry Ledger Atômico com Snapshot `balanceAfter`
- **Escolha:** Livro-razão *append-only* (`LedgerEntry`) com transações ACID no Prisma ORM 6.
- **Ganho:** Impossibilidade estrutural de saldos negativos, reconciliação instantânea e trilha contábil imutável.

#### ADR-003 — Multi-Gateway Pix/DePix Adapter Pattern
- **Escolha:** Interface canônica `PaymentGatewayAdapter` para `pix2depix`, `depixapp` e `flipdepix` com roteamento e fallback dinâmicos via `SystemConfig`.
- **Ganho:** Alta disponibilidade de recebimento Pix e extensibilidade imediata sem acoplamento no núcleo financeiro.

#### ADR-004 — Máquina de Estados Finita (FSM) e Idempotência na Tesouraria
- **Escolha:** Persistência de cada etapa (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`) e do `providerRef` antes de envios irreversíveis.
- **Ganho:** Recuperação limpa pós-crash (*lease timeout*) sem jamais duplicar conversões de liquidez.

#### ADR-005 — Cliente WebSocket Persistente (`ws`) para `SideSwapService`
- **Escolha:** Pool gerenciado com heartbeat `ping/pong`, correlação de requisições e reconexão com backoff exponencial.
- **Ganho:** Cotações em tempo real com controle rigoroso de *slippage* e encerramento limpo em `SIGTERM`.

#### ADR-006 — Isolamento de Privacidade via Profile Docker `privacy-nodes` e Tor SOCKS5
- **Escolha:** Rede privada `darksafe-net` confinando `darksafe-tor` e `darksafe-monero-rpc` (zero portas públicas) + `socks-proxy-agent`.
- **Ganho:** Proteção de metadados de IP e isolamento total das superfícies RPC de carteira.

#### ADR-007 — Estratégia Dual-Database Prisma ORM 6 (SQLite WAL / PostgreSQL)
- **Escolha:** Domínio agnóstico de dialeto SQL compatível com SQLite WAL (deploys enxutos) e PostgreSQL (alta concorrência).
- **Ganho:** Portabilidade imediata e caminho de escala horizontal sem reescrita de queries.

#### ADR-008 — Modo Sandbox e Simulação Integrada (`isSandbox`)
- **Escolha:** Segregação nativa de registros de teste com gatilho administrativo controlado de simulação de pagamento.
- **Ganho:** QA ponta a ponta de planos, ledger, dashboards e bots sem qualquer exposição de liquidez real.

#### ADR-009 — Autenticação Híbrida para Bots (`apiTokenHash` + `apiTokenEnc`)
- **Escolha:** Índice SHA-256 com comparação em tempo constante para o *hot path* + cópia cifrada AES-256-GCM para gestão no painel.
- **Ganho:** Autenticação $O(1)$ de baixa latência para bots de Telegram mantendo sigilo absoluto em repouso.

---

### K.3 Matriz Final de Verificação da Entrega (Status: 100% Concluído em Produção)

| Pilar da Entrega | Artefato / Capacidade | Status |
| :--- | :--- | :---: |
| **Core Full-Stack** | Next.js 15 App Router, React 19, TypeScript 5.8, Tailwind CSS 3, Recharts, Zod | **Entregue e em Produção** |
| **Contabilidade** | Prisma ORM 6, `LedgerEntry` atômico com `balanceAfter`, `Plan`, reconciliação | **Entregue e em Produção** |
| **Pagamentos** | Multi-Gateway `pix2depix` / `depixapp` / `flipdepix`, fallback e webhooks assinados | **Entregue e em Produção** |
| **Tesouraria** | `treasuryWorker` FSM (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`) | **Entregue e em Produção** |
| **Saques P2P** | `WithdrawalRequest` (`PENDING` -> `IN_P2P_ESCROW` -> `PAID` \| `REJECTED`) multi-canal | **Entregue e em Produção** |
| **Segurança** | AES-256-GCM Vault (`SystemConfig`, `PlatformCredential`), JWT `jose`, `bcryptjs`, 2FA TOTP, RBAC, `AuditLog` | **Entregue e em Produção** |
| **Automação & QA** | Bot API (`/api/bot/*`) e Modo Sandbox integrado (`isSandbox`) | **Entregue e em Produção** |
| **Infra & DevOps** | Docker `darksafe-net`, `/api/health`, profile `privacy-nodes` (Tor + Monero RPC), `pack-release` | **Entregue e em Produção** |
| **Evolução Contínua** | Arquitetura modular pronta para manutenção preventiva, otimização de tesouraria e hardening contínuo | **Ativo** |

---

<div align="center">

**Dark Safe (DarkSafe)** — *Plataforma Fintech de Liquidação Digital & Tesouraria Automatizada com Privacidade*
Documentação de Portfólio Técnico • Protegida por Freelance NDA • [ARCHITECTURE.md](./docs/ARCHITECTURE.md) • [SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md) • [LICENSE-NDA.md](./LICENSE-NDA.md)

</div>
---

## Apêndice L — Guia Conceitual de Integração para Bots de Operadores (Telegram / Automação)

Um dos diferenciais práticos do **Dark Safe** em produção é permitir que operadores/colaboradores automatizem a emissão de cobranças Pix diretamente em seus próprios bots (como bots de **Telegram** ou sistemas de atendimento), sem expor senhas de acesso humano, sem contornar o **2FA TOTP** e sem conceder permissão de saque ao bot.

### L.1 Fluxo de Provisionamento do API Token pelo Operador

1. O operador autentica-se na interface web do **Dark Safe** (senha `bcryptjs` + desafio **2FA TOTP**).
2. Na tela `/settings/security`, solicita a geração ou rotação do **Bot API Token**.
3. O backend gera 256 bits de entropia criptográfica via CSPRNG e persiste simultaneamente:
   - `apiTokenHash` (SHA-256) para validação em tempo $O(1)$ com `timingSafeEqual` nas chamadas `/api/bot/*`.
   - `apiTokenEnc` (cifrado em **AES-256-GCM** com `iv` e `authTag` exclusivos) para gestão controlada no painel autenticado.
4. O evento `API_TOKEN_CREATED` ou `API_TOKEN_ROTATED` é gravado imediatamente na trilha imutável `AuditLog`.

### L.2 Ciclo de Vida de uma Cobrança Originada por Bot

```mermaid
sequenceDiagram
    autonumber
    participant CLI as Cliente Final (Telegram)
    participant BOT as Bot do Operador
    participant API as Dark Safe (/api/bot/charges)
    participant GW as Gateway Adapter (pix2depix / depixapp / flipdepix)
    participant DB as Prisma DB (Charge + LedgerEntry)

    CLI->>BOT: Solicita pagamento (ex.: R$ 150,00)
    BOT->>API: POST /api/bot/charges (Header: X-API-Key)
    API->>API: Valida SHA-256(X-API-Key) + Zod Schema
    API->>GW: Cria cobrança Pix (com fallback automático se necessário)
    GW-->>API: Retorna Pix Copia e Cola + externalId
    API->>DB: Grava Charge (PENDING) vinculada ao operador
    API-->>BOT: 201 Created { chargeId, pixCopiaECola, expiresAt }
    BOT-->>CLI: Envia QR Code / Pix Copia e Cola

    loop Polling Controlado de Status pelo Bot
        BOT->>API: GET /api/bot/charges/{chargeId} (Header: X-API-Key)
        API->>DB: Consulta Charge com filtro anti-IDOR (userId === botOwnerId)
        API-->>BOT: 200 OK { status: "PENDING" | "PAID" | "EXPIRED" }
    end

    Note over BOT,CLI: Ao receber status PAID (confirmado via Webhook ACID), o Bot libera o serviço ao cliente
```

### L.3 Boas Práticas Exigidas na Integração de Bots Externos

- **Armazenamento Seguro no Bot:** O `X-API-Key` deve ser injetado exclusivamente via variável de ambiente segura no servidor do bot, nunca versionado em repositório Git.
- **Polling com Backoff:** Consultas a `GET /api/bot/charges/:id` devem respeitar intervalos moderados e encerrar imediatamente quando o status atingir um estado terminal (`PAID`, `EXPIRED` ou `FAILED`).
- **Correlação via `externalReference`:** Recomenda-se enviar o identificador do pedido interno do bot em `externalReference` para facilitar rastreamento cruzado no painel do operador.
- **Testes Prévios em Modo Sandbox:** Novos bots ou atualizações de fluxo devem ser validados previamente contra o ambiente em **Modo Sandbox**, exercitando criação de cobrança e liquidação simulada antes de operar com liquidez real.
- **Rotação Preventiva:** Em caso de suspeita de exposição do ambiente do bot, o operador rotaciona o token em um clique no painel web, invalidando instantaneamente o `apiTokenHash` anterior sem interromper sua própria sessão web nem afetar o saldo no `LedgerEntry`.

### L.4 Matriz de Permissões Efetivas do Bot API Token

| Operação | Permitida via `X-API-Key`? | Justificativa de Segurança |
| :--- | :---: | :--- |
| `POST /api/bot/charges` (Criar cobrança Pix) | **Sim** | Finalidade principal de automação comercial do operador. |
| `GET /api/bot/charges/:id` (Consultar própria cobrança) | **Sim** | Acompanhamento de liquidação com isolamento estrito por `userId`. |
| `POST /api/withdrawals` (Solicitar saque P2P) | **Não (Bloqueado)** | Exige sessão humana autenticada com JWT `jose` + **2FA TOTP**. |
| `GET /api/ledger` (Extrato contábil completo) | **Não (Bloqueado)** | Princípio do menor privilégio; reduz exposição caso o servidor do bot seja comprometido. |
| Qualquer rota `/api/admin/*` | **Não (Bloqueado)** | Estritamente reservado a sessões humanas com `role === 'ADMIN'` + 2FA. |

---

*Fim da Documentação Completa — Dark Safe (DarkSafe).*
---

## Apêndice M — Checklist de Provisionamento de Ambiente (Staging / Sandbox / Produção)

Este checklist resume as etapas padronizadas utilizadas pela engenharia para subir uma nova instância limpa do **Dark Safe** com segurança e previsibilidade:

1. **Preparação do Host e Perímetro TLS:**
   - Provisionar Reverse Proxy com **TLS 1.3** obrigatório e cabeçalhos de segurança (`HSTS`, `CSP`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`).
   - Configurar firewall do host expondo exclusivamente a porta HTTPS pública (`443/tcp`).
2. **Geração de Entropia Criptográfica:**
   - Gerar `ENCRYPTION_MASTER_KEY` (256 bits via CSPRNG) e `JWT_SECRET` (256 bits via CSPRNG), armazenando cópia de custódia em cofre offline independente dos backups do banco.
3. **Subida da Topologia Docker (`darksafe-net`):**
   - Para homologação rápida/Sandbox: iniciar `darksafe-app` conectado à bridge `darksafe-net`.
   - Para produção completa com privacidade em rede: ativar o profile **`--profile privacy-nodes`** subindo `darksafe-tor` e `darksafe-monero-rpc` sem portas publicadas no host.
4. **Validação Pré-Tráfego:**
   - Confirmar execução automática de `prisma migrate deploy` no entrypoint.
   - Validar `GET /api/health` retornando `200 OK` (`database: up`, `treasuryWorker: running`, `privacyNodes` alcançáveis quando ativos).
5. **Configuração Inicial Segura (`ADMIN` + 2FA):**
   - Autenticar na conta `ADMIN` inicial e habilitar imediatamente **2FA TOTP (RFC 6238)**.
   - Cadastrar credenciais dos gateways (`pix2depix`, `depixapp`, `flipdepix`), carteiras, privacidade e canais P2P em `PlatformCredential` (cifradas automaticamente em AES-256-GCM).
   - Configurar `Plan` iniciais, validar um ciclo completo em **Modo Sandbox** e, após validação, desativar o Modo Sandbox para entrada em produção.

---

*Fim da Documentação Completa — Dark Safe (DarkSafe) | Freelance NDA Compliant.*
