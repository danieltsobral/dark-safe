# Especificação Arquitetural — Dark Safe (DarkSafe)

> [!NOTE]
> Este documento detalha a arquitetura de sistemas, o modelo C4, os Registros de Decisão Arquitetural (**ADRs**), as máquinas de estados formais, as garantias de concorrência/idempotência e a estratégia de observabilidade da plataforma **Dark Safe**. Todo o conteúdo está sanitizado em conformidade com o contrato de confidencialidade ([LICENSE-NDA.md](../LICENSE-NDA.md)).

---

## Sumário

1. [Objetivos Arquiteturais e Atributos de Qualidade](#1-objetivos-arquiteturais-e-atributos-de-qualidade)
2. [Visão Arquitetural C4 (Contexto, Containers e Componentes)](#2-visão-arquitetural-c4-contexto-containers-e-componentes)
3. [Ciclo de Vida Next.js 15 App Router, Edge Middleware e Instrumentation Hook](#3-ciclo-de-vida-nextjs-15-app-router-edge-middleware-e-instrumentation-hook)
4. [Registros de Decisão Arquitetural (ADRs 001–009)](#4-registros-de-decisão-arquitetural-adrs-001009)
5. [Máquinas de Estados Formais e Matrizes de Transição](#5-máquinas-de-estados-formais-e-matrizes-de-transição)
6. [Controle de Concorrência, Idempotência e Prevenção de Race Conditions](#6-controle-de-concorrência-idempotência-e-prevenção-de-race-conditions)
7. [Observabilidade, Healthchecks e Reconciliação Contábil Contínua](#7-observabilidade-healthchecks-e-reconciliação-contábil-contínua)

---

## 1. Objetivos Arquiteturais e Atributos de Qualidade

A arquitetura do **Dark Safe** foi projetada como um sistema financeiro distribuído de alta confiabilidade (*mission-critical financial orchestration*), priorizando seis atributos de qualidade mensuráveis:

| Atributo de Qualidade | Meta Arquitetural | Mecanismo Concreto de Garantia |
| :--- | :--- | :--- |
| **Corretude Contábil** | Zero divergência entre soma dos lançamentos e saldo disponível do operador. | `LedgerEntry` imutável em transações ACID com validação do `balanceAfter`. |
| **Idempotência Ponta a Ponta** | Retentativas de webhooks ou reinicializações do worker nunca duplicam créditos ou swaps. | Chaves de idempotência determinísticas, travas de transição de estado e constraints `UNIQUE`. |
| **Resiliência Multi-Provedor** | Indisponibilidade de um gateway Pix/DePix não interrompe a geração de cobranças. | *Adapter Pattern* (`pix2depix`, `depixapp`, `flipdepix`) com roteamento configurável e fallback. |
| **Privacidade de Rede** | Tráfego sensível de tesouraria e RPCs isolado da camada pública da aplicação. | Bridge Docker privada `darksafe-net`, profile `privacy-nodes` (`darksafe-tor`, `darksafe-monero-rpc`) e `socks-proxy-agent`. |
| **Segurança em Profundidade** | Comprometimento de uma camada isolada não expõe credenciais nem permite escalação de privilégio. | AES-256-GCM por registro, JWT `jose` no Edge Middleware, RBAC estrito e TOTP 2FA. |
| **Auditabilidade Forense** | Toda mutação financeira ou administrativa possui autoria, timestamp e contexto estruturado. | Trilha `AuditLog` append-only integrada aos casos de uso críticos. |

---

## 2. Visão Arquitetural C4 (Contexto, Containers e Componentes)

### 2.1 Nível 1 — Diagrama de Contexto do Sistema

O diagrama a seguir ilustra os atores humanos, integrações externas de liquidação/tesouraria e fronteiras de confiança do **Dark Safe**.

```mermaid
flowchart TB
    subgraph Atores["Atores e Clientes"]
        ADMIN["Administrador da Plataforma\n(RBAC: ADMIN + 2FA TOTP)"]
        OP["Operador / Colaborador\n(RBAC: USER + 2FA TOTP)"]
        BOT["Bot Externo de Operador\n(ex.: Telegram Bot via API Token)"]
        PAYER["Pagador Final\n(App Bancário Pix)"]
    end

    DS["Dark Safe Platform\n(Next.js 15 Full-Stack + Ledger + Treasury Engine)"]

    subgraph Gateways["Gateways Pix / DePix"]
        GW1["pix2depix"]
        GW2["depixapp"]
        GW3["flipdepix"]
    end

    subgraph Liquidity["Provedores de Liquidez & Redes"]
        LIQUID["Liquid Network\n(DePix / L-BTC)"]
        SIDESWAP["SideSwap Liquidity\n(WebSocket API)"]
        TROCADOR["Trocador Aggregator\n(HTTP API)"]
        MONERO["Monero Network\n(XMR via Tor SOCKS5)"]
    end

    subgraph P2P["Canais de Liquidação P2P"]
        ROBO["RoboSats"]
        RETO["RetoSwap"]
        OTC["Mesa OTC Manual"]
    end

    ADMIN -->|"HTTPS + JWT + 2FA"| DS
    OP -->|"HTTPS + JWT + 2FA"| DS
    BOT -->|"HTTPS + X-API-Key"| DS
    PAYER -->|"Pix Copia e Cola / QR"| Gateways

    DS <-->|"REST + Webhooks Assinados"| Gateways
    DS <-->|"Wallet RPC / Signed Tx"| LIQUID
    DS <-->|"WebSocket (ws)"| SIDESWAP
    DS <-->|"REST API (via Tor opcional)"| TROCADOR
    DS <-->|"JSON-RPC via Tor SOCKS5"| MONERO
    ADMIN -.->|"Coordenação de Escrow P2P"| P2P
```

### 2.2 Nível 2 — Diagrama de Containers (Runtime Docker Topology)

Em produção, o sistema executa sob uma topologia de containers desacoplados na rede interna `darksafe-net`, permitindo ativar sob demanda o perfil `privacy-nodes`.

```mermaid
flowchart LR
    subgraph Host["Host / Reverse Proxy TLS"]
        RP["Reverse Proxy\n(TLS 1.3 Termination)"]
    end

    subgraph Net["Docker Isolated Network: darksafe-net"]
        subgraph AppContainer["Container: darksafe-app"]
            NEXT["Next.js 15 Server\n(App Router + Edge Middleware)"]
            WORKER["treasuryWorker\n(Next.js Instrumentation Hook)"]
            PRISMA["Prisma ORM 6 Client"]
        end

        DB[("Database Engine\nSQLite WAL / PostgreSQL")]

        subgraph PrivacyProfile["Optional Profile: privacy-nodes"]
            TOR["darksafe-tor\n(Tor SOCKS5 Proxy)"]
            XMRRPC["darksafe-monero-rpc\n(monero-wallet-rpc)"]
        end
    end

    RP -->|"HTTP Interno"| NEXT
    NEXT --> PRISMA
    WORKER --> PRISMA
    PRISMA --> DB
    WORKER -->|"socks-proxy-agent"| TOR
    WORKER -->|"JSON-RPC Interno"| XMRRPC
    XMRRPC -->|"Outbound via Tor"| TOR
```

### 2.3 Nível 3 — Decomposição de Componentes Internos

Dentro do monolito modular `darksafe-app`, as responsabilidades são estritamente separadas em camadas de domínio e infraestrutura para evitar vazamento de regras de negócio para as rotas HTTP:

| Camada / Módulo | Responsabilidade Principal | Dependências Permitidas |
| :--- | :--- | :--- |
| **Presentation Layer (`app/(dashboard)/*`)** | Interfaces React 19 + Tailwind CSS 3 + Recharts para dashboards de `ADMIN` e `USER`, formulários validados e monitoramento em tempo real. | API Route Handlers, componentes UI, hooks de estado. |
| **Edge Security Layer (`middleware.ts`)** | Interceptação de requisições, verificação de sessão JWT com `jose`, validação de papel RBAC e redirecionamento para desafio 2FA quando aplicável. | `jose`, metadados de rotas públicas/protegidas. |
| **API & Webhook Layer (`app/api/*`)** | Endpoints RESTful, validação estrita de schema com `Zod`, autenticação de sessão ou Bot API Token, verificação de assinatura de webhooks e resposta padronizada. | Domain Services, Prisma Client, Crypto Vault, Audit Service. |
| **Gateway Adapter Layer** | Abstração unificada para `pix2depix`, `depixapp` e `flipdepix`. Normaliza criação de cobranças, parse de QR Codes e tradução de eventos de webhook para o modelo canônico `Charge`. | HTTP Client, Crypto Vault (leitura de tokens de gateway). |
| **Accounting & Ledger Engine** | Execução atômica de lançamentos contábeis (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`), cálculo de comissões por `Plan` e verificação de invariante `balanceAfter`. | Prisma Interactive Transactions. |
| **Treasury Orchestration Layer (`treasuryWorker`)** | Máquina de estados de swaps (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`), orquestrando `LiquidWalletService`, `SideSwapService`, `TrocadorService` e `MoneroRpcService`. | Prisma Client, `ws`, `socks-proxy-agent`, Crypto Vault. |
| **Cryptographic Vault (`src/lib/crypto.ts`)** | Cifragem e decifragem autenticada AES-256-GCM com `iv` e `authTag` por registro, geração/verificação de hashes de API Token e derivação segura de contexto. | Node.js native `crypto`, Master Key (env). |
| **Audit & Observability Layer** | Registro estruturado de `AuditLog`, exposição de métricas de saúde em `/api/health` e suporte ao modo Sandbox. | Prisma Client, Logger estruturado. |

---

## 3. Ciclo de Vida Next.js 15 App Router, Edge Middleware e Instrumentation Hook

Uma decisão estrutural marcante do **Dark Safe** é aproveitar o ciclo de vida completo do **Next.js 15** para entregar interface web, API transacional, proteção de borda e processamento contínuo de tesouraria dentro de uma base de código unificada e fortemente tipada em TypeScript 5.8.

### 3.1 Fluxo de Requisição HTTP e Proteção de Borda

1. **Edge Middleware (`middleware.ts`):** Executa antes de qualquer Server Component ou Route Handler. Utiliza a biblioteca `jose` (compatível com Edge Runtime, sem dependência de APIs Node.js nativas) para validar a assinatura, expiração e claims (`sub`, `role`, `twoFactorVerified`) do cookie HttpOnly JWT.
2. **Segregação de Rotas:**
   - Rotas `/api/webhooks/*`: liberadas da autenticação JWT de usuário, porém submetidas obrigatoriamente à verificação criptográfica de assinatura do gateway e validação de schema `Zod` no handler.
   - Rotas `/api/bot/*`: autenticadas via API Token próprio do operador (comparação por hash + verificação de status ativo).
   - Rotas `/admin/*` e `/api/admin/*`: exigem estritamente `role === 'ADMIN'` e sessão 2FA válida.
   - Rota `/api/health`: endpoint leve de verificação de integridade para o `HEALTHCHECK` do Docker.

### 3.2 Inicialização do `treasuryWorker` via Instrumentation Hook

O Next.js 15 oferece o hook nativo `register()` em `instrumentation.ts`, executado exatamente uma vez durante o boot do servidor Node.js (`process.env.NEXT_RUNTIME === 'nodejs'`).

- **Guarda de Runtime:** O worker só é inicializado no runtime Node.js (nunca no Edge Runtime), garantindo acesso pleno a sockets TCP, clientes WebSocket (`ws`), `socks-proxy-agent` e Prisma Client.
- **Singleton & Graceful Shutdown:** Um registro de controle em memória associado a locks lógicos no banco evita a inicialização duplicada em cenários de *hot-reload* ou reinicialização rápida. Sinais `SIGTERM` e `SIGINT` disparam o drenamento ordenado (*graceful drain*) do ciclo atual de swap antes do encerramento do processo.
- **Desacoplamento de Modo Sandbox:** Quando o modo Sandbox está ativo em `SystemConfig`, o worker opera sobre o provedor simulado interno, permitindo validar transições de estado, logs e conciliações sem abrir conexões reais com Liquid, SideSwap, Trocador ou Monero RPC.

---
## 4. Registros de Decisão Arquitetural (ADRs 001–009)

Abaixo estão documentadas as nove principais decisões arquiteturais que moldaram o **Dark Safe**, com contexto técnico, decisão tomada, alternativas descartadas e trade-offs gerenciados.

---

### ADR-001: Next.js 15 Full-Stack App Router + Instrumentation Hook para Worker de Tesouraria

- **Status:** Aceito e Operacional em Produção
- **Contexto:** A plataforma requer painel web reativo para operadores e administradores, endpoints REST/Webhook de baixa latência e um processo contínuo em segundo plano (`treasuryWorker`) para executar swaps multi-etapa de tesouraria. Manter um microsserviço separado para o worker aumentaria a complexidade de deploy, sincronização de schemas Prisma e gestão de segredos em ambientes compactos.
- **Decisão:** Adotar **Next.js 15 (App Router)** com React 19 e TypeScript 5.8 como runtime unificado, inicializando o `treasuryWorker` através do hook oficial `instrumentation.ts` (`register()`) estritamente quando `NEXT_RUNTIME === 'nodejs'`.
- **Alternativas Descartadas:**
  - *Arquitetura de Microsserviços (API + Worker separado + Redis/BullMQ):* Rejeitada na fase inicial por introduzir sobrecarga operacional desnecessária para o volume de tesouraria e ampliar a superfície de ataque de rede.
  - *Cron externo via HTTP:* Rejeitado por exigir exposição de endpoint interno e não suportar conexões WebSocket persistentes (`SideSwapService`) de forma eficiente.
- **Consequências e Mitigações:**
  - **Positivas:** Tipagem compartilhada ponta a ponta, único container principal (`darksafe-app`), único cliente Prisma e acesso direto ao cofre AES-256-GCM.
  - **Trade-offs:** Escala horizontal de múltiplas réplicas exige trava distribuída no banco (já prevista via lock lógico de lease) ou extração futura do worker — mitigada pelo isolamento total da pasta de serviços de domínio.

---

### ADR-002: Ledger Atômico de Partidas Dobradas com Snapshot `balanceAfter`

- **Status:** Aceito e Operacional em Produção
- **Contexto:** Sistemas financeiros que atualizam apenas um campo numérico `user.balance` são vulneráveis a *race conditions* (dois saques simultâneos), perda de histórico e dificuldade de auditoria em caso de estornos ou ajustes manuais.
- **Decisão:** Implementar um livro-razão append-only (`LedgerEntry`) com tipos explícitos (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`), no qual toda movimentação ocorre dentro de uma transação ACID do Prisma que calcula e persiste o saldo resultante exato (`balanceAfter`) com base no último lançamento confirmado do usuário.
- **Invariante Fundamental:**
  $$\text{balanceAfter}_{n} = \text{balanceAfter}_{n-1} + \text{amount}_{n}$$
  e para todo saque: $\text{balanceAfter}_{n} \ge 0$.
- **Alternativas Descartadas:**
  - *Event Sourcing puro sem snapshot:* Rejeitado por exigir agregação completa de histórico a cada leitura de saldo.
  - *Coluna mutável simples sem ledger:* Rejeitada por incompatibilidade com requisitos de auditoria financeira.
- **Consequências:** Reconciliação contábil instantânea, trilha forense imutável e eliminação de saldos negativos por concorrência.

---

### ADR-003: Multi-Gateway Pix/DePix Adapter Pattern com Roteamento Dinâmico e Fallback

- **Status:** Aceito e Operacional em Produção
- **Contexto:** O ecossistema Pix/DePix possui múltiplos provedores (`pix2depix`, `depixapp`, `flipdepix`), cada um com contratos REST distintos, formatos próprios de payload de webhook, métodos distintos de assinatura e disponibilidade variável.
- **Decisão:** Introduzir uma interface canônica `PaymentGatewayAdapter` implementada individualmente para `pix2depix`, `depixapp` e `flipdepix`, acompanhada de uma *Factory/Router* controlada por `SystemConfig` (com suporte a gateway primário ativo, failover configurável e isolamento do provedor simulado em modo Sandbox).
- **Consequências:**
  - A lógica de negócios (`Charge`, `LedgerEntry`, `TreasurySwap`) desconhece completamente as particularidades HTTP de cada gateway.
  - Adição de um quarto provedor exige apenas a implementação de um novo adaptador e sua rota de webhook correspondente, sem tocar no núcleo contábil.

---

### ADR-004: Máquina de Estados Finita (FSM) e Chaves de Idempotência para Swaps de Tesouraria

- **Status:** Aceito e Operacional em Produção
- **Contexto:** Um swap de tesouraria atravessa três estágios assíncronos distintos (`DEPIX_TO_LBTC` -> `LBTC_TO_XMR` -> `XMR_TO_LIQUIDITY`), cada um sujeito a latência de rede, confirmação em blockchain, queda de WebSocket ou reinicialização do servidor.
- **Decisão:** Persistir explicitamente cada transição de estado e cada identificador externo (`providerRef`) na tabela `TreasurySwap` **antes** e **depois** de cada chamada externa, combinando chaves de idempotência determinísticas derivadas do `chargeId` + `stage`.
- **Consequências:** Se o container reiniciar no meio de um swap `LBTC_TO_XMR`, o `treasuryWorker` retoma exatamente da consulta de status do `providerRef` existente no Trocador, sem nunca iniciar uma segunda conversão duplicada.

---

### ADR-005: Cliente WebSocket Persistente (`ws`) para Integração com SideSwap

- **Status:** Aceito e Operacional em Produção
- **Contexto:** A conversão `DEPIX_TO_LBTC` na Liquid Network depende de cotações em tempo real (*orderbook/peg-in quotes*) e negociação interativa de transações parciais (PSET) oferecidas pela API WebSocket do SideSwap.
- **Decisão:** Construir `SideSwapService` sobre a biblioteca `ws` com máquina de reconexão automática (*heartbeat ping/pong*, backoff exponencial com jitter, fila de requisições correlacionadas por `request_id` e timeout estrito por operação).
- **Alternativas Descartadas:**
  - *Abertura de conexão efêmera por swap:* Aumentava latência, falhava sob rajadas de cobranças e dificultava o monitoramento de liquidez contínua.
- **Consequências:** Cotações instantâneas com menor *slippage*, resiliência a quedas de conexão da operadora e desconexão limpa durante *graceful shutdown*.

---

### ADR-006: Isolamento de Privacidade em Nível de Rede via Profile Docker `privacy-nodes` e Tor SOCKS5

- **Status:** Aceito e Operacional em Produção
- **Contexto:** Chamadas ao `monero-wallet-rpc` e agregadores de swap (`TrocadorService`) carregam metadados sensíveis de tesouraria. Expor o RPC de Monero no host ou rotear requisições diretamente pelo IP público da VPS compromete a privacidade operacional.
- **Decisão:** Criar uma rede Docker interna isolada (`darksafe-net`) e um profile opcional `privacy-nodes` no `docker-compose.yml` contendo os containers `darksafe-tor` (proxy Tor SOCKS5) e `darksafe-monero-rpc`. Na aplicação Node.js, todas as requisições sensíveis utilizam `socks-proxy-agent` apontando exclusivamente para o DNS interno do container Tor.
- **Consequências:** Zero portas RPC expostas à internet; separação física/lógica entre tráfego web público (HTTPS) e tráfego de liquidação/privacidade (Tor SOCKS5); facilidade de habilitar ou desabilitar nós de privacidade conforme o perfil do ambiente (ex.: staging vs produção).

---

### ADR-007: Estratégia Dual-Database com Prisma ORM 6 (SQLite WAL / PostgreSQL)

- **Status:** Aceito e Operacional em Produção
- **Contexto:** Diferentes cenários de operação do cliente demandam perfis distintos de infraestrutura: deploys *single-node* ultra-enxutos com backup por arquivo único (SQLite em modo WAL) versus ambientes escaláveis de maior concorrência (PostgreSQL).
- **Decisão:** Padronizar todo o acesso a dados sobre **Prisma ORM 6**, evitando dialetos SQL proprietários nas queries de domínio e garantindo que todas as operações críticas usem transações interativas compatíveis com ambos os motores.
- **Consequências:** Portabilidade imediata entre SQLite WAL e PostgreSQL com migração previsível e tipagem estática gerada em tempo de build.

---

### ADR-008: Modo Sandbox e Simulação Integrada com Guardas Estritos de Ambiente

- **Status:** Aceito e Operacional em Produção
- **Contexto:** Testar fluxos completos de cobrança Pix, disparo de webhooks, cálculo de comissões por `Plan`, lançamentos no `LedgerEntry`, avanço da FSM de tesouraria e saques P2P em ambiente real tem custo financeiro e risco operacional.
- **Decisão:** Embutir um **Modo Sandbox** controlado via configuração administrativa (`SystemConfig`), segregando registros simulados (`isSandbox: true`) e expondo um gatilho administrativo controlado para simular a confirmação de pagamento de uma cobrança sem acionar gateways reais nem movimentar fundos Liquid/Monero.
- **Consequências:** Redução drástica no tempo de QA e homologação de novas regras de comissão, validação segura de bots de operadores (Telegram) e demonstrações funcionais sem risco de perda financeira.

---

### ADR-009: Autenticação Híbrida para Bots Externos (Hash SHA-256 + Ciphertext AES-256-GCM)

- **Status:** Aceito e Operacional em Produção
- **Contexto:** Operadores integram bots externos (como bots de Telegram) para gerar cobranças Pix sob demanda. O sistema precisa autenticar o token com latência mínima em cada requisição, mas também permitir que o operador visualize/recupere ou rotacione seu token com segurança no painel quando autorizado (após autenticação + 2FA).
- **Decisão:** Armazenar cada API Token em dupla representação na entidade `User`: (1) um hash SHA-256 indexado (`apiTokenHash`) para busca rápida e validação sem decifragem em cada chamada da API; e (2) a versão cifrada autenticada em AES-256-GCM (`apiTokenEnc`) para recuperação controlada em sessão autenticada.
- **Consequências:** Validação em tempo $O(1)$ sem sobrecarregar o cofre criptográfico no caminho quente (*hot path*) da API de bots, mantendo proteção total contra exposição em repouso.

---
## 5. Máquinas de Estados Formais e Matrizes de Transição

Para garantir determinismo e evitar estados órfãos em operações financeiras assíncronas, o **Dark Safe** formaliza três máquinas de estados independentes, porém acopladas por eventos transacionais.

### 5.1 Ciclo de Vida de Cobrança (`Charge`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : POST /api/charges ou /api/bot/charges
    PENDING --> PAID : Webhook assinado validado (ou Simulação Sandbox)
    PENDING --> EXPIRED : Tempo limite de QR Code Pix excedido
    PENDING --> FAILED : Erro definitivo reportado pelo gateway
    PAID --> [*] : Dispara LedgerEntry + TreasurySwap
    EXPIRED --> [*]
    FAILED --> [*]
```

| Estado Atual | Evento / Gatilho | Próximo Estado | Efeito Colateral Atômico |
| :--- | :--- | :--- | :--- |
| `PENDING` | Webhook `PAID` válido + assinatura OK | `PAID` | Insere `LedgerEntry (COMMISSION_CREDIT)` + cria `TreasurySwap (QUEUED)` + `AuditLog`. |
| `PENDING` | Webhook `EXPIRED` ou sweep de expiração | `EXPIRED` | Nenhum lançamento financeiro; encerra janela de pagamento. |
| `PENDING` | Falha definitiva na liquidação do gateway | `FAILED` | Registra motivo estruturado para observabilidade. |
| `PAID` | Webhook duplicado (replay) | `PAID` (No-Op) | Retorna `200 OK` idempotente; **zero** efeito financeiro adicional. |

### 5.2 Matriz de Transição do Pipeline de Tesouraria (`TreasurySwap`)

| Etapa (`stage`) | Status | Ação do `treasuryWorker` | Condição de Avanço | Tratamento de Falha |
| :--- | :--- | :--- | :--- | :--- |
| `DEPIX_TO_LBTC` | `QUEUED` -> `PROCESSING` | Solicita cotação e executa swap via `SideSwapService` (WS) + `LiquidWalletService`. | Tx Liquid confirmada e saldo L-BTC creditado. | Incrementa `retryCount`; aplica backoff; após limite, marca `FAILED`. |
| `LBTC_TO_XMR` | `PROCESSING` | Cria ordem no `TrocadorService` (roteado via Tor SOCKS5), envia L-BTC e monitora `providerRef`. | Ordem concluída no agregador e tx XMR transmitida. | Retoma consulta pelo `providerRef` existente (nunca recria ordem duplicada). |
| `XMR_TO_LIQUIDITY` | `PROCESSING` -> `COMPLETED` | Valida confirmações suficientes no `MoneroRpcService` (`darksafe-monero-rpc`) e consolida liquidez disponível. | Número mínimo de confirmações atingido. | Reconsulta periodicamente até desbloqueio do saldo na carteira Monero. |

### 5.3 Matriz de Transição de Saques P2P (`WithdrawalRequest`)

| Estado Atual | Ator Autorizado | Próximo Estado | Impacto no Ledger (`LedgerEntry`) |
| :--- | :--- | :--- | :--- |
| *(Novo)* | `USER` / `ADMIN` | `PENDING` | Emite `WITHDRAWAL_DEBIT` atômico; valida `balanceAfter >= 0`. |
| `PENDING` | `ADMIN` | `IN_P2P_ESCROW` | Sem novo lançamento (saldo já reservado); registra `channel` (`ROBOSATS` \| `RETOSWAP` \| `OTC_MANUAL`) e `escrowReference`. |
| `IN_P2P_ESCROW` | `ADMIN` | `PAID` | Sem novo lançamento; finaliza liquidação, grava `processedAt` e `AuditLog`. |
| `PENDING` ou `IN_P2P_ESCROW` | `ADMIN` | `REJECTED` | Emite `MANUAL_ADJUSTMENT` positivo compensatório restaurando o `balanceAfter` + `AuditLog` com justificativa. |

---

## 6. Controle de Concorrência, Idempotência e Prevenção de Race Conditions

Em sistemas fintech, bugs de concorrência traduzem-se diretamente em perda financeira. O **Dark Safe** implementa quatro linhas de defesa contra *race conditions*:

### 6.1 Deduplicação Atômica de Webhooks

Gateways de pagamento frequentemente entregam o mesmo webhook múltiplas vezes (*at-least-once delivery*), às vezes com diferença de poucos milissegundos.

- **Estratégia Aplicada:** A atualização da cobrança utiliza `updateMany` / transição condicional exigindo `status: 'PENDING'` dentro da transação interativa do Prisma. Apenas a requisição que efetivamente altera `count === 1` prossegue para criar o `LedgerEntry` e o `TreasurySwap`. Qualquer requisição concorrente recebe `count === 0`, encerra a transação sem efeito colateral e devolve `200 OK` ao gateway.

### 6.2 Serialização de Débitos no Ledger

Para impedir que duas solicitações simultâneas de saque drenem o mesmo saldo:

- A leitura do último `LedgerEntry` do usuário, a verificação de saldo disponível, a inserção do novo `WITHDRAWAL_DEBIT` com `balanceAfter` atualizado e a criação do `WithdrawalRequest` ocorrem integralmente dentro de uma única transação atômica com nível de isolamento adequado (serialização de escrita no SQLite WAL ou isolamento `Serializable` / `SELECT ... FOR UPDATE` no PostgreSQL).

### 6.3 Lease Lógico no `treasuryWorker`

Para impedir que dois ciclos do worker (ou duas instâncias durante um rolling deploy) processem o mesmo `TreasurySwap`:

- O worker reivindica um swap atualizando atomicamente `status: 'QUEUED' -> 'PROCESSING'` acompanhado de timestamp de atualização (`updatedAt`).
- Swaps presos em `PROCESSING` além do *lease timeout* configurável passam por rotina de reconciliação que consulta primeiro o `providerRef` externo antes de decidir por retomada ou alerta, garantindo idempotência absoluta mesmo em cenários de crash abrupto (*SIGKILL*).

### 6.4 Idempotência na API de Bots

Bots de Telegram ou automações de operadores frequentemente enfrentam instabilidade de rede e reenviam a criação de cobranças. A API suporta correlação de referência externa / chave de idempotência para evitar geração de múltiplos QR Codes Pix duplicados para o mesmo pedido do cliente final.

---

## 7. Observabilidade, Healthchecks e Reconciliação Contábil Contínua

### 7.1 Endpoint `/api/health` e Integração Docker

O endpoint `GET /api/health` foi projetado como sonda oficial para o `HEALTHCHECK` do Docker Compose e monitores externos de disponibilidade:

- Verifica conectividade ativa com o banco de dados Prisma (`SELECT 1`).
- Reporta estado operacional do `treasuryWorker` (ativo, em modo Sandbox ou em backoff).
- Quando o profile `privacy-nodes` está habilitado, verifica a alcançabilidade interna do proxy `darksafe-tor` e do `darksafe-monero-rpc` sem expor credenciais nem endereços sensíveis na resposta JSON.

### 7.2 Reconciliação Contábil e Operacional

A arquitetura favorece reconciliação determinística em três níveis:

1. **Reconciliação Interna de Ledger:** Verificação periódica de que, para todo `User`, a soma algébrica de todos os seus registros `LedgerEntry.amount` é estritamente igual ao `balanceAfter` do registro mais recente.
2. **Reconciliação Gateway vs `Charge`:** Comparação entre cobranças `PAID` registradas por gateway (`pix2depix`, `depixapp`, `flipdepix`) e os lançamentos `COMMISSION_CREDIT` correspondentes (relação 1:1 estrita para cobranças produtivas).
3. **Reconciliação Tesouraria vs Saques P2P:** Confronto contínuo entre volume consolidado em `TreasurySwap (COMPLETED)` e obrigações de liquidação em `WithdrawalRequest (PENDING | IN_P2P_ESCROW | PAID)`, fornecendo ao administrador visibilidade clara de cobertura de liquidez em tempo real.

---

*Consulte também [README.md](../README.md) para a visão executiva completa e [SECURITY_AND_NDA.md](./SECURITY_AND_NDA.md) para o modelo de ameaças STRIDE e detalhes criptográficos.*
---

## 8. Dicionário de Dados Conceitual e Invariantes Relacionais (Prisma ORM 6)

A integridade de uma plataforma fintech começa na modelagem de persistência. O schema Prisma do **Dark Safe** foi desenhado com separação rigorosa entre **identidade**, **operações transacionais**, **livro-razão imutável**, **estado de tesouraria**, **cofre criptográfico** e **auditoria forense**.

### 8.1 Especificação Detalhada das Entidades

#### 1. `User` (Identidade, RBAC, 2FA e Automação)
- **Propósito:** Representa administradores (`ADMIN`) e operadores/colaboradores (`USER`).
- **Campos Críticos:**
  - `id` (PK, identificador único opaco), `email` (`UNIQUE`, normalizado em lowercase).
  - `passwordHash`: gerado exclusivamente por `bcryptjs` com salt único.
  - `role`: enum estrito `ADMIN | USER`.
  - `twoFactorEnabled` + `twoFactorSecretEnc`: controle de 2FA TOTP com segredo cifrado via AES-256-GCM.
  - `apiTokenHash` (`UNIQUE`, indexado para busca $O(1)$) + `apiTokenEnc` (cifrado via AES-256-GCM para exibição controlada no painel).
  - `planId` (FK -> `Plan`): determina as regras de comissão e limites de saque aplicáveis ao operador.

#### 2. `Plan` (Regras Comerciais e Comissionamento)
- **Propósito:** Permite segmentar operadores em diferentes níveis de comissão sem hardcode na lógica de negócios.
- **Invariantes:**
  - `commissionRate` validada em faixa segura ($0 \le r \le 100\%$).
  - `minWithdrawal` estritamente positivo, aplicado na validação de criação de `WithdrawalRequest`.
  - Alterações em um `Plan` afetam apenas cobranças futuras; cobranças já confirmadas preservam seu `netAmount` histórico imutável.

#### 3. `Charge` (Cobranças Pix/DePix)
- **Propósito:** Registro canônico de toda cobrança gerada por qualquer gateway (`pix2depix`, `depixapp`, `flipdepix`) ou pelo simulador Sandbox.
- **Invariantes:**
  - `(gateway, externalId)` possui restrição de unicidade para impedir duplicação de eventos de gateway.
  - `isSandbox` (`Boolean`) isola cobranças de teste das métricas produtivas e impede disparo de swaps reais.
  - `status` obedece estritamente à FSM `PENDING -> PAID | EXPIRED | FAILED`.

#### 4. `LedgerEntry` (Livro-Razão de Partidas Dobradas)
- **Propósito:** Fonte única de verdade (*Single Source of Truth*) para o saldo de cada operador.
- **Invariantes:**
  - Entidade **estritamente append-only** na camada de aplicação (sem `UPDATE` ou `DELETE`).
  - `type` restrito a `COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`.
  - `balanceAfter` sempre calculado atomicamente dentro de transação Prisma ACID.
  - Índice composto `(userId, createdAt DESC)` otimizando a leitura do saldo corrente e a paginação do extrato.

#### 5. `TreasurySwap` (Orquestração Multi-Etapa de Liquidez)
- **Propósito:** Persiste o estado completo de cada conversão automatizada disparada após a liquidação de uma `Charge` produtiva.
- **Invariantes:**
  - Relação controlada com `chargeId` impedindo múltiplos swaps para a mesma cobrança.
  - `stage` restrito a `DEPIX_TO_LBTC | LBTC_TO_XMR | XMR_TO_LIQUIDITY`.
  - `providerRef` persistido imediatamente após criação da ordem externa (SideSwap/Trocador) para viabilizar recuperação idempotente após reinicialização.
  - Índice composto `(status, stage, updatedAt)` otimizando o polling do `treasuryWorker` e a detecção de leases expirados.

#### 6. `WithdrawalRequest` (Gestão de Saques P2P e Escrow)
- **Propósito:** Controla solicitações de saque dos operadores desde a reserva contábil até a liquidação P2P.
- **Invariantes:**
  - `channel` restrito a `ROBOSATS | RETOSWAP | OTC_MANUAL`.
  - `status` restrito a `PENDING | IN_P2P_ESCROW | PAID | REJECTED`.
  - `destinationInfoEnc` protegido em repouso por AES-256-GCM.
  - Toda transição para `REJECTED` dispara obrigatoriamente um lançamento compensatório no `LedgerEntry`.

#### 7. `SystemConfig` & 8. `PlatformCredential` (Cofre e Configuração Dinâmica)
- **Propósito:** Centralizam parâmetros operacionais e segredos categorizados (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`).
- **Invariantes:**
  - Todo registro cifrado possui colunas explícitas para ciphertext, `iv` (único por gravação) e `authTag` (128 bits GCM).
  - Atualizações rotacionam obrigatoriamente o `iv` e atualizam `updatedAt`/`rotatedAt`.

#### 9. `AuditLog` (Trilha Forense Imutável)
- **Propósito:** Registra ações administrativas, alterações de configuração, eventos financeiros críticos e acessos ao cofre.
- **Invariantes:**
  - Índices em `(actorId, createdAt DESC)` e `(entityType, entityId)` para investigações forenses rápidas.
  - Política estrita *zero-secret*: valores decifrados nunca são gravados em `metadata`.

### 8.2 Estratégia de Precisão Numérica e Compatibilidade Dual-Database

| Dimensão | SQLite (Modo WAL) | PostgreSQL | Garantia no Domínio |
| :--- | :--- | :--- | :--- |
| **Precisão Monetária** | Valores normalizados em unidade inteira mínima ou precisão decimal controlada via Prisma. | `NUMERIC` / `DECIMAL` nativo com precisão fixa. | Ausência de erros de ponto flutuante IEEE-754 em somas de centavos BRL, satoshis L-BTC e piconeros XMR. |
| **Concorrência de Escrita** | `PRAGMA journal_mode = WAL` + `busy_timeout` calibrado para serialização segura. | Transações `Serializable` / row-level locking para `LedgerEntry`. | Eliminação de *race conditions* em saques concorrentes e rajadas de webhooks. |
| **Portabilidade de Deploy** | Ideal para VPS enxuta e backup atômico de volume único. | Ideal para clusters de maior volume e réplicas de leitura. | Mesmo código TypeScript de domínio sem SQL raw acoplado a dialeto. |

---

## 9. Arquitetura Detalhada dos Serviços de Tesouraria e Integração Multi-Protocolo

O motor de tesouraria do **Dark Safe** integra quatro serviços de infraestrutura distintos, cada um com modelo de rede, protocolo e perfil de latência próprios.

### 9.1 `LiquidWalletService` (Camada Liquid Network — DePix / L-BTC)

- **Responsabilidade:** Interface operacional com ativos emitidos na Liquid Network (DePix pareado ao BRL e L-BTC).
- **Fluxos Arquiteturais:**
  - Monitoramento de recebimentos DePix oriundos dos gateways Pix/DePix.
  - Verificação de disponibilidade de UTXOs e taxas de rede (*fee estimation*) antes de iniciar swaps.
  - Assinatura controlada de transações parciais (PSET) durante a negociação com o `SideSwapService`.
  - Envio de L-BTC para endereços de depósito gerados pelo `TrocadorService` na transição para a etapa `LBTC_TO_XMR`.

### 9.2 `SideSwapService` (Protocolo WebSocket `ws` — Etapa `DEPIX_TO_LBTC`)

- **Responsabilidade:** Execução automatizada da conversão DePix -> L-BTC com liquidez em tempo real.
- **Engenharia de Resiliência WebSocket:**
  - **Conexão Gerenciada:** Pool singleton gerenciado pelo `treasuryWorker` com `ping/pong` periódico para detectar conexões *half-open* antes que uma cotação falhe.
  - **Correlação Assíncrona:** Cada requisição enviada sobre o socket recebe um identificador único correlacionado a uma `Promise` com timeout estrito, impedindo vazamento de memória caso o servidor remoto não responda.
  - **Proteção contra Slippage:** Antes de aceitar uma cotação, o serviço valida o *spread* contra os limites configurados em `SystemConfig`; cotações fora da banda segura adiam o swap sem executar perda desfavorável.

### 9.3 `TrocadorService` (Agregador HTTP sobre Tor SOCKS5 — Etapa `LBTC_TO_XMR`)

- **Responsabilidade:** Conversão de L-BTC para Monero (XMR) utilizando provedores agregados sem exposição do IP produtivo da aplicação.
- **Engenharia de Privacidade e Idempotência:**
  - Todas as requisições HTTP são despachadas através de um agente `socks-proxy-agent` configurado para o container interno `darksafe-tor`.
  - A criação da ordem de swap grava imediatamente o `providerRef` e o endereço de depósito no registro `TreasurySwap` **antes** de instruir a `LiquidWalletService` a enviar os L-BTC.
  - Em caso de queda de circuito Tor, o serviço consulta novamente o status usando o `providerRef` salvo, garantindo que nenhum envio de L-BTC seja duplicado.

### 9.4 `MoneroRpcService` (JSON-RPC Privado — Etapa `XMR_TO_LIQUIDITY`)

- **Responsabilidade:** Interação com o container `darksafe-monero-rpc` dentro da rede isolada `darksafe-net` para confirmação de liquidez XMR.
- **Engenharia de Confirmação:**
  - Monitora transações recebidas (`get_transfer_by_txid` / `get_transfers`) verificando tanto o número de confirmações em bloco quanto o estado de desbloqueio (*unlocked balance*) característico do protocolo Monero.
  - Somente quando o saldo atinge o patamar de disponibilidade operacional a etapa `XMR_TO_LIQUIDITY` transita para `COMPLETED`, atualizando a visão de liquidez no painel administrativo.

---
---

## 10. Análise de Modos de Falha e Efeitos (FMEA — Failure Mode and Effects Analysis)

Em sistemas financeiros automatizados, a confiabilidade é medida pela capacidade de falhar de forma segura (*fail-safe* / *fail-closed*) e recuperar-se sem intervenção destrutiva. A tabela abaixo documenta a análise FMEA aplicada aos 15 modos de falha mais críticos do **Dark Safe**.

| # | Componente | Modo de Falha | Efeito Potencial sem Mitigação | Mecanismo de Detecção e Mitigação no Dark Safe |
| :---: | :--- | :--- | :--- | :--- |
| **01** | Gateway Pix Primário | Timeout ou HTTP `5xx` na criação de cobrança | Operadores e bots ficam impedidos de gerar QR Codes Pix | Roteador Multi-Gateway aciona fallback automático para gateway secundário habilitado (`pix2depix` / `depixapp` / `flipdepix`) e registra failover no `AuditLog`. |
| **02** | Gateway Webhook | Entrega duplicada do mesmo evento `PAID` em paralelo | Crédito duplicado de comissão no ledger e dois swaps de tesouraria | Transação ACID com atualização condicional `where: { id, status: 'PENDING' }`; apenas a primeira execução altera o estado; duplicatas recebem `200 OK` sem efeito colateral. |
| **03** | Gateway Webhook | Payload adulterado ou origem não autenticada | Emissão fraudulenta de saldo sem entrada real de Pix | Validação de assinatura criptográfica sobre *raw body* + validação estrita `Zod`; rejeição imediata com `401 Unauthorized`. |
| **04** | Ledger Contábil | Dois pedidos simultâneos de saque do mesmo operador | Saldo negativo (*double-spend* interno) | Serialização transacional ACID no Prisma: leitura do último `balanceAfter` + verificação $\ge 0$ + inserção de `WITHDRAWAL_DEBIT` atômica. |
| **05** | `SideSwapService` | Desconexão abrupta do WebSocket (`ws`) durante cotação | Swap `DEPIX_TO_LBTC` trava indefinidamente em `PROCESSING` | Heartbeat `ping/pong`, reconexão automática com backoff exponencial, timeout por requisição correlacionada e expiração de lease lógico no `treasuryWorker`. |
| **06** | `SideSwapService` | Aumento súbito de *spread* / baixa liquidez momentânea | Conversão executada com prejuízo de tesouraria (*slippage*) | Validação prévia da taxa cotada contra banda de tolerância em `SystemConfig`; swap permanece em fila de retentativa até normalização da liquidez. |
| **07** | `TrocadorService` | Queda de circuito Tor após criação da ordem `LBTC_TO_XMR` | Worker poderia criar segunda ordem e enviar L-BTC em dobro | `providerRef` é persistido no banco **antes** do envio de L-BTC; na retomada, o worker consulta o status da ordem existente em vez de criar nova ordem. |
| **08** | `darksafe-tor` | Latência elevada ou falha temporária do proxy SOCKS5 | Falha em chamadas de `TrocadorService` e `MoneroRpcService` | Timeouts calibrados para latência Tor, retentativa com backoff exponencial e visibilidade de saúde em `/api/health`. |
| **09** | `darksafe-monero-rpc` | Carteira dessincronizada ou fundos ainda em período de *lock* | Saldo XMR aparenta indisponível prematuramente | `MoneroRpcService` distingue saldo pendente de *unlocked balance* e reconsulta confirmações antes de marcar `XMR_TO_LIQUIDITY -> COMPLETED`. |
| **10** | Container `darksafe-app` | Reinício abrupto (`SIGKILL` / OOM) no meio de um ciclo do worker | Swaps permanecem marcados como `PROCESSING` | Mecanismo de *lease timeout* baseado em `updatedAt`: após janela de segurança, o worker reconcilia o estado externo via `providerRef` e retoma o pipeline. |
| **11** | Cofre AES-256-GCM | Adulteração de ciphertext no banco ou Master Key divergente | Uso de chave corrompida ou endereço desviado | Falha imediata na verificação da `authTag` (128 bits) aborta a operação (*fail-closed*) e gera alerta crítico de integridade. |
| **12** | Banco de Dados (SQLite WAL) | Contenção momentânea de escrita sob pico de tráfego | Erro transitório `SQLITE_BUSY` em webhooks ou API de bots | Modo WAL habilitado + `busy_timeout` configurado + transações mantidas estritamente curtas (nenhuma chamada HTTP externa dentro de transação DB). |
| **13** | Modo Sandbox | Confusão entre cobrança simulada e cobrança real | Contaminação de métricas financeiras ou disparo de swap real | Flag explícita `isSandbox: true` isolada em queries, bloqueio rígido no `treasuryWorker` para nunca acionar serviços reais em registros Sandbox. |
| **14** | Saque P2P (`WithdrawalRequest`) | Disputa ou cancelamento da ordem em `ROBOSATS` / `RETOSWAP` | Saldo do operador ficaria retido indefinidamente | Transição administrativa `IN_P2P_ESCROW -> REJECTED` dispara lançamento compensatório atômico no `LedgerEntry` restaurando o `balanceAfter` + `AuditLog`. |
| **15** | Bot Externo (Telegram) | Vazamento de API Token de um operador específico | Terceiro gera cobranças em nome do operador | Escopo do bot restrito (não saca, não altera config) + rotação instantânea em um clique via `/api/user/api-token/rotate` invalidando o `apiTokenHash` anterior. |

---

## 11. Topologia de Deploy, Empacotamento de Releases e Runbooks Operacionais

### 11.1 Sequência Determinística de Inicialização do Container (`darksafe-app`)

1. **Validação Pré-Boot (Fail-Fast):** O entrypoint verifica presença e integridade estrutural das variáveis críticas (`DATABASE_URL`, `ENCRYPTION_MASTER_KEY`, `JWT_SECRET`). Ausência de qualquer parâmetro aborta o boot com código de saída não-zero antes de abrir a porta HTTP.
2. **Migração Segura de Schema:** Execução idempotente de `prisma migrate deploy`, assegurando que o banco de dados esteja rigorosamente alinhado com a versão do código da release.
3. **Boot do Servidor Next.js 15:** Inicialização do App Router e do Edge Middleware (`middleware.ts`).
4. **Ativação do `treasuryWorker` (`instrumentation.ts`):** Registro único do loop assíncrono de tesouraria (respeitando flag de Modo Sandbox e conectividade de `privacy-nodes`).
5. **Prontidão (`HEALTHCHECK`):** Docker valida `GET /api/health` retornando `200 OK` antes de sinalizar o container como `healthy` para o Reverse Proxy.

### 11.2 Runbook de Atualização com Mínimo Impacto (Release Upgrade)

1. Gerar o artefato sanitizado de release usando `pack-release.ps1` (Windows) ou `pack-release.sh` (Linux/macOS).
2. Executar snapshot/backup cifrado do banco de dados antes da janela de atualização.
3. Verificar via painel `ADMIN` se não há swaps críticos em transição imediata de assinatura PSET na `LiquidWalletService`.
4. Enviar sinal `SIGTERM` ao container `darksafe-app` (acionando *graceful drain* do `treasuryWorker`).
5. Subir nova imagem validada mantendo o volume persistente e o profile `privacy-nodes` intactos.
6. Confirmar `200 OK` em `GET /api/health`, integridade de leitura do cofre AES-256-GCM e presença de registro de inicialização limpa nos logs.

### 11.3 Estratégia de Backup, RPO e RTO

| Perfil de Persistência | Estratégia de Backup Recomendada | RPO Alvo | RTO Alvo |
| :--- | :--- | :---: | :---: |
| **SQLite (Modo WAL)** | Snapshot consistente via `.backup` online (evitando cópia de arquivo bruto durante escrita WAL) + cifragem externa em repouso. | $\le 15$ min (snapshots frequentes) | $< 5$ min |
| **PostgreSQL** | `pg_basebackup` + arquivamento contínuo de WAL (*Point-in-Time Recovery — PITR*) cifrado fora do host. | $< 1$ min (PITR) | $< 10$ min |
| **Segredos de Ambiente** | Master Key (`ENCRYPTION_MASTER_KEY`) e `JWT_SECRET` custodiados em cofre externo separado dos backups do banco de dados. | Zero perda (custódia redundante) | Imediato |

> [!IMPORTANT]
> **Regra de Ouro de Recuperação:** Um backup do banco de dados sem a `ENCRYPTION_MASTER_KEY` correspondente protege contra vazamentos (os campos de `SystemConfig` e `PlatformCredential` permanecem indecifráveis), mas impede a restauração operacional. Por isso, a custódia da Master Key é mantida em canal independente e redundante fora do servidor de aplicação.

---

*Fim da Especificação Arquitetural — Dark Safe (DarkSafe). Documentação sanitizada em conformidade com [LICENSE-NDA.md](../LICENSE-NDA.md).*
---

## 12. Fluxos de Sequência Detalhados por Subsistema

Complementando a visão macro, os três diagramas de sequência abaixo especificam os fluxos de borda mais delicados do **Dark Safe**: failover multi-gateway, recuperação idempotente de swaps pós-crash e estorno compensatório de saques P2P.

### 12.1 Failover Automático Multi-Gateway Pix/DePix

```mermaid
sequenceDiagram
    autonumber
    participant CLI as Operador / Bot API
    participant API as Dark Safe Charge Service
    participant CFG as SystemConfig (AES-256-GCM)
    participant GW1 as Adapter Primário (pix2depix)
    participant GW2 as Adapter Fallback (depixapp)
    participant DB as Prisma DB + AuditLog

    CLI->>API: Solicita nova cobrança (R$ 300,00)
    API->>CFG: Lê ordem de gateways ativos e credenciais decifradas
    API->>GW1: createCharge(300.00)
    GW1--xAPI: 503 Service Unavailable / Timeout
    API->>DB: Registra GATEWAY_FAILOVER_TRIGGERED no AuditLog
    API->>GW2: createCharge(300.00)
    GW2-->>API: 201 { externalId, pixCopiaECola, expiresAt }
    API->>DB: Persiste Charge (gateway: depixapp, status: PENDING)
    API-->>CLI: 201 Created (QR Code Pix transparente ao usuário)
```

#### Garantias de Engenharia do Failover
- **Transparência ao Operador e ao Bot:** O cliente final recebe um QR Code Pix válido sem perceber a indisponibilidade momentânea do provedor primário.
- **Rastreabilidade de Provedor por Cobrança:** O campo `Charge.gateway` grava exatamente qual adaptador emitiu a cobrança, garantindo que o webhook de retorno seja correlacionado exclusivamente ao provedor correto.
- **Sem Duplicação de Cobranças:** O fallback só é acionado quando o provedor primário falha de forma conclusiva (erro de conexão ou HTTP `5xx`), evitando emissão simultânea em dois gateways para o mesmo pedido.

### 12.2 Recuperação Idempotente Pós-Crash do `treasuryWorker`

```mermaid
sequenceDiagram
    autonumber
    participant BOOT as Container Restart (instrumentation.ts)
    participant TW as treasuryWorker
    participant DB as Prisma DB (TreasurySwap)
    participant TOR as darksafe-tor (SOCKS5)
    participant TRC as TrocadorService
    participant XMR as MoneroRpcService

    Note over BOOT,TW: Container darksafe-app reinicia após falha abrupta (SIGKILL)
    BOOT->>TW: register() inicia loop único no runtime Node.js
    TW->>DB: Consulta swaps em PROCESSING com lease expirado (updatedAt < T - leaseWindow)
    DB-->>TW: Retorna Swap #77 (stage: LBTC_TO_XMR, providerRef: trc_8841)
    Note over TW: providerRef já existe — NÃO cria nova ordem nem reenvia L-BTC
    TW->>TOR: Consulta status de trc_8841 via socks-proxy-agent
    TOR->>TRC: GET /order/trc_8841
    TRC-->>TOR: Status: FINISHED (txid XMR transmitido)
    TOR-->>TW: Retorna confirmação
    TW->>DB: Atualiza Swap #77 -> stage: XMR_TO_LIQUIDITY
    TW->>XMR: Verifica confirmações e unlocked_balance na darksafe-monero-rpc
    XMR-->>TW: Confirmado e desbloqueado
    TW->>DB: Atualiza Swap #77 -> status: COMPLETED + AuditLog
```

### 12.3 Ciclo de Rejeição de Saque P2P com Estorno Compensatório Atômico

```mermaid
sequenceDiagram
    autonumber
    participant ADM as Admin (JWT + 2FA)
    participant API as /api/admin/withdrawals/:id/reject
    participant DB as Prisma ACID Transaction
    participant AUD as AuditLog

    ADM->>API: PATCH reject { reason: "Ordem P2P cancelada pela contraparte" }
    API->>API: Valida RBAC === ADMIN + Zod Schema
    API->>DB: BEGIN TRANSACTION
    DB->>DB: Verifica WithdrawalRequest em PENDING ou IN_P2P_ESCROW
    DB->>DB: Atualiza status -> REJECTED + processedAt
    DB->>DB: Lê último LedgerEntry.balanceAfter do operador
    DB->>DB: Insere MANUAL_ADJUSTMENT (+amount, balanceAfter recalculado)
    DB->>AUD: Registra WITHDRAWAL_REJECTED com actorId e justificativa
    DB-->>API: COMMIT
    API-->>ADM: 200 OK (Saldo recomposto com histórico íntegro)
```

---
---

## 13. Arquitetura de Performance, Escalabilidade e Evolução Horizontal

Embora o **Dark Safe** tenha sido entregue como um monolito modular enxuto — maximizando confiabilidade operacional, facilidade de deploy e segurança de perímetro —, suas fronteiras internas foram desenhadas desde o primeiro dia para escalar vertical e horizontalmente sem reescrita das regras de domínio.

### 13.1 Análise de Gargalos Potenciais e Estratégias de Mitigação

| Componente | Perfil de Carga | Potencial Gargalo em Escala 10x–50x | Estratégia Arquitetural de Mitigação |
| :--- | :--- | :--- | :--- |
| **Escrita no `LedgerEntry`** | Transacional ACID (alta criticidade) | Contenção de escrita em banco SQLite sob centenas de webhooks/segundo simultâneos. | Migração direta via `DATABASE_URL` para **PostgreSQL** (já suportado nativamente pelo Prisma ORM 6) utilizando row-level locking por `userId`, permitindo paralelismo total entre usuários distintos. |
| **Consultas de `AuditLog` e `LedgerEntry`** | Leitura paginada crescente | Degradação de paginação por `OFFSET` em tabelas com milhões de registros. | Índices compostos `(userId, createdAt DESC)` e `(actorId, createdAt DESC)` preparados para *cursor-based pagination* (keyset pagination) em tempo $O(\log N)$. |
| **Conexão WebSocket (`SideSwapService`)** | Long-lived real-time | Limite de requisições concorrentes em um único socket durante picos de liquidação. | Fila interna com controle de concorrência (*concurrency semaphore*) e suporte futuro a consolidação em lote (*batching*) de pequenos valores DePix antes do swap. |
| **Latência de Rede Tor (`darksafe-tor`)** | Outbound assíncrono | Circuitos Tor possuem latência superior a conexões HTTP diretas (1–5s por chamada). | Desacoplamento total do caminho síncrono da API web: nenhum endpoint HTTP de usuário ou webhook aguarda chamadas Tor; todo tráfego Tor ocorre estritamente no `treasuryWorker` assíncrono. |
| **Execução do `treasuryWorker`** | Background contínuo | Em clusters multi-réplica do Next.js, múltiplos containers poderiam competir pelos mesmos swaps. | O worker já utiliza transição atômica de lease (`QUEUED -> PROCESSING`); em escala multi-réplica, basta desabilitar o worker nas réplicas web via flag de ambiente e executar 1 réplica dedicada (ou extrair o módulo `treasury` sem alterar o schema). |

### 13.2 Caminho de Evolução: Single-Node Compacto -> Cluster de Alta Disponibilidade

```mermaid
flowchart LR
    subgraph Stage1["Estágio Atual (Entregue em Produção)"]
        S1_APP["1x darksafe-app\n(Next.js 15 + treasuryWorker)"]
        S1_DB[("SQLite WAL ou\nPostgreSQL Dedicado")]
        S1_PRIV["privacy-nodes\n(darksafe-tor + monero-rpc)"]
        S1_APP --> S1_DB
        S1_APP --> S1_PRIV
    end

    subgraph Stage2["Estágio de Escala Horizontal (Sem Refatoração de Domínio)"]
        S2_LB["Load Balancer TLS"]
        S2_W1["darksafe-web #1\n(WORKER_ENABLED=false)"]
        S2_W2["darksafe-web #2\n(WORKER_ENABLED=false)"]
        S2_WK["darksafe-treasury-worker\n(Instância Dedicada)"]
        S2_PG[("PostgreSQL HA\n(Primary + Read Replica)")]
        S2_PRIV["privacy-nodes\n(Isolados em VLAN/Bridge)"]

        S2_LB --> S2_W1 & S2_W2
        S2_W1 & S2_W2 --> S2_PG
        S2_WK --> S2_PG
        S2_WK --> S2_PRIV
    end

    Stage1 -.->|"Evolução Modular Zero-Rewrite"| Stage2
```

### 13.3 Indicadores de Qualidade Arquitetural

| Indicador Arquitetural | Meta / Padrão do Dark Safe |
| :--- | :--- |
| **Acoplamento de Gateways** | Baixo — 100% isolado atrás da interface `PaymentGatewayAdapter` (`pix2depix`, `depixapp`, `flipdepix`). |
| **Cobertura de Validação de Borda** | 100% das entradas REST, Webhooks e Bot API validadas via schemas `Zod` antes de acessar a camada de serviço. |
| **Consistência Contábil** | Determinística — 100% das alterações de saldo passam por `LedgerEntry` atômico com `balanceAfter`. |
| **Exposição de Segredos em Repouso** | Zero — 100% dos segredos em `SystemConfig` e `PlatformCredential` protegidos por AES-256-GCM. |
| **Exposição Pública de RPCs de Carteira** | Zero — `darksafe-monero-rpc` e `darksafe-tor` confinados à rede interna `darksafe-net`. |
| **Portabilidade de Persistência** | Dual — Prisma ORM 6 compatível com SQLite WAL e PostgreSQL sem SQL proprietário no domínio. |

---
---

## 14. Especificação de Fronteiras de Domínio (Contratos Conceituais Sanitizados)

Para demonstrar o baixo acoplamento interno do **Dark Safe** sem expor código-fonte proprietário (em total conformidade com o NDA), esta seção apresenta os **contratos conceituais de fronteira** que separam a camada HTTP (Next.js App Router) dos módulos de domínio (Gateways, Ledger, Tesouraria e Cofre Criptográfico).

### 14.1 Contrato Conceitual do Adaptador Multi-Gateway (`PaymentGatewayAdapter`)

Cada provedor Pix/DePix (`pix2depix`, `depixapp`, `flipdepix`) implementa uma fronteira uniforme, garantindo que o núcleo contábil nunca dependa de detalhes HTTP de terceiros:

```text
Interface Conceitual: PaymentGatewayAdapter
-----------------------------------------------------------------------
- providerName: 'pix2depix' | 'depixapp' | 'flipdepix'
- createPixCharge(input: { amountBrl, referenceId, expiresInSec })
    -> Promise<{ externalId, pixCopiaECola, expiresAt }>
- verifyWebhookSignature(rawBody: Buffer, headers: Headers, secret: string)
    -> boolean   // Comparação em tempo constante (timingSafeEqual)
- parseWebhookEvent(payload: unknown)
    -> CanonicalWebhookEvent  // Validado por schema Zod estrito
- checkGatewayHealth()
    -> Promise<{ reachable: boolean, latencyMs: number }>
```

### 14.2 Contrato Conceitual do Motor de Ledger (`AtomicLedgerService`)

```text
Interface Conceitual: AtomicLedgerService
-----------------------------------------------------------------------
- creditCommission(tx, { userId, chargeId, grossAmount, plan })
    -> Promise<LedgerEntry>   // type: COMMISSION_CREDIT, calcula balanceAfter
- debitForWithdrawal(tx, { userId, withdrawalId, amount })
    -> Promise<LedgerEntry>   // type: WITHDRAWAL_DEBIT, exige balanceAfter >= 0
- applyManualAdjustment(tx, { userId, actorId, delta, reason, referenceId })
    -> Promise<LedgerEntry>   // type: MANUAL_ADJUSTMENT + AuditLog obrigatório
- verifyUserReconciliation(userId)
    -> Promise<{ consistent: boolean, sumAmount, latestBalanceAfter }>
```

### 14.3 Contrato Conceitual do Cofre Criptográfico (`CryptoVaultService`)

```text
Interface Conceitual: CryptoVaultService  (src/lib/crypto.ts)
-----------------------------------------------------------------------
- encryptSecret(plaintext: string)
    -> { ciphertext: string, iv: string, authTag: string }
    // AES-256-GCM | IV CSPRNG 96-bit único | AuthTag 128-bit
- decryptSecret(record: { ciphertext, iv, authTag })
    -> string
    // Fail-closed: lança erro de integridade se authTag falhar
- hashApiToken(rawToken: string)
    -> string   // SHA-256 determinístico para busca indexada O(1)
- verifyConstantTime(a: Buffer, b: Buffer)
    -> boolean  // Proteção contra timing side-channel
```

### 14.4 Contrato Conceitual da Máquina de Estados de Tesouraria (`TreasuryOrchestrator`)

```text
Interface Conceitual: TreasuryOrchestrator  (treasuryWorker)
-----------------------------------------------------------------------
- startLoop()                   // Invocado 1x via Next.js instrumentation.ts
- stopGracefully()              // Drenamento ordenado em SIGTERM / SIGINT
- claimNextPendingSwap()        // Lock lógico atômico QUEUED -> PROCESSING
- reclaimExpiredLeases()        // Recuperação idempotente pós-crash via updatedAt
- advanceStage(swap):
    DEPIX_TO_LBTC    -> LiquidWalletService + SideSwapService (WebSocket ws)
    LBTC_TO_XMR      -> TrocadorService (via socks-proxy-agent -> darksafe-tor)
    XMR_TO_LIQUIDITY -> MoneroRpcService (darksafe-monero-rpc em darksafe-net)
```

---

## 15. Matriz de Diagnóstico Arquitetural (Troubleshooting & Observabilidade)

A tabela abaixo serve como referência rápida de engenharia para diagnosticar comportamentos em produção ou homologação, conectando sintomas observáveis às camadas exatas da arquitetura:

| # | Cenário Técnico | Camada Envolvida | Causa Raiz Típica | Procedimento de Diagnóstico e Resolução |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `darksafe-app` encerra imediatamente no boot | Entrypoint / `src/lib/crypto.ts` | Variável `ENCRYPTION_MASTER_KEY` ou `JWT_SECRET` ausente ou com tamanho inválido (*fail-fast*). | Verificar variáveis de ambiente do container e comprimento exato de 256 bits da Master Key. |
| **2** | `treasuryWorker` não processa swaps em staging | `instrumentation.ts` / `SystemConfig` | Modo Sandbox ativo (`isSandbox: true`) ou `NEXT_RUNTIME` fora de Node.js. | Conferir `/api/health` (`treasuryWorker.mode`) e flag de Sandbox em `SystemConfig`. |
| **3** | Webhooks retornam `200 OK` mas não geram novo crédito | `/api/webhooks/*` | Comportamento correto de idempotência: a `Charge` já estava em estado `PAID`. | Validar no `AuditLog` e no `LedgerEntry` a confirmação original pelo `externalId`. |
| **4** | Erro `422` em solicitação de saque com saldo visível | `AtomicLedgerService` | Saque anterior em `PENDING` já debitou o saldo via `WITHDRAWAL_DEBIT`, ou valor inferior a `Plan.minWithdrawal`. | Conferir extrato `LedgerEntry` (último `balanceAfter`) e limites do `Plan` do operador. |
| **5** | Falha intermitente no `SideSwapService` | `ws` WebSocket Client | Oscilação de rede ou janela de reconexão do servidor SideSwap. | Checar contador de reconexões; backoff exponencial restabelece automaticamente sem duplicar transações. |
| **6** | Timeout no `TrocadorService` | `socks-proxy-agent` / `darksafe-tor` | Circuito Tor degradado ou ainda em fase de bootstrap. | Consultar `GET /api/health` (`privacyNodes.torSocks5`) e logs do container `darksafe-tor`. |
| **7** | Etapa `XMR_TO_LIQUIDITY` aguardando por vários minutos | `MoneroRpcService` / `darksafe-monero-rpc` | Transação XMR ainda aguardando confirmações de bloco para desbloqueio (*unlocked balance*). | Comportamento normal da rede Monero; o worker consulta periodicamente até confirmação plena. |
| **8** | Contenção `SQLITE_BUSY` sob carga de teste | Prisma ORM 6 / SQLite | Múltiplas escritas simultâneas sem modo WAL ou com volume além do perfil single-node. | Confirmar `PRAGMA journal_mode = WAL`, ajustar `busy_timeout` ou migrar `DATABASE_URL` para PostgreSQL. |
| **9** | Operador recebe `403 Forbidden` em rota administrativa | Edge Middleware (`middleware.ts`) | Enforcement correto de RBAC (`role !== 'ADMIN'`) ou desafio 2FA pendente. | Verificar papel do usuário e estado `twoFactorVerified` da sessão JWT. |
| **10** | Falha de integridade GCM ao ler credencial | `PlatformCredential` / `SystemConfig` | Divergência da Master Key ou modificação direta indevida no banco de dados. | Seguir imediatamente o Cenário 3 do Playbook de Incidentes em [SECURITY_AND_NDA.md](./SECURITY_AND_NDA.md). |
| **11** | Bot Telegram recebe `401 Unauthorized` | `/api/bot/*` | Token revogado/rotacionado pelo operador ou header `X-API-Key` mal formatado. | Comparar status do token no painel do usuário; rotacionar se necessário. |
| **12** | Container `darksafe-monero-rpc` inacessível externamente | Docker Bridge `darksafe-net` | Comportamento intencional de segurança (*zero host port exposure*). | Toda comunicação deve partir exclusivamente de dentro da rede `darksafe-net` pelo container `darksafe-app`. |

---

*Fim da Especificação Arquitetural Completa — Dark Safe (DarkSafe).*
---

## Apêndice A — Blueprint de Migração Dual-Database (SQLite WAL -> PostgreSQL)

Graças à adoção do **Prisma ORM 6** sem acoplamento a SQL proprietário na camada de domínio, o **Dark Safe** suporta migração limpa de um deploy compacto em **SQLite (Modo WAL)** para **PostgreSQL** conforme o crescimento transacional do cliente.

### A.1 Pré-Requisitos e Preparação

1. Provisionar instância PostgreSQL dedicada na rede privada (TLS interno habilitado, credenciais com privilégio restrito ao banco da aplicação).
2. Configurar pool de conexões adequado ao número de instâncias Next.js e ao `treasuryWorker`.
3. Validar que o backup final do SQLite foi obtido de forma consistente (`.backup` online) com a aplicação em modo de manutenção breve (`SIGTERM`).

### A.2 Checklist de Migração e Validação Pós-Corte

| Etapa | Procedimento Técnico | Critério de Sucesso |
| :---: | :--- | :--- |
| **1** | Aplicar schema Prisma no PostgreSQL (`prisma migrate deploy`). | 100% das tabelas (`User`, `Plan`, `Charge`, `LedgerEntry`, `TreasurySwap`, `WithdrawalRequest`, `SystemConfig`, `PlatformCredential`, `AuditLog`) e índices compostos criados. |
| **2** | Transferir dados preservando exatamente todos os campos `iv`, `authTag` e ciphertexts AES-256-GCM sem re-encoding. | Contagem de linhas idêntica por tabela entre origem e destino. |
| **3** | Validar integridade do cofre criptográfico (`src/lib/crypto.ts`) lendo e verificando `authTag` de registros de `SystemConfig` e `PlatformCredential`. | Zero erros de autenticação GCM. |
| **4** | Executar rotina de reconciliação de ledger em 100% dos usuários (`SUM(amount) === latest.balanceAfter`). | Divergência estritamente igual a `0.00`. |
| **5** | Validar `GET /api/health`, conectividade de `privacy-nodes` e ciclo de teste em Modo Sandbox antes de reabrir tráfego público. | `status: "healthy"` e todos os testes de fumaça aprovados. |

---

## Apêndice B — Parâmetros de Resiliência, Timeouts e Loop Interno do `treasuryWorker`

O comportamento determinístico do `treasuryWorker` baseia-se em parâmetros calibrados para equilibrar velocidade de liquidação com tolerância à latência característica de WebSockets externos e circuitos Tor.

```mermaid
flowchart TD
    TICK["Ciclo do treasuryWorker (Tick)"] --> CHECK_SB{"Modo Sandbox\nAtivo?"}
    CHECK_SB -->|"Sim"| SIM["Processa Swaps Sandbox\n(Sem Chamadas Externas)"]
    CHECK_SB -->|"Não"| RECLAIM["Reivindica Leases Expirados\n(PROCESSING > leaseWindow)"]
    RECLAIM --> CLAIM["Seleciona Próximo Swap\n(QUEUED ou RETRY_WAIT pronto)"]
    CLAIM --> HAS_SWAP{"Existe Swap\nElegível?"}
    HAS_SWAP -->|"Não"| SLEEP["Aguarda Próximo Intervalo"]
    HAS_SWAP -->|"Sim"| STAGE{"Qual Etapa\n(stage)?"}
    STAGE -->|"DEPIX_TO_LBTC"| S1["LiquidWalletService +\nSideSwapService (WS)"]
    STAGE -->|"LBTC_TO_XMR"| S2["TrocadorService\n(via Tor SOCKS5)"]
    STAGE -->|"XMR_TO_LIQUIDITY"| S3["MoneroRpcService\n(darksafe-monero-rpc)"]
    S1 & S2 & S3 --> RESULT{"Sucesso na\nEtapa?"}
    RESULT -->|"Sim"| ADVANCE["Persiste Próxima Etapa ou COMPLETED\n+ AuditLog"]
    RESULT -->|"Erro Transitório"| RETRY{"retryCount <\nMaxRetries?"}
    RETRY -->|"Sim"| BACKOFF["Agenda RETRY_WAIT\n(Backoff Exponencial + Jitter)"]
    RETRY -->|"Não"| FAIL["Marca FAILED +\nAlerta Painel ADMIN"]
```

### B.1 Tabela Conceitual de Calibração de Resiliência

| Parâmetro Operacional | Escopo | Estratégia Aplicada |
| :--- | :--- | :--- |
| **WebSocket Heartbeat (`ping/pong`)** | `SideSwapService` (`ws`) | Detecção proativa de conexões *half-open* antes da solicitação de cotações `DEPIX_TO_LBTC`. |
| **Backoff Exponencial com Jitter** | `treasuryWorker` | Intervalo crescente entre tentativas (`RETRY_WAIT`), evitando *thundering herd* sobre gateways, SideSwap ou Trocador. |
| **Timeout de Conexão Tor** | `socks-proxy-agent` (`darksafe-tor`) | Janela estendida compatível com estabelecimento de circuitos Tor, prevenindo falsos positivos de falha. |
| **Lease Timeout de Swap** | `TreasurySwap.updatedAt` | Permite retomada segura pós-`SIGKILL` consultando sempre o `providerRef` existente antes de qualquer ação. |
| **Banda de Slippage** | `SystemConfig` | Protege a tesouraria contra cotações anômalas adiando o swap até retorno à faixa segura. |

---

## Apêndice C — Indicadores de Nível de Serviço (SLIs) e Objetivos Arquiteturais (SLOs)

| Domínio | SLI (Indicador Mensurável) | SLO Arquitetural Alvo | Mecanismo de Suporte |
| :--- | :--- | :---: | :--- |
| **Integridade Contábil** | Percentual de usuários com $\sum \text{LedgerEntry.amount} \equiv \text{balanceAfter}$ | **100,000%** | Transações ACID no Prisma + modelo append-only. |
| **Idempotência de Webhooks** | Taxa de créditos duplicados sob entregas repetidas | **0,000%** | Atualização condicional `where: { id, status: 'PENDING' }`. |
| **Emissão de Cobrança Pix** | Disponibilidade efetiva com failover multi-gateway ativo | **$\ge 99,9\%$** | *Adapter Pattern* (`pix2depix`, `depixapp`, `flipdepix`) com fallback. |
| **Latência de Bot API** | Tempo de resposta interno (excluindo RTT do gateway externo) | **$< 120\text{ ms}$ (p95)** | Índice `apiTokenHash` (SHA-256) sem decifragem no hot path. |
| **Segurança de Cofre** | Taxa de segredos persistidos em texto plano no banco | **0,000%** | Enforced via `src/lib/crypto.ts` (AES-256-GCM + `iv` + `authTag`). |
| **Sonda de Saúde** | Tempo de resposta de `GET /api/health` | **$< 250\text{ ms}$ (p95)** | Verificação leve de DB, worker e estado opcional de `privacy-nodes`. |

---
---

## Apêndice D — Topologia Conceitual Docker Compose (Sanitizada) e Matriz de Dependências Internas

Para ilustrar com clareza a separação de redes, o uso do profile `privacy-nodes` e a configuração do `HEALTHCHECK` sem expor segredos, credenciais ou portas produtivas reais, o bloco abaixo apresenta o **esquema conceitual sanitizado** da orquestração de containers do **Dark Safe**.

### D.1 Topologia Conceitual de Orquestração (`docker-compose` — Ilustrativo / NDA)

```yaml
# ==============================================================================
# ESQUEMA CONCEITUAL SANITIZADO (NDA-COMPLIANT)
# Nenhuma credencial, porta pública real, imagem proprietária ou segredo exposto.
# ==============================================================================

services:
  darksafe-app:
    container_name: darksafe-app
    restart: unless-stopped
    networks:
      - darksafe-net
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - ENCRYPTION_MASTER_KEY=${ENCRYPTION_MASTER_KEY}
      - JWT_SECRET=${JWT_SECRET}
      - TOR_SOCKS_PROXY_URL=socks5h://darksafe-tor:9050
      - MONERO_RPC_INTERNAL_URL=http://darksafe-monero-rpc:18082/json_rpc
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

  darksafe-tor:
    container_name: darksafe-tor
    profiles: ["privacy-nodes"]
    restart: unless-stopped
    networks:
      - darksafe-net
    # Zero portas publicadas na interface externa do host

  darksafe-monero-rpc:
    container_name: darksafe-monero-rpc
    profiles: ["privacy-nodes"]
    restart: unless-stopped
    depends_on:
      - darksafe-tor
    networks:
      - darksafe-net
    # Acessível exclusivamente via DNS interno da bridge darksafe-net

networks:
  darksafe-net:
    driver: bridge
    name: darksafe-net
```

### D.2 Regras de Dependência Unidirecional entre Módulos Internos

Para evitar dependências circulares e preservar a manutenibilidade do monolito modular em TypeScript 5.8, o código do **Dark Safe** obedece a uma hierarquia estrita de importação:

```mermaid
flowchart TD
    UI["app/(dashboard)/*\n(React 19 + Recharts + Tailwind)"] --> API["app/api/*\n(Route Handlers + Zod)"]
    MW["middleware.ts\n(Edge JWT jose + RBAC)"] --> AUTH_LIB["lib/auth\n(JWT Claims & Session Helpers)"]
    INST["instrumentation.ts\n(Node.js Boot Hook)"] --> TW["services/treasury/treasuryWorker"]

    API --> GW["services/gateways/*\n(pix2depix | depixapp | flipdepix)"]
    API --> LDG["services/ledger/*\n(Double-Entry ACID)"]
    API --> WDR["services/withdrawals/*\n(P2P Escrow FSM)"]
    API --> AUD["services/audit/*\n(AuditLog Append-Only)"]

    TW --> LIQ["services/treasury/LiquidWalletService"]
    TW --> SS["services/treasury/SideSwapService (ws)"]
    TW --> TRC["services/treasury/TrocadorService (Tor)"]
    TW --> XMR["services/treasury/MoneroRpcService (Tor)"]
    TW --> AUD

    GW & LDG & WDR & TW & AUD --> CRYPTO["src/lib/crypto.ts\n(AES-256-GCM Vault)"]
    GW & LDG & WDR & TW & AUD --> PRISMA["lib/prisma\n(Prisma ORM 6 Client)"]
```

### D.3 Checklist de Governança Arquitetural para Evoluções Futuras

Antes de incorporar qualquer nova funcionalidade (ex.: quarto gateway Pix/DePix, novo canal P2P ou novo provedor de liquidez) à base em produção, a engenharia do **Dark Safe** aplica as seguintes validações obrigatórias:

1. **Conformidade com o Adapter Pattern:** Novos provedores devem implementar integralmente a interface de domínio sem introduzir condicionais `if (gateway === ...)` dentro do motor contábil `LedgerEntry`.
2. **Idempotência Comprovada:** Toda operação financeira assíncrona deve especificar sua chave de idempotência e seu comportamento sob entrega duplicada (*at-least-once*).
3. **Proteção AEAD para Novos Segredos:** Qualquer nova chave de API, token ou endpoint sensível deve ser armazenado em `SystemConfig` ou `PlatformCredential` cifrado via `src/lib/crypto.ts` (AES-256-GCM).
4. **Cobertura de `AuditLog`:** Toda nova mutação administrativa deve emitir evento estruturado no `AuditLog` respeitando a política *zero-secret*.
5. **Paridade com Modo Sandbox:** Novas regras de cobrança, comissão ou liquidação devem funcionar integralmente sob `isSandbox: true` sem acionar fundos reais.
6. **Validação de Saúde (`/api/health`):** Novos containers ou serviços externos críticos devem refletir seu estado operacional de forma sanitizada no endpoint de healthcheck.
7. **Atualização de ADR:** Decisões com impacto estrutural devem ser registradas como novo ADR sequencial (`ADR-010+`) mantendo a memória arquitetural do projeto atualizada.

---

*Fim dos Apêndices Arquiteturais — Dark Safe (DarkSafe).*
---

## Apêndice E — Ciclo de Vida de Runtime Node.js, Gestão de Memória e Graceful Shutdown

Como o container `darksafe-app` executa simultaneamente o servidor HTTP do **Next.js 15**, conexões de banco via **Prisma ORM 6**, o loop assíncrono do **`treasuryWorker`** e o cliente WebSocket persistente do **`SideSwapService`**, o gerenciamento disciplinado de recursos em memória e de sinais POSIX é essencial para estabilidade contínua em produção (24/7).

### E.1 Coreografia de Encerramento Ordenado (`SIGTERM` / `SIGINT`)

Quando o Docker ou o orquestrador solicita o reinício ou atualização do container `darksafe-app`, a sequência de *graceful shutdown* evita corrupção de estado ou interrupção abrupta de operações financeiras em voo:

```mermaid
sequenceDiagram
    autonumber
    participant ORCH as Docker Engine / Host
    participant APP as darksafe-app (Next.js 15)
    participant TW as treasuryWorker
    participant SS as SideSwapService (ws)
    participant DB as Prisma Client

    ORCH->>APP: Envia SIGTERM
    APP->>TW: Sinaliza draining = true (não reivindica novos swaps)
    Note over TW: Aguarda conclusão do passo atômico corrente (ou timeout de drenamento)
    TW->>SS: Envia WebSocket Close Frame (1000 Normal Closure)
    SS-->>TW: Conexão WS encerrada limpo
    TW->>DB: Persiste último checkpoint de estado e libera timers
    APP->>DB: Executa prisma.$disconnect()
    APP-->>ORCH: Processo encerra com exit code 0
```

### E.2 Controles de Prevenção de Vazamento de Memória (*Memory Leak Guards*)

Em processos Node.js de longa duração (*long-running services*), pequenos vazamentos acumulam-se ao longo de semanas. O **Dark Safe** aplica cinco controles preventivos:

1. **Mapas de Correlação Limitados no `SideSwapService` (`ws`):** Toda requisição pendente registrada no mapa de correlação de mensagens WebSocket possui um timer de timeout associado que obrigatoriamente remove a entrada em caso de resposta, erro ou desconexão, impedindo crescimento ilimitado de heap.
2. **Singleton Seguro de Prisma Client:** Em desenvolvimento e produção, a instância do Prisma ORM 6 é reutilizada via escopo singleton controlado, prevenindo exaustão de descritores de arquivo ou pools de conexão.
3. **Consultas Sempre Paginadas em Entidades Crescentes:** Rotas que consultam `Charge`, `LedgerEntry`, `TreasurySwap`, `WithdrawalRequest` e `AuditLog` impõem limites superiores de página (`take` validado via `Zod`), impedindo carregamento acidental de tabelas inteiras na memória do servidor.
4. **Encerramento Explícito de Agentes SOCKS5:** Instâncias do `socks-proxy-agent` configuradas para o container `darksafe-tor` aplicam timeouts estritos de socket e leitura, liberando conexões ociosas quando circuitos Tor oscilam.
5. **Segregação de Payloads de Criptografia:** Buffers temporários utilizados pelo `src/lib/crypto.ts` na decifragem AES-256-GCM vivem apenas no escopo léxico da operação corrente e nunca são armazenados em caches globais de longa duração em memória.

### E.3 Comportamento de Recuperação em Caso de `SIGKILL` (Falha Abrupta)

Mesmo na hipótese extrema de queda repentina de energia ou `OOMKiller` (`SIGKILL`, que impede o *graceful shutdown*):

- **Banco de Dados:** SQLite em modo WAL e PostgreSQL garantem atomicidade ACID das transações já comitadas e rollback automático das transações incompletas.
- **Ledger Contábil:** Como cada lançamento (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`) é gravado atomicamente com seu `balanceAfter`, não existe estado intermediário corrompido.
- **Tesouraria:** Swaps interrompidos em `PROCESSING` são detectados automaticamente após a janela de *lease timeout* e retomados de forma idempotente utilizando o `providerRef` previamente persistido.

---

*Fim da Especificação Arquitetural Completa — Dark Safe (DarkSafe).*
---

## Apêndice F — Estratégia de Migrações Seguras de Schema (Prisma ORM 6)

Em uma plataforma financeira em produção contínua, alterações de banco de dados nunca podem corromper registros históricos do `LedgerEntry`, invalidar ciphertexts de `SystemConfig`/`PlatformCredential` ou interromper a ingestão de webhooks Pix.

### F.1 Padrão Expand-and-Contract Aplicado ao Dark Safe

Sempre que uma evolução estrutural de schema é planejada para uma nova release (`v2.x+`), o processo segue o padrão **Expand-and-Contract**:

1. **Fase Expand (Aditiva e Compatível):**
   - Novas colunas são adicionadas como opcionais ou com valor padrão determinístico (`DEFAULT`).
   - Novos índices compostos são criados sem remover índices existentes em uso pelas rotas atuais.
   - Migrações são aplicadas automaticamente via `prisma migrate deploy` no entrypoint do container `darksafe-app`.

2. **Fase Backfill (Migração Segura de Dados):**
   - Quando novos campos cifrados são introduzidos, o backfill utiliza exclusivamente `src/lib/crypto.ts` (AES-256-GCM com novo `iv` de 96 bits por registro).
   - Registros históricos de `LedgerEntry` e `AuditLog` permanecem estritamente intocados (imutabilidade preservada).

3. **Fase Contract (Limpeza Pós-Validação):**
   - Somente após validação completa em produção (confirmando `GET /api/health` saudável e reconciliação contábil 100% íntegra) colunas legadas obsoletas são removidas em release posterior.

### F.2 Regras Invioláveis de Migração no Dark Safe

- **Nunca reescrever migrações já aplicadas em produção:** Todo ajuste ocorre via nova migração incremental versionada em `prisma/migrations/`.
- **Proibição de `prisma db push` em produção:** Apenas `prisma migrate deploy` determinístico é permitido no entrypoint produtivo.
- **Backup Pré-Migração Obrigatório:** Todo upgrade de release é precedido de snapshot consistente do volume SQLite WAL ou dump/PITR PostgreSQL.
- **Validação em Modo Sandbox:** Toda nova migração é exercitada previamente em ambiente com Modo Sandbox ativo, validando criação de `Charge`, crédito em `LedgerEntry`, avanço de `TreasurySwap` e fluxo `WithdrawalRequest`.

### F.3 Resumo Final de Maturidade Arquitetural

| Dimensão | Status Atual |
| :--- | :--- |
| **Arquitetura Full-Stack & Instrumentation Worker** | Validada e Operacional em Produção |
| **Ledger de Partidas Dobradas (`LedgerEntry`)** | Atômico, Imutável e Reconciliável |
| **Multi-Gateway Pix/DePix (`pix2depix`, `depixapp`, `flipdepix`)** | Desacoplado via Adapter Pattern com Fallback |
| **Tesouraria Multi-Etapa (`DEPIX_TO_LBTC -> LBTC_TO_XMR -> XMR_TO_LIQUIDITY`)** | FSM Idempotente com `ws` e Tor SOCKS5 |
| **Isolamento de Privacidade (`darksafe-net` + `privacy-nodes`)** | Zero Exposição Pública de RPCs |
| **Prontidão para Evolução Contínua** | Modular, Documentada por ADRs e Escalável |

---

*Fim da Especificação Arquitetural — Dark Safe (DarkSafe).*
