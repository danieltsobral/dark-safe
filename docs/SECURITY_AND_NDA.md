# Arquitetura de Segurança, Criptografia e Conformidade NDA — Dark Safe (DarkSafe)

> [!CAUTION]
> **DOCUMENTO DE ARQUITETURA DE SEGURANÇA (NDA COMPLIANT)**
>
> Este documento apresenta a postura de segurança, o modelo de ameaças (**STRIDE**), o desenho do cofre criptográfico **AES-256-GCM**, os controles de autenticação/autorização, a segmentação de rede com **Tor SOCKS5** e os playbooks de resposta a incidentes implementados na plataforma **Dark Safe**. Por força do contrato **Freelance NDA**, nenhuma chave criptográfica, segredo de produção, código-fonte proprietário ou endpoint real é exposto.

---

## Sumário

1. [Política de NDA, Propriedade Intelectual e Sanitização](#1-política-de-nda-propriedade-intelectual-e-sanitização)
2. [Visão de Defesa em Profundidade (Defense-in-Depth)](#2-visão-de-defesa-em-profundidade-defense-in-depth)
3. [Modelagem de Ameaças STRIDE para Plataformas Fintech e Tesouraria](#3-modelagem-de-ameaças-stride-para-plataformas-fintech-e-tesouraria)
4. [Cofre Criptográfico AES-256-GCM e Gestão de Segredos](#4-cofre-criptográfico-aes-256-gcm-e-gestão-de-segredos)
5. [Identidade, Autenticação (JWT + 2FA TOTP), RBAC e Bot API Tokens](#5-identidade-autenticação-jwt--2fa-totp-rbac-e-bot-api-tokens)
6. [Segurança de Webhooks, Validação Estrita e Proteção Contra Replay](#6-segurança-de-webhooks-validação-estrita-e-proteção-contra-replay)
7. [Segmentação de Rede, Isolamento Docker e Privacidade via Tor SOCKS5](#7-segmentação-de-rede-isolamento-docker-e-privacidade-via-tor-socks5)
8. [Trilha de Auditoria Imutável (`AuditLog`) e Rastreabilidade Forense](#8-trilha-de-auditoria-imutável-auditlog-e-rastreabilidade-forense)
9. [Playbook de Resposta a Incidentes Operacionais e Financeiros](#9-playbook-de-resposta-a-incidentes-operacionais-e-financeiros)

---

## 1. Política de NDA, Propriedade Intelectual e Sanitização

O **Dark Safe** foi projetado e entregue como um projeto **Freelance de Engenharia de Software Full-Stack e Sistemas Fintech**, regido por acordo formal de confidencialidade (**NDA**). A publicação desta documentação técnica de portfólio segue uma metodologia estrita de **sanitização em 4 camadas**:

1. **Remoção Integral de Código Proprietário:** Nenhum algoritmo proprietário de roteamento comercial, script de deploy produtivo ou componente de código-fonte real é reproduzido.
2. **Zero Artefatos Criptográficos Reais:** Chaves mestras, vetores de inicialização, *salts*, tokens de gateways (`pix2depix`, `depixapp`, `flipdepix`), credenciais de RPC Monero/Liquid e segredos TOTP existem exclusivamente nos ambientes seguros do contratante.
3. **Abstração de Topologia Produtiva:** Nomes de serviços Docker (`darksafe-net`, `darksafe-tor`, `darksafe-monero-rpc`) e rotas conceituais (`/api/webhooks/*`, `/api/health`) ilustram a arquitetura de engenharia sem revelar IPs, domínios, portas externas ou certificados reais.
4. **Conformidade Contínua:** Toda documentação foi revisada para demonstrar senioridade técnica em criptografia aplicada, segurança de aplicações web (OWASP ASVS) e sistemas contábeis, mantendo 100% de sigilo sobre os dados e operações do cliente.

---

## 2. Visão de Defesa em Profundidade (Defense-in-Depth)

Em plataformas que custodiam ou orquestram liquidez digital e comissões financeiras, a segurança não pode depender de um único perímetro. O **Dark Safe** aplica seis camadas concêntricas de proteção:

```mermaid
flowchart LR
    subgraph L1["Camada 1: Perímetro & Transporte"]
        TLS["TLS 1.3 + Headers de Segurança\n(HSTS, CSP, X-Frame-Options)"]
    end

    subgraph L2["Camada 2: Edge & Identidade"]
        EDGE["Next.js Edge Middleware\nJWT (jose) + RBAC + 2FA TOTP"]
    end

    subgraph L3["Camada 3: Validação & Domínio"]
        ZOD["Zod Strict Schemas +\nWebhook HMAC + Idempotência"]
    end

    subgraph L4["Camada 4: Integridade Contábil"]
        LEDGER["Atomic Double-Entry Ledger\n+ Balance Invariant Checks"]
    end

    subgraph L5["Camada 5: Criptografia em Repouso"]
        VAULT["AES-256-GCM Vault\n(IV + AuthTag por Registro)"]
    end

    subgraph L6["Camada 6: Isolamento de Rede & Auditoria"]
        NET["darksafe-net + Tor SOCKS5 +\nImmutable AuditLog"]
    end

    L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

---

## 3. Modelagem de Ameaças STRIDE para Plataformas Fintech e Tesouraria

A modelagem de ameaças do **Dark Safe** foi conduzida aplicando a metodologia **STRIDE** sobre os fluxos de maior criticidade: autenticação, ingestão de webhooks Pix/DePix, movimentação do ledger, execução de swaps na tesouraria e liquidação de saques P2P.

### 3.1 Matriz STRIDE de Ameaças e Mitigações

| Categoria STRIDE | Ameaça Concreta no Contexto Dark Safe | Impacto Potencial | Controles e Mitigações Implementados |
| :--- | :--- | :--- | :--- |
| **S — Spoofing (Falsificação de Identidade)** | Atacante forja webhook de pagamento Pix confirmado para creditar comissão indevida no ledger de um operador. | Crítico (Perda financeira direta / emissão de saldo sem lastro) | Verificação criptográfica de assinatura do webhook por gateway, validação de segredo armazenado no cofre AES-256-GCM, checagem de existência e estado da `Charge` no banco e suporte a allowlist de origem. |
| **S — Spoofing (Falsificação de Identidade)** | Roubo de credenciais de login de um `ADMIN` ou `USER` via phishing ou credential stuffing. | Crítico (Acesso a painel administrativo ou saques) | Senhas com hash `bcryptjs` (salt único e fator de custo elevado), obrigatoriedade/suporte a **2FA TOTP**, cookies de sessão `HttpOnly`, `Secure`, `SameSite=Lax` assinados via `jose` com expiração controlada. |
| **S — Spoofing (Falsificação de Identidade)** | Sequestro ou força bruta de API Token utilizado por bots de operadores (Telegram). | Alto (Geração não autorizada de cobranças em nome do operador) | Tokens de alta entropia criptográfica (256 bits), busca via hash SHA-256 em tempo constante, revogação instantânea via painel e escopo estritamente limitado (bot não aprova saques nem altera configs). |
| **T — Tampering (Adulteração de Dados)** | Adulteração direta de registros em `SystemConfig` ou `PlatformCredential` no banco de dados (ex.: troca de endereço de destino de swap). | Crítico (Desvio de fundos de tesouraria) | Cifragem autenticada **AES-256-GCM**: qualquer alteração de um único bit no ciphertext ou no `iv` invalida a `authTag`, fazendo a decifragem falhar imediatamente e abortando a operação de tesouraria com alerta de auditoria. |
| **T — Tampering (Adulteração de Dados)** | Modificação maliciosa de saldos ou entradas históricas no ledger contábil. | Crítico (Fraude contábil) | Modelo append-only de `LedgerEntry` com encadeamento lógico via `balanceAfter`, reconciliação periódica (`SUM(entries) == currentBalance`) e registro obrigatório de `MANUAL_ADJUSTMENT` no `AuditLog`. |
| **R — Repudiation (Repúdio)** | Administrador nega ter aprovado um saque P2P (`PAID`), alterado uma taxa de `Plan` ou rotacionado uma chave de gateway. | Alto (Falha de governança e compliance interno) | Toda ação sensível gera um registro imutável em `AuditLog` contendo `actorId`, `action`, `targetEntity`, `targetId`, `metadata` estruturado e timestamp UTC. |
| **I — Information Disclosure (Vazamento de Informação)** | Exposição de dump do banco de dados contendo chaves de API de gateways, credenciais RPC ou segredos P2P. | Crítico (Comprometimento total de integrações) | Segredos nunca são persistidos em texto plano; `SystemConfig` e `PlatformCredential` armazenam apenas ciphertext AES-256-GCM com `iv` e `authTag` exclusivos; a Master Key reside isolada em variável de ambiente do runtime. |
| **I — Information Disclosure (Vazamento de Informação)** | Correlação de endereço IP do servidor da aplicação com transações de tesouraria Monero / liquidez externa. | Alto (Perda de privacidade operacional) | Perfil Docker `privacy-nodes` isola `darksafe-monero-rpc` e roteia comunicações sensíveis através do proxy `darksafe-tor` via `socks-proxy-agent` dentro da rede privada `darksafe-net`. |
| **D — Denial of Service (Negação de Serviço)** | Enxurrada de webhooks duplicados ou payloads malformados visando esgotar conexões do banco ou travar o `treasuryWorker`. | Médio/Alto (Indisponibilidade de liquidação) | Validação antecipada com `Zod` rejeitando payloads inválidos antes de tocar no banco, idempotência imediata para eventos já processados e isolamento assíncrono do worker com backoff exponencial. |
| **E — Elevation of Privilege (Escalação de Privilégio)** | Operador (`USER`) tenta invocar endpoints administrativos (`/api/admin/*`) ou manipular IDs de cobranças/saques de terceiros (IDOR). | Crítico (Acesso irrestrito ao sistema) | Enforcement em dupla camada: Edge Middleware valida `role` para prefixos administrativos e cada Route Handler revalida posse de recurso (`where: { id, userId: session.userId }`) no Prisma. |

---
## 4. Cofre Criptográfico AES-256-GCM e Gestão de Segredos

Em uma plataforma fintech multi-gateway com tesouraria automatizada, o banco de dados precisa armazenar configurações dinâmicas sensíveis — chaves de API dos gateways Pix/DePix, segredos de assinatura de webhooks, credenciais de `monero-wallet-rpc`, chaves de carteiras Liquid, segredos TOTP 2FA e metadados de canais P2P. Armazenar qualquer um desses dados em texto plano ou em cifragem sem autenticação (como AES-CBC sem HMAC) é inaceitável.

### 4.1 Arquitetura do Módulo Criptográfico (`src/lib/crypto.ts`)

O **Dark Safe** implementa cifragem autenticada **AEAD (Authenticated Encryption with Associated Data)** utilizando o algoritmo **AES-256-GCM** nativo do módulo `crypto` do Node.js (OpenSSL).

```mermaid
flowchart LR
    PLAIN["Segredo em Texto Plano\n(ex.: Gateway Token / RPC Secret)"] --> ENC["AES-256-GCM Encrypt"]
    MK["Master Key (256-bit)\n(Runtime Env — Nunca no Banco)"] --> ENC
    IV["CSPRNG Random IV\n(96-bit único por gravação)"] --> ENC
    ENC --> CT["Ciphertext"]
    ENC --> TAG["AuthTag (128-bit)\nIntegridade & Autenticidade"]
    CT --> DB[("SystemConfig /\nPlatformCredential")]
    IV --> DB
    TAG --> DB
```

#### Propriedades de Segurança Garantidas

| Propriedade | Implementação no Dark Safe | Risco Eliminado |
| :--- | :--- | :--- |
| **Confidencialidade Forte** | Chave simétrica de 256 bits (`AES-256-GCM`) mantida exclusivamente em memória de processo via variável de ambiente segura. | Leitura de segredos em caso de comprometimento de backup ou dump SQL. |
| **Unicidade de IV (Nonce)** | Todo evento de escrita ou atualização gera um novo Vetor de Inicialização (`iv`) criptograficamente aleatório via CSPRNG (`crypto.randomBytes`). | Reutilização de nonce (que quebraria a segurança do modo GCM) e correlação de segredos idênticos. |
| **Integridade Autenticada (`authTag`)** | Cada registro armazena sua própria `authTag` de 128 bits, verificada obrigatoriamente na decifragem. | Adulteração silenciosa (*bit-flipping* / *chosen-ciphertext attack*) de endereços ou chaves no banco. |
| **Segregação Lógica de Cofres** | Separação entre `SystemConfig` (parâmetros operacionais do motor) e `PlatformCredential` (cofre categorizado para governança administrativa). | Vazamento acidental de credenciais de carteira em rotinas de leitura de configuração geral. |
| **Mascaramento na Interface** | Endpoints administrativos retornam valores sensíveis mascarados por padrão; revelação explícita exige permissão `ADMIN` e gera evento em `AuditLog`. | Exposição acidental em capturas de tela, logs de proxy ou sessões compartilhadas. |

### 4.2 Categorização do Cofre `PlatformCredential`

O cofre interno organiza credenciais críticas em quatro domínios operacionais distintos, facilitando auditoria e rotação periódica:

1. **`CARTEIRA`:** Credenciais de acesso a serviços de carteira (Liquid Wallet / Monero Wallet RPC), senhas de desbloqueio operacional e identificadores de conta.
2. **`GATEWAY`:** Chaves de API, *client secrets* e *webhook signing secrets* para `pix2depix`, `depixapp` e `flipdepix`.
3. **`PRIVACIDADE`:** Configurações de controle do proxy Tor SOCKS5 (`darksafe-tor`), credenciais de autenticação SOCKS e endpoints `.onion` privados.
4. **`P2P`:** Tokens e identificadores operacionais utilizados na gestão de ordens de escrow nos canais `ROBOSATS`, `RETOSWAP` e `OTC_MANUAL`.

### 4.3 Ciclo de Vida e Rotação da Master Key

- A **Master Key** nunca é versionada em Git, nunca é gravada em disco pela aplicação e nunca é emitida em logs de inicialização ou stack traces.
- Na inicialização do container, a presença e o formato (entropia/comprimento) da chave são validados com estratégia *fail-fast*: a aplicação recusa iniciar se o ambiente criptográfico estiver mal configurado.
- O procedimento de rotação de credenciais individuais é suportado *online* via painel `ADMIN` (re-cifrando com novo `iv` e `authTag` e registrando `rotatedAt` + `AuditLog`), enquanto a rotação da Master Key segue um script controlado de re-envelope em janela de manutenção.

---

## 5. Identidade, Autenticação (JWT + 2FA TOTP), RBAC e Bot API Tokens

### 5.1 Autenticação de Usuários e Gestão de Sessão

- **Armazenamento de Senhas:** Hash adaptativo com `bcryptjs` utilizando *salt* único gerado por usuário e fator de custo calibrado para equilibrar resistência a ataques de GPU offline com latência aceitável de login.
- **Tokens de Sessão (`jose`):** Emissão de JWTs assinados utilizando a biblioteca `jose` (padrão Web Crypto / compatível com Next.js Edge Runtime). Os tokens trafegam exclusivamente em cookies `HttpOnly`, `Secure` (em produção TLS) e `SameSite=Lax`, prevenindo exfiltração via XSS (`document.cookie`) e mitigando CSRF.
- **Autenticação em Dois Fatores (2FA TOTP):** Suporte nativo ao padrão RFC 6238 (TOTP compatível com aplicativos autenticadores). O segredo TOTP de cada usuário é armazenado cifrado via AES-256-GCM. A sessão JWT inclui a claim de verificação 2FA, bloqueando o acesso às rotas protegidas enquanto o segundo fator não for validado.

### 5.2 Controle de Acesso Baseado em Papéis (RBAC)

O **Dark Safe** impõe segregação rigorosa entre os dois perfis de usuário (`ADMIN` e `USER`/Operador) tanto no **Edge Middleware** quanto nos **Route Handlers**:

| Capacidade / Recurso | `USER` (Operador) | `ADMIN` (Administrador) |
| :--- | :---: | :---: |
| Gerar cobranças Pix e consultar próprias cobranças | Permitido (escopo próprio) | Permitido (visão global) |
| Consultar próprio extrato no `LedgerEntry` | Permitido (somente leitura) | Permitido (visão global) |
| Solicitar saque P2P (`WithdrawalRequest`) | Permitido (até saldo disponível) | Permitido + Gestão de Escrow |
| Gerenciar próprio Bot API Token | Permitido (gerar/rotacionar) | Permitido (revogar de qualquer usuário) |
| Aprovar/Liquidar/Rejeitar Saques P2P | **Bloqueado (403)** | Permitido (auditado) |
| Executar `MANUAL_ADJUSTMENT` no Ledger | **Bloqueado (403)** | Permitido (justificativa obrigatória + AuditLog) |
| Acessar/Editar `SystemConfig` e `PlatformCredential` | **Bloqueado (403)** | Permitido (AES-256-GCM + AuditLog) |
| Monitorar/Reprocessar `TreasurySwap` | **Bloqueado (403)** | Permitido |
| Alternar Modo Sandbox / Simular Pagamento | **Bloqueado (403)** | Permitido (com registro em AuditLog) |
| Gerenciar `Plan` (taxas/comissões) e contas de usuários | **Bloqueado (403)** | Permitido |

### 5.3 Segurança de API Tokens para Bots Externos

Operadores podem automatizar a emissão de cobranças via bots (por exemplo, Telegram) sem compartilhar suas credenciais de login humano ou contornar o 2FA:

- **Princípio do Menor Privilégio:** Um Bot API Token tem escopo restrito à criação e consulta de status de cobranças do operador proprietário. Ele **não** possui permissão para solicitar saques, alterar configurações ou acessar rotas administrativas.
- **Armazenamento Híbrido Seguro:** O token é validado por meio de seu hash SHA-256 (`apiTokenHash`) com comparação segura contra ataques de temporização (*timing attacks*), enquanto sua cópia cifrada em AES-256-GCM (`apiTokenEnc`) permite gerenciamento seguro pelo operador autenticado.
- **Revogação Imediata:** A rotação ou desativação do token invalida instantaneamente todas as requisições futuras do bot sem afetar a sessão web do operador.

---

## 6. Segurança de Webhooks, Validação Estrita e Proteção Contra Replay

Endpoints de webhook (`/api/webhooks/*`) representam a fronteira de entrada mais sensível de qualquer fintech, pois confirmam a entrada de recursos financeiros e disparam créditos no ledger e movimentações de tesouraria.

### Pipeline de Verificação de Webhooks

1. **Verificação de Assinatura Criptográfica:** Antes de qualquer parse de negócio, o corpo bruto (*raw body*) da requisição é validado contra o cabeçalho de assinatura enviado pelo gateway (`pix2depix`, `depixapp` ou `flipdepix`), utilizando o segredo correspondente decifrado sob demanda do cofre `PlatformCredential` / `SystemConfig`.
2. **Validação Estrita de Schema com `Zod`:** O payload JSON é validado contra um schema `Zod` rigoroso (tipagem forte de valores monetários, identificadores externos e enums de status). Campos inesperados ou valores negativos/NaN são descartados com `400 Bad Request`.
3. **Proteção Contra Replay e Duplicação (Idempotência):**
   - Cada evento é cruzado com o registro `Charge` correspondente via `externalId`.
   - Se a `Charge` já estiver em estado terminal (`PAID`, `EXPIRED`), o handler reconhece o evento como entrega duplicada, registra observabilidade e retorna `200 OK` **sem** gerar novo `LedgerEntry` nem novo `TreasurySwap`.
   - A transição `PENDING -> PAID` ocorre dentro de uma transação atômica com predicado condicional (`where: { id, status: 'PENDING' }`), eliminando completamente a janela de *race condition* caso o gateway dispare dois webhooks simultâneos no mesmo milissegundo.
4. **Segregação de Ambiente (Sandbox vs Produção):** Webhooks reais nunca alteram cobranças marcadas como `isSandbox: true`, e a rota administrativa de simulação Sandbox nunca opera sobre cobranças produtivas (`isSandbox: false`).

---
## 7. Segmentação de Rede, Isolamento Docker e Privacidade via Tor SOCKS5

A segurança de uma plataforma que interage com carteiras digitais e serviços de liquidez não termina na camada de aplicação. O **Dark Safe** adota **segmentação estrita de rede em nível de containers** para reduzir a superfície de ataque e proteger metadados operacionais.

### 7.1 Topologia de Rede Isolada (`darksafe-net`)

```mermaid
flowchart TB
    EXT["Internet Pública\n(Clientes HTTPS + Gateways Webhooks)"]
    RP["Reverse Proxy TLS\n(Única Porta Pública: 443)"]

    subgraph Isolated["Bridge Interna Isolada: darksafe-net"]
        APP["darksafe-app\n(Next.js 15 + treasuryWorker)\nSem portas RPC expostas"]
        DB[("Persistência\nVolume Isolado")]
        TOR["darksafe-tor\n(Proxy SOCKS5 Interno)\nProfile: privacy-nodes"]
        XMR["darksafe-monero-rpc\n(Wallet RPC Interno)\nProfile: privacy-nodes"]
    end

    TOR_NET["Rede Tor\n(Tráfego Outbound Privado)"]

    EXT --> RP
    RP -->|"HTTP Interno"| APP
    APP --> DB
    APP -->|"socks-proxy-agent"| TOR
    APP -->|"JSON-RPC Interno"| XMR
    XMR -->|"Daemon / Outbound via Tor"| TOR
    TOR --> TOR_NET
```

### 7.2 Princípios de Endurecimento de Infraestrutura

- **Zero Exposição de RPCs ao Host:** O container `darksafe-monero-rpc` e o proxy `darksafe-tor` **não** publicam portas (`ports:`) na interface do host nem em `0.0.0.0` público. Eles são acessíveis exclusivamente pelo DNS interno da bridge `darksafe-net`.
- **Roteamento Seletivo com `socks-proxy-agent`:** Chamadas sensíveis realizadas pelo `TrocadorService` e comunicações associadas ao `MoneroRpcService` utilizam `socks-proxy-agent` apontando para o container `darksafe-tor`, impedindo o vazamento do IP real do servidor de aplicação para serviços de liquidez de terceiros.
- **Ativação Modular via Profile `privacy-nodes`:** Ambientes de homologação ou Sandbox podem subir apenas `darksafe-app` sem os nós de privacidade, enquanto o ambiente produtivo ativa integralmente o profile `privacy-nodes` com healthchecks coordenados.
- **Empacotamento Higienizado de Releases:** Os scripts `pack-release.ps1` (Windows) e `pack-release.sh` (Linux/macOS) constroem pacotes de distribuição excluindo automaticamente arquivos `.env`, bancos locais de desenvolvimento, chaves temporárias e diretórios de cache.

---

## 8. Trilha de Auditoria Imutável (`AuditLog`) e Rastreabilidade Forense

Toda plataforma financeira sujeita a governança interna precisa responder, com precisão forense, às perguntas: **quem fez**, **o que fez**, **quando fez**, **em qual entidade** e **com qual contexto**.

### 8.1 Taxonomia de Eventos Registrados em `AuditLog`

| Categoria | Exemplos de Eventos Auditados | Metadados Estruturados Capturados |
| :--- | :--- | :--- |
| **Autenticação & Segurança** | `AUTH_LOGIN_SUCCESS`, `AUTH_LOGIN_FAILED`, `TWO_FACTOR_ENABLED`, `TWO_FACTOR_RESET`, `API_TOKEN_ROTATED` | `userId`, IP de origem, User-Agent sanitizado, timestamp UTC. |
| **Operações Financeiras & Ledger** | `CHARGE_CONFIRMED_WEBHOOK`, `CHARGE_SIMULATED_SANDBOX`, `LEDGER_MANUAL_ADJUSTMENT` | `chargeId`/`ledgerEntryId`, `amount`, `balanceAfter`, justificativa administrativa. |
| **Saques P2P & Escrow** | `WITHDRAWAL_REQUESTED`, `WITHDRAWAL_MOVED_TO_ESCROW`, `WITHDRAWAL_PAID`, `WITHDRAWAL_REJECTED` | `withdrawalId`, `channel` (`ROBOSATS`/`RETOSWAP`/`OTC_MANUAL`), `escrowReference`, `actorId`. |
| **Tesouraria Automatizada** | `TREASURY_SWAP_STAGE_CHANGED`, `TREASURY_SWAP_FAILED`, `TREASURY_SWAP_MANUAL_RETRY` | `swapId`, `stage`, `providerRef`, `retryCount`, código de erro sanitizado. |
| **Cofre & Configuração** | `SYSTEM_CONFIG_UPDATED`, `CREDENTIAL_CREATED`, `CREDENTIAL_ROTATED`, `CREDENTIAL_VIEWED`, `SANDBOX_MODE_TOGGLED` | Chave/categoria afetada (`CARTEIRA`/`GATEWAY`/`PRIVACIDADE`/`P2P`) — **nunca** o valor em texto plano do segredo. |

### 8.2 Regras de Privacidade em Logs (Zero Secret Leakage)

- O módulo de auditoria e o logger da aplicação aplicam sanitização estrita: segredos decifrados do cofre AES-256-GCM, tokens JWT, senhas, segredos TOTP e payloads completos de chaves privadas **nunca** são serializados em `AuditLog.metadata` nem em `stdout`/`stderr`.
- Registros de `AuditLog` seguem política *append-only* na camada de aplicação (nenhuma rota da API oferece `UPDATE` ou `DELETE` sobre logs de auditoria).

---

## 9. Playbook de Resposta a Incidentes Operacionais e Financeiros

Para assegurar continuidade de negócio e resposta rápida a anomalias em produção, a arquitetura do **Dark Safe** suporta procedimentos operacionais claros para os cinco cenários críticos de incidente:

### Cenário 1: Suspeita de Vazamento de Chave de Gateway (`pix2depix` / `depixapp` / `flipdepix`)

1. **Contenção Imediata:** No painel `ADMIN`, desabilitar o gateway comprometido em `SystemConfig` e promover imediatamente um gateway secundário saudável como primário.
2. **Revogação & Rotação:** Revogar a chave antiga diretamente no portal do provedor, gerar nova chave + novo *webhook signing secret* e atualizar o registro correspondente em `PlatformCredential` (re-cifrado automaticamente com novo `iv` e `authTag` AES-256-GCM).
3. **Auditoria Retroativa:** Cruzar eventos `CHARGE_CONFIRMED_WEBHOOK` no `AuditLog` durante a janela de exposição com o extrato oficial do provedor.

### Cenário 2: Falha ou Travamento no Pipeline de Tesouraria (`TreasurySwap` em `FAILED`)

1. **Diagnóstico:** Inspecionar o `stage` atual (`DEPIX_TO_LBTC`, `LBTC_TO_XMR`, `XMR_TO_LIQUIDITY`), o `providerRef` persistido e o status de conectividade em `/api/health` (verificando especialmente `darksafe-tor` e `darksafe-monero-rpc`).
2. **Verificação Externa Idempotente:** Confirmar o status da ordem diretamente no SideSwap ou Trocador pelo `providerRef` antes de qualquer ação, evitando reenvio duplicado de fundos.
3. **Recuperação:** Corrigir a conectividade (ex.: reiniciar circuito Tor) e acionar o reprocessamento controlado pelo painel `ADMIN`, que registra o evento no `AuditLog`.

### Cenário 3: Erro de Integridade Criptográfica (`authTag` inválida na decifragem)

1. **Interpretação:** Uma falha de autenticação GCM indica ou inconsistência da Master Key de ambiente ou adulteração direta de registro em `SystemConfig`/`PlatformCredential` no banco.
2. **Ação Imediata:** A aplicação aborta automaticamente a operação afetada (fail-closed). Isolar o acesso ao banco de dados, verificar a integridade da Master Key no ambiente de execução e comparar o registro afetado contra o último backup íntegro e o `AuditLog`.

### Cenário 4: Suspeita de Divergência Contábil no Ledger

1. **Congelamento Preventivo:** Pausar novas aprovações de saques P2P (`PENDING` -> `IN_P2P_ESCROW`).
2. **Execução de Reconciliação:** Executar a verificação de invariante contábil comparando `SUM(LedgerEntry.amount)` com `balanceAfter` por usuário e cruzando `COMMISSION_CREDIT` com cobranças `PAID` (excluindo registros `isSandbox: true`).
3. **Correção Auditada:** Caso seja necessária correção operacional legítima, aplicá-la exclusivamente via `MANUAL_ADJUSTMENT` documentado, jamais por edição direta de tabela SQL.

### Cenário 5: Comprometimento de Conta de Operador ou Perda de Dispositivo 2FA

1. **Bloqueio de Sessão e Bot:** Desativar a conta ou rotacionar/revogar imediatamente o `apiTokenHash` do bot e invalidar sessões ativas.
2. **Reset Controlado de 2FA:** Somente um `ADMIN` autenticado (após verificação fora de banda da identidade do operador) pode resetar o segredo TOTP, forçando novo pareamento e registrando `TWO_FACTOR_RESET` no `AuditLog`.

---

*Consulte [README.md](../README.md) para a visão completa do projeto e [ARCHITECTURE.md](./ARCHITECTURE.md) para os diagramas C4 e ADRs.*
---

## 10. Matriz de Conformidade OWASP ASVS (Nível 2 / Fintech) e Controles de Aplicação

Para assegurar rigor de engenharia equivalente a instituições financeiras digitais, a arquitetura de segurança do **Dark Safe** foi alinhada aos domínios críticos do padrão **OWASP Application Security Verification Standard (ASVS Nível 2)**.

| Domínio OWASP ASVS | Requisito de Engenharia | Controle Concreto Implementado no Dark Safe |
| :--- | :--- | :--- |
| **V1 — Arquitetura e Modelagem de Ameaças** | Segregação clara entre zonas de confiança, componentes de borda e serviços sensíveis. | Separação entre Edge Middleware (`middleware.ts`), Route Handlers, serviços de domínio, cofre AES-256-GCM e rede Docker isolada `darksafe-net`. |
| **V2 — Autenticação** | Hashing resistente a força bruta offline e suporte a autenticação multifator (MFA). | `bcryptjs` com salt único e fator de custo calibrado + **2FA TOTP (RFC 6238)** com segredo cifrado em repouso. |
| **V3 — Gestão de Sessão** | Tokens assinados criptograficamente com proteção contra XSS e CSRF. | JWT assinado via `jose` armazenado em cookie `HttpOnly`, `Secure`, `SameSite=Lax`, validado na borda a cada requisição. |
| **V4 — Controle de Acesso** | Enforcement centralizado de papéis e prevenção de IDOR em todas as rotas. | RBAC (`ADMIN` vs `USER`) verificado no Edge Middleware e revalidado no nível de query Prisma (`where: { id, userId }`). |
| **V5 — Validação e Sanitização** | Validação estrita de entrada baseada em allowlist e prevenção de injeção SQL/XSS. | Schemas `Zod` em 100% das rotas REST e webhooks + queries parametrizadas do Prisma ORM 6 + escaping nativo do React 19. |
| **V6 — Criptografia em Repouso** | Uso exclusivo de algoritmos autenticados modernos com gestão segura de chaves e IVs. | **AES-256-GCM** (`src/lib/crypto.ts`) com `iv` CSPRNG de 96 bits e `authTag` de 128 bits exclusivos por registro; Master Key isolada em env. |
| **V7 — Tratamento de Erros e Logs** | Trilha de auditoria imutável sem vazamento de segredos ou stack traces. | `AuditLog` append-only com metadados estruturados sanitizados; respostas HTTP padronizadas sem detalhes internos. |
| **V8 — Proteção de Dados** | Minimização de exposição de dados sensíveis em respostas da API e backups. | Mascaramento padrão de `SystemConfig` e `PlatformCredential` na UI; exclusão automática de `.env` nos scripts `pack-release`. |
| **V9 — Comunicações** | Criptografia em trânsito e isolamento de tráfego interno sensível. | TLS 1.3 no Reverse Proxy externo; tráfego de tesouraria/privacidade roteado via `darksafe-tor` (`socks-proxy-agent`) na bridge `darksafe-net`. |
| **V13 — Segurança de API e Webhooks** | Autenticação dedicada para integrações máquina-a-máquina e proteção contra replay. | Bot API Tokens com escopo restrito e busca por SHA-256; webhooks verificados por assinatura criptográfica + idempotência transacional. |

---

## 11. Engenharia Criptográfica Aplicada: Detalhamento de Primitivas, Entropia e Ciclo de Chaves

Esta seção documenta as decisões criptográficas adotadas no **Dark Safe**, enfatizando o uso estrito de primitivas padronizadas e auditadas (zero criptografia caseira / *don't roll your own crypto*).

### 11.1 Especificação do Envelope AES-256-GCM (`src/lib/crypto.ts`)

| Parâmetro Criptográfico | Especificação Aplicada | Justificativa de Segurança |
| :--- | :--- | :--- |
| **Algoritmo** | `aes-256-gcm` (Node.js native `crypto` / OpenSSL) | Fornece confidencialidade e autenticidade em uma única passagem (AEAD), dispensando composição manual Encrypt-then-MAC propensa a erros. |
| **Tamanho da Chave Mestra** | 256 bits (32 bytes de entropia criptográfica) | Margem de segurança máxima contra força bruta simétrica e resistência a ataques quânticos (Grover reduz para 128 bits efetivos). |
| **Vetor de Inicialização (`iv`)** | 96 bits (12 bytes) gerados via `crypto.randomBytes(12)` a cada escrita | Comprimento ótimo recomendado pelo NIST SP 800-38D para modo GCM; evita custo extra de GHASH e previne colisão de nonce. |
| **Tag de Autenticação (`authTag`)** | 128 bits (16 bytes) validada obrigatoriamente na decifragem | Garante detecção imediata de qualquer adulteração no ciphertext ou no `iv` armazenados no banco de dados. |
| **Comportamento em Falha** | *Fail-Closed* (lança exceção controlada e aborta operação) | Impede que a aplicação prossiga com dados corrompidos ou adulterados em fluxos de gateway ou tesouraria. |

### 11.2 Detalhamento do Ciclo de Vida dos Tokens JWT (`jose`)

1. **Emissão:** Somente após validação bem-sucedida de `bcryptjs.compare()` sobre o hash armazenado.
2. **Claims Mínimas:** O payload JWT transporta estritamente o necessário para autorização na borda (`sub`, `role`, `twoFactorVerified`, `iat`, `exp`), evitando armazenar dados pessoais ou financeiros no token.
3. **Validação na Borda (`middleware.ts`):** `jose` valida assinatura, algoritmo explícito (prevenindo ataques de *algorithm confusion* como `alg: none`) e janela de expiração antes de encaminhar a requisição para qualquer Route Handler ou Server Component.
4. **Estágio Intermediário de 2FA:** Quando um usuário com `twoFactorEnabled: true` conclui o primeiro fator (senha), sua sessão permanece confinada exclusivamente à rota `/api/auth/2fa/verify` até que o código TOTP válido seja confirmado.

### 11.3 Segurança do TOTP (RFC 6238) e Bot API Tokens

- **TOTP 2FA:**
  - Segredo gerado com entropia criptográfica forte e persistido exclusivamente cifrado (`twoFactorSecretEnc` via AES-256-GCM).
  - Janela de tolerância temporal (*clock skew*) estritamente limitada ($\pm 1$ passo de 30 segundos) para equilibrar usabilidade com resistência a interceptação tardia.
- **Bot API Tokens (`/api/bot/*`):**
  - Gerados com 32 bytes aleatórios via CSPRNG (256 bits de entropia, tornando força bruta computacionalmente inviável).
  - Validação no caminho quente via hash SHA-256 (`apiTokenHash`) combinado com comparação segura em tempo constante (`crypto.timingSafeEqual`), mitigando ataques de canal lateral por temporização (*timing side-channel*).
  - Armazenamento paralelo cifrado (`apiTokenEnc`) exclusivamente para permitir ao operador autenticado recuperar/gerenciar seu token sem expô-lo em texto plano no banco.

---
---

## 12. Análise de Vetores de Ataque Específicos de Fintech, Pix/DePix e Tesouraria P2P

Além das vulnerabilidades web clássicas (OWASP Top 10), plataformas que orquestram pagamentos instantâneos, contabilidade de comissões e liquidação em ativos digitais enfrentam vetores de ataque altamente especializados. Abaixo estão detalhados oito cenários críticos e as defesas arquiteturais construídas no **Dark Safe**.

### 12.1 Falsificação e Replay de Webhooks Pix (`Webhook Forgery & Replay`)
- **Vetor:** Atacante captura ou fabrica um payload JSON simulando a confirmação de pagamento de uma cobrança `PENDING`, ou reenvia repetidamente um webhook legítimo já pago tentando creditar a comissão múltiplas vezes.
- **Defesa no Dark Safe:**
  1. Verificação obrigatória de assinatura criptográfica sobre o *raw body* usando o segredo específico do gateway (`pix2depix`, `depixapp`, `flipdepix`) recuperado do cofre AES-256-GCM.
  2. Validação estrita de schema `Zod` descartando campos extras e valores inválidos.
  3. Transição atômica condicional `where: { id, status: 'PENDING' }` dentro da transação Prisma: qualquer replay subsequente encontra `status === 'PAID'` e retorna `200 OK` sem disparar `LedgerEntry` nem `TreasurySwap`.

### 12.2 Ataque de Condição de Corrida em Saques (`Double-Withdrawal Race Condition`)
- **Vetor:** Operador mal-intencionado dispara 10 requisições paralelas (`Promise.all` / HTTP/2 multiplexing) para `POST /api/withdrawals` solicitando o total do seu saldo disponível simultaneamente.
- **Defesa no Dark Safe:**
  - Toda a verificação de saldo, gravação do `WITHDRAWAL_DEBIT` com cálculo de `balanceAfter` e criação da `WithdrawalRequest` ocorre em transação ACID serializada. Apenas uma requisição obtém sucesso; as demais 9 leem o novo `balanceAfter` igual a zero e são rejeitadas com `422 Unprocessable Entity`.

### 12.3 Manipulação de Escopo e IDOR entre Operadores (`Broken Object Level Authorization`)
- **Vetor:** Operador autenticado (`USER`) tenta enumerar ou manipular IDs de cobranças (`GET /api/charges/:id`), extratos ou saques pertencentes a outro operador.
- **Defesa no Dark Safe:**
  - Nenhuma query de leitura ou mutação para papel `USER` confia apenas no `id` vindo da URL; todas aplicam filtro composto obrigatório amarrado ao `session.userId` extraído do JWT verificado via `jose`.

### 12.4 Comprometimento de Dump SQL ou Backup do Banco de Dados
- **Vetor:** Acesso indevido a um arquivo de backup SQLite ou dump PostgreSQL contendo as tabelas `User`, `SystemConfig`, `PlatformCredential` e `WithdrawalRequest`.
- **Defesa no Dark Safe:**
  - Senhas protegidas com `bcryptjs`; tokens de bot protegidos com SHA-256 + AES-256-GCM; segredos TOTP, credenciais de gateways, chaves RPC, configurações sensíveis e destinos de saque cifrados individualmente com **AES-256-GCM** (`iv` + `authTag` exclusivos), cuja Master Key nunca reside no banco de dados.

### 12.5 Adulteração Direta de Configurações no Banco (`Database Tampering`)
- **Vetor:** Atacante com acesso de escrita limitado ao banco tenta substituir um endereço de carteira ou chave de gateway em `SystemConfig` / `PlatformCredential` para redirecionar liquidez da tesouraria.
- **Defesa no Dark Safe:**
  - Como AES-256-GCM é uma primitiva autenticada (AEAD), qualquer modificação sem posse da Master Key produz `authTag` inválida; a decifragem falha imediatamente em modo *fail-closed* antes que qualquer transação Liquid/Monero seja construída.

### 12.6 Ataque de Canal Lateral por Temporização (`Timing Side-Channel`)
- **Vetor:** Medição estatística do tempo de resposta em `/api/bot/*` ou na verificação de assinaturas de webhooks para inferir bytes corretos de um segredo.
- **Defesa no Dark Safe:**
  - Buscas de Bot API Token utilizam hash SHA-256 de comprimento fixo e comparações de assinaturas/hashes empregam rotinas de tempo constante (`crypto.timingSafeEqual`).

### 12.7 Correlação de Metadados de Rede e Exposição de RPCs de Carteira
- **Vetor:** Varredura de portas no servidor produtivo buscando `monero-wallet-rpc` aberto ou análise de tráfego ligando o IP do servidor web às operações de liquidez XMR no `TrocadorService`.
- **Defesa no Dark Safe:**
  - `darksafe-monero-rpc` e `darksafe-tor` executam exclusivamente na bridge interna `darksafe-net` (zero portas publicadas no host), e o tráfego outbound sensível é tunelado via `socks-proxy-agent` sobre Tor SOCKS5.

### 12.8 Abuso do Modo Sandbox em Produção (`Environment Confusion`)
- **Vetor:** Tentativa de invocar `/api/charges/:id/simulate-pay` sobre uma cobrança real para gerar comissão sem pagamento Pix.
- **Defesa no Dark Safe:**
  - Dupla trava obrigatória: a rota exige papel `ADMIN` autenticado com 2FA, verifica que o Modo Sandbox está habilitado em `SystemConfig` **e** valida no banco que a cobrança alvo possui `isSandbox === true`. Qualquer violação retorna `403`/`409` e é registrada em `AuditLog`.

---

## 13. Checklist de Hardening de Produção e Governança Contínua

A entrega do **Dark Safe** em produção é acompanhada por um checklist rigoroso de endurecimento operacional e revisão contínua:

### 13.1 Hardening de Host, Reverse Proxy e Containers

- [x] Terminação **TLS 1.3** obrigatória no Reverse Proxy com redirecionamento forçado HTTP -> HTTPS e HSTS habilitado.
- [x] Cabeçalhos de segurança HTTP configurados (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`).
- [x] Firewall do host restringindo tráfego de entrada estritamente às portas públicas necessárias (ex.: `443/tcp`); zero exposição de banco de dados, `darksafe-tor` ou `darksafe-monero-rpc`.
- [x] Execução do container `darksafe-app` com privilégios mínimos (*non-root user*) e sistema de arquivos enxuto via multi-stage Docker build.
- [x] `HEALTHCHECK` ativo monitorando `/api/health` com política de reinício controlada (`restart: unless-stopped`).

### 13.2 Governança de Segredos, Acessos e Auditoria Contínua

- [x] `ENCRYPTION_MASTER_KEY` e `JWT_SECRET` gerados com entropia mínima de 256 bits via CSPRNG e armazenados fora do repositório e fora dos backups do banco.
- [x] Contas `ADMIN` obrigadas a operar com **2FA TOTP** ativo desde o primeiro acesso produtivo.
- [x] Rotação periódica de credenciais categorizadas em `PlatformCredential` (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`) com registro automático de `rotatedAt` e `AuditLog`.
- [x] Revisão periódica dos logs de auditoria (`AuditLog`) para eventos de alta sensibilidade (`LEDGER_MANUAL_ADJUSTMENT`, `CREDENTIAL_ROTATED`, `WITHDRAWAL_REJECTED`, `TREASURY_SWAP_MANUAL_RETRY`).
- [x] Verificação rotineira de reconciliação contábil garantindo que $\sum \text{LedgerEntry.amount} \equiv \text{balanceAfter}$ para 100% dos usuários.
- [x] Validação de pacotes de release via `pack-release.ps1` / `pack-release.sh` garantindo ausência total de arquivos `.env` ou dumps locais antes de qualquer deploy.

---

*Fim da Documentação de Segurança e Conformidade NDA — Dark Safe (DarkSafe). Consulte [README.md](../README.md) e [ARCHITECTURE.md](./ARCHITECTURE.md) para os demais módulos arquiteturais.*
---

## 14. Arquitetura de Segurança por Fluxo Crítico (Diagramas de Fronteira)

Para ilustrar de forma inequívoca como as fronteiras de confiança atuam em tempo de execução no **Dark Safe**, os dois diagramas de sequência abaixo detalham o fluxo de autenticação multifator na borda e o pipeline defensivo de ingestão de webhooks.

### 14.1 Fluxo Seguro de Autenticação (`bcryptjs` + JWT `jose` + 2FA TOTP + Edge Middleware)

```mermaid
sequenceDiagram
    autonumber
    participant USR as Usuário (ADMIN / USER)
    participant EDGE as Next.js Edge Middleware (jose)
    participant AUTH as /api/auth/login & /2fa/verify
    participant CRY as src/lib/crypto.ts (AES-256-GCM)
    participant DB as Prisma DB (User + AuditLog)

    USR->>AUTH: POST /api/auth/login { email, password }
    AUTH->>DB: Busca User por email normalizado
    AUTH->>AUTH: bcryptjs.compare(password, user.passwordHash)
    alt Senha Inválida
        AUTH->>DB: Registra AUTH_LOGIN_FAILED no AuditLog
        AUTH-->>USR: 401 Unauthorized (mensagem genérica anti-enumeração)
    else Senha Válida (2FA Habilitado)
        AUTH->>AUTH: Emite JWT pré-2FA (twoFactorVerified: false) via jose
        AUTH-->>USR: Set-Cookie HttpOnly/Secure + Redireciona para /2fa
        USR->>AUTH: POST /api/auth/2fa/verify { totpCode }
        AUTH->>CRY: Decifra user.twoFactorSecretEnc (valida authTag GCM)
        AUTH->>AUTH: Valida código RFC 6238 (janela controlada)
        AUTH->>AUTH: Emite JWT pleno (twoFactorVerified: true, role) via jose
        AUTH->>DB: Registra AUTH_LOGIN_SUCCESS no AuditLog
        AUTH-->>USR: 200 OK (Set-Cookie atualizado)
    end

    USR->>EDGE: GET /admin/treasury (com Cookie HttpOnly)
    EDGE->>EDGE: Verifica assinatura JWT via jose + role === 'ADMIN' + twoFactorVerified === true
    EDGE-->>USR: Permite acesso ao painel administrativo
```

### 14.2 Pipeline Defensivo de Ingestão de Webhooks (`/api/webhooks/*`)

```mermaid
sequenceDiagram
    autonumber
    participant EXT as Gateway Externo (pix2depix / depixapp / flipdepix)
    participant WH as Webhook Route Handler
    participant CRY as AES-256-GCM Vault
    participant ZOD as Zod Schema Validator
    participant DB as Prisma ACID Transaction

    EXT->>WH: POST /api/webhooks/{provider} (Raw Body + Signature Header)
    WH->>CRY: Decifra webhookSecret do provedor (valida authTag)
    WH->>WH: Computa HMAC sobre Raw Body + timingSafeEqual()
    alt Assinatura Inválida
        WH-->>EXT: 401 Unauthorized (sem tocar no banco de dados)
    else Assinatura Válida
        WH->>ZOD: Valida estrutura estrita, tipos e valores positivos
        alt Payload Inválido
            WH-->>EXT: 400 Bad Request
        else Payload Válido
            WH->>DB: BEGIN TRANSACTION
            DB->>DB: UPDATE Charge SET status='PAID' WHERE externalId=? AND status='PENDING'
            alt count === 0 (Replay / Já Processado)
                DB-->>WH: ROLLBACK / No-Op
                WH-->>EXT: 200 OK (ACK Idempotente — Zero Duplicação)
            else count === 1 (Primeira Confirmação)
                DB->>DB: Calcula comissão do Plan + Insere LedgerEntry (COMMISSION_CREDIT)
                DB->>DB: Enfileira TreasurySwap (QUEUED) + Grava AuditLog
                DB-->>WH: COMMIT
                WH-->>EXT: 200 OK
            end
        end
    end
```

### 14.3 Matriz de Verificação de Fronteiras de Confiança

| Fronteira de Confiança | Superfície Exposta | Validação Obrigatória | Comportamento em Falha |
| :--- | :--- | :--- | :--- |
| **Internet -> Reverse Proxy** | Porta `443/tcp` (HTTPS) | Handshake TLS 1.3 + cabeçalhos de segurança. | Bloqueio / redirecionamento forçado. |
| **Reverse Proxy -> Edge Middleware** | Rotas Web & `/api/*` | Assinatura JWT `jose`, expiração, `role` RBAC e flag `twoFactorVerified`. | Redirecionamento `/login` ou `401`/`403`. |
| **Bot Externo -> `/api/bot/*`** | Header `X-API-Key` | Hash SHA-256 + `timingSafeEqual` + verificação de conta ativa e escopo restrito. | `401 Unauthorized`. |
| **Gateway -> `/api/webhooks/*`** | Raw Body + Signature | HMAC com segredo decifrado do cofre + `Zod` + transição condicional ACID. | `401` (assinatura) / `400` (schema) / `200` no-op (replay). |
| **`darksafe-app` -> Cofre DB** | `SystemConfig` / `PlatformCredential` | Verificação de `authTag` (128 bits) AES-256-GCM com Master Key em memória. | Exceção *fail-closed* + alerta de integridade. |
| **`darksafe-app` -> `privacy-nodes`** | Bridge `darksafe-net` | Resolução DNS interna + `socks-proxy-agent` (`darksafe-tor`) + RPC auth. | Backoff exponencial + sinalização em `/api/health`. |

---
---

## 15. Gestão de Vulnerabilidades, DevSecOps e Runbooks de Rotação de Chaves

A segurança de um sistema financeiro em produção é um processo contínuo, não um evento pontual. Esta seção detalha as práticas de **DevSecOps**, higiene de releases e procedimentos formais de rotação criptográfica adotados no ciclo de vida do **Dark Safe**.

### 15.1 Segurança da Cadeia de Suprimentos (Supply-Chain & Dependências)

- **Lockfile Determinístico:** Todas as builds produtivas no `Dockerfile` instalam dependências com base no lockfile travado, impedindo resolução silenciosa de pacotes comprometidos ou versões incompatíveis.
- **Superfície Enxuta de Dependências Críticas:** A camada criptográfica (`src/lib/crypto.ts`) utiliza exclusivamente o módulo nativo `crypto` do Node.js (OpenSSL), evitando dependências de terceiros não auditadas para funções criptográficas vitais.
- **Cadência de Atualização Preventiva:** Monitoramento regular de avisos de segurança (CVEs) para o núcleo crítico da stack: `next` (Next.js 15), `react`, `prisma`, `jose`, `bcryptjs`, `zod`, `ws` e `socks-proxy-agent`.

### 15.2 Higiene de Releases (`pack-release.ps1` e `pack-release.sh`)

Para eliminar o risco clássico de vazamento acidental de arquivos `.env`, bancos SQLite de desenvolvimento ou chaves temporárias durante o empacotamento manual de versões:

| Controle de Higiene | Regra Aplicada pelos Scripts de Release |
| :--- | :--- |
| **Exclusão Estrita de Segredos** | Bloqueio automático de `.env`, `.env.local`, `.env.production`, chaves `.pem`/`.key` e arquivos de seed/wallet locais. |
| **Exclusão de Artefatos Mutáveis** | Remoção de bancos `.db`/`.db-wal`/`.db-shm`, diretórios `.next`, `node_modules`, logs e caches locais. |
| **Reprodutibilidade Multi-OS** | Paridade funcional entre `pack-release.ps1` (Windows) e `pack-release.sh` (Linux/macOS) assegurando pacotes idênticos. |

### 15.3 Runbook de Rotação de Credenciais e Master Key

#### A. Rotação Online de Credenciais Individuais (`PlatformCredential` / `SystemConfig`)
1. Gerar nova chave ou token no provedor externo (ex.: `pix2depix`, `depixapp`, `flipdepix` ou `monero-wallet-rpc`).
2. Autenticar no painel `ADMIN` com 2FA TOTP ativo e acessar o cofre `PlatformCredential`.
3. Atualizar a credencial na categoria correspondente (`GATEWAY`, `CARTEIRA`, `PRIVACIDADE`, `P2P`).
4. O módulo `src/lib/crypto.ts` gera automaticamente um novo `iv` de 96 bits via CSPRNG, produz novo ciphertext e nova `authTag` de 128 bits, atualiza `rotatedAt` e grava `CREDENTIAL_ROTATED` em `AuditLog`.
5. Validar funcionamento em produção/healthcheck e revogar a credencial antiga no provedor externo.

#### B. Rotação Controlada da Master Key (`ENCRYPTION_MASTER_KEY`)
1. Agendar janela curta de manutenção e pausar novos envios do `treasuryWorker` (`SIGTERM` ordenado).
2. Executar backup cifrado completo do banco de dados.
3. Executar rotina de re-envelope criptográfico em transação atômica: decifrar cada registro de `SystemConfig`, `PlatformCredential`, `User.twoFactorSecretEnc`, `User.apiTokenEnc` e `WithdrawalRequest.destinationInfoEnc` usando a `OLD_MASTER_KEY` (validando todas as `authTag` existentes) e re-cifrar com novos `iv`s exclusivos sob a `NEW_MASTER_KEY`.
4. Atualizar a variável de ambiente do runtime para `NEW_MASTER_KEY`, reiniciar o container `darksafe-app` e validar `GET /api/health` + decifragem de teste.
5. Arquivar com segurança ou destruir a `OLD_MASTER_KEY` conforme política de retenção de backups antigos.

### 15.4 Matriz de Atestado de Conformidade NDA deste Repositório

| Item Verificado | Status de Conformidade | Evidência |
| :--- | :---: | :--- |
| Ausência total de código-fonte proprietário | **Conforme (100%)** | Repositório composto exclusivamente por documentação arquitetural e de segurança em Markdown. |
| Ausência de chaves privadas, seeds, tokens ou segredos | **Conforme (100%)** | Todos os exemplos de payload e variáveis utilizam placeholders claramente marcados como sanitizados. |
| Ausência de dados financeiros reais ou PII | **Conforme (100%)** | Zero registros reais de usuários, transações Pix, saldos ou endereços de rede. |
| Fidelidade técnica à engenharia entregue | **Conforme (100%)** | Arquitetura, entidades, serviços, máquinas de estados e stack refletem com precisão o sistema entregue em produção. |

---
---

## 16. Classificação de Informação e Matriz de Verificação de Segurança Contínua

Para manter a disciplina de segurança após a entrega em produção, o **Dark Safe** classifica todos os ativos de informação em quatro níveis de sensibilidade e define uma bateria sistemática de verificações de segurança (*Security Verification Matrix*).

### 16.1 Política de Classificação de Dados do Dark Safe

| Nível de Classificação | Exemplos de Ativos na Plataforma | Armazenamento | Transporte | Logs & Auditoria |
| :--- | :--- | :--- | :--- | :--- |
| **Nível 1 — Público / Operacional Leve** | Status agregado em `/api/health`, páginas estáticas de login. | Sem dados sensíveis. | HTTPS (TLS 1.3). | Log padrão permitido. |
| **Nível 2 — Interno Operacional** | Metadados de `Plan`, estatísticas agregadas Recharts, IDs opacos de entidades. | Banco relacional protegido por RBAC. | HTTPS + JWT `jose`. | Referenciado por ID em `AuditLog`. |
| **Nível 3 — Confidencial Financeiro** | `Charge`, `LedgerEntry`, `TreasurySwap`, `WithdrawalRequest`, `AuditLog`. | Banco relacional com controle anti-IDOR e transações ACID. | HTTPS + JWT + 2FA TOTP. | Trilha completa em `AuditLog` sem expor dados de destino decifrados. |
| **Nível 4 — Restrito Criptográfico** | `ENCRYPTION_MASTER_KEY`, `JWT_SECRET`, `PlatformCredential` (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`), `SystemConfig` secretos, `twoFactorSecretEnc`, `apiTokenEnc`, `destinationInfoEnc`. | **AES-256-GCM** (`iv` + `authTag` exclusivos) ou exclusivamente em memória (Master Key). | Nunca exposto em respostas padrão (mascarado na UI); tráfego de tesouraria via Tor SOCKS5. | **Proibido** em qualquer log (`zero-secret policy`). |

### 16.2 Matriz de Verificação de Segurança e Escopo de Pentest (20 Controles)

A tabela abaixo resume os 20 cenários de teste de segurança que validam continuamente a robustez da plataforma antes de cada release relevante:

| ID | Categoria | Cenário de Teste de Segurança | Resultado Esperado (Pass Criteria) |
| :---: | :--- | :--- | :--- |
| **SEC-01** | Autenticação | Tentativa de login com e-mail inexistente vs senha errada | Resposta `401` genérica e uniforme (prevenção de enumeração de contas) + evento `AUTH_LOGIN_FAILED` no `AuditLog`. |
| **SEC-02** | Sessão JWT | Adulteração de payload ou cabeçalho `alg: none` no cookie JWT | Rejeição imediata no Edge Middleware (`jose`) com redirecionamento/401. |
| **SEC-03** | 2FA TOTP | Acesso a `/admin/*` com sessão pré-2FA (`twoFactorVerified: false`) | Bloqueio estrito no Edge Middleware mantendo usuário confinado ao desafio `/2fa`. |
| **SEC-04** | 2FA TOTP | Envio de código TOTP expirado fora da janela de tolerância | Rejeição com `401 Unauthorized` sem promover a sessão. |
| **SEC-05** | RBAC | Usuário `USER` invocando `GET /api/admin/credentials` ou `POST /api/admin/ledger/adjust` | Bloqueio em dupla camada (Middleware + Route Handler) com `403 Forbidden`. |
| **SEC-06** | Anti-IDOR | Operador A requisitando `GET /api/charges/{id_do_Operador_B}` | Retorno `403`/`404` sem vazar existência ou valores da cobrança alheia. |
| **SEC-07** | Webhooks | Envio de webhook `PAID` sem assinatura ou com HMAC adulterado em 1 byte | Rejeição imediata `401 Unauthorized` antes de abrir transação no banco. |
| **SEC-08** | Webhooks | Disparo de 10 requisições paralelas idênticas de webhook `PAID` válido | Exatamente 1 `COMMISSION_CREDIT` no `LedgerEntry` e 1 `TreasurySwap`; demais 9 retornam `200 OK` no-op. |
| **SEC-09** | Webhooks | Payload com `amountBrl` negativo, `NaN`, string ou campos extras injetados | Rejeição `400 Bad Request` na validação `Zod`. |
| **SEC-10** | Ledger | Disparo paralelo de 10 saques simultâneos para o saldo total do operador | Apenas 1 saque aprovado (`201`); demais 9 rejeitados (`422`); `balanceAfter >= 0` garantido. |
| **SEC-11** | Ledger | Tentativa de mutação ou deleção de registro histórico `LedgerEntry` via API | Nenhuma rota expõe `PUT`/`PATCH`/`DELETE` sobre `LedgerEntry`. |
| **SEC-12** | Cofre GCM | Alteração direta de 1 bit no ciphertext ou `iv` em `PlatformCredential` no banco | Decifragem falha imediatamente por `authTag` inválida (*fail-closed*). |
| **SEC-13** | Cofre GCM | Gravação repetida do mesmo valor secreto em `SystemConfig` | Gera `iv` CSPRNG distinto e ciphertext completamente diferente a cada gravação. |
| **SEC-14** | Bot API | Bot usando `X-API-Key` válido tentando chamar `POST /api/withdrawals` | Bloqueio com `401`/`403` (escopo mínimo restrito a `/api/bot/*`). |
| **SEC-15** | Bot API | Uso de API Token imediatamente após rotação pelo operador | Rejeição instantânea `401 Unauthorized` (hash anterior invalidado). |
| **SEC-16** | Sandbox | Chamada a `/api/charges/:id/simulate-pay` em cobrança produtiva (`isSandbox: false`) | Bloqueio estrito (`403`/`409`) e registro em `AuditLog`. |
| **SEC-17** | Auditoria | Inspeção de `AuditLog.metadata` e logs `stdout` após rotação de credencial | Zero ocorrência de segredo em texto plano, token JWT ou senha. |
| **SEC-18** | Rede Docker | Varredura de portas no host buscando `darksafe-tor` ou `darksafe-monero-rpc` | Zero portas RPC ou SOCKS expostas fora da bridge privada `darksafe-net`. |
| **SEC-19** | Privacidade | Inspeção de saída de tráfego do `TrocadorService` com profile `privacy-nodes` | Conexões roteadas estritamente pelo proxy `darksafe-tor` via `socks-proxy-agent`. |
| **SEC-20** | Release Hygiene | Auditoria do pacote gerado por `pack-release.ps1` / `pack-release.sh` | Zero arquivos `.env*`, bancos locais `.db*`, chaves ou artefatos de dev no pacote final. |

---

## 17. Glossário Técnico de Segurança e Criptografia Aplicada

- **AEAD (Authenticated Encryption with Associated Data):** Classe de algoritmos criptográficos (como **AES-256-GCM**) que garantem simultaneamente confidencialidade e integridade autenticada, rejeitando qualquer dado adulterado.
- **AuthTag (Tag de Autenticação GCM):** Assinatura criptográfica de 128 bits gerada pelo AES-256-GCM e armazenada junto ao ciphertext; valida que nem o texto cifrado nem o `iv` foram modificados.
- **CSPRNG (Cryptographically Secure Pseudo-Random Number Generator):** Gerador de entropia criptográfica (`crypto.randomBytes`) usado no Dark Safe para gerar IVs de 96 bits, segredos TOTP e Bot API Tokens de 256 bits.
- **Constant-Time Comparison (`timingSafeEqual`):** Comparação byte-a-byte cujo tempo de execução independe da posição da primeira diferença, eliminando ataques de canal lateral por temporização.
- **Edge Middleware (`jose`):** Camada de interceptação do Next.js 15 que valida JWTs antes da renderização ou execução de Route Handlers, reduzindo a superfície exposta.
- **Fail-Closed:** Postura de segurança em que qualquer erro crítico (como Master Key ausente ou `authTag` inválida) bloqueia a operação em vez de prosseguir em estado degradado ou inseguro.
- **Idempotência Transacional:** Propriedade que assegura que múltiplas entregas do mesmo evento (como webhooks Pix duplicados) produzam exatamente o mesmo estado final de uma única execução.
- **RBAC (Role-Based Access Control):** Controle de acesso baseado nos papéis `ADMIN` e `USER` (Operador), aplicado na borda e reforçado nas queries de domínio.
- **TOTP (RFC 6238):** Algoritmo de senha descartável baseada em tempo utilizado como segundo fator (2FA) sobre aplicativos autenticadores padrão.

---

*Fim da Documentação Completa de Segurança, Criptografia e Conformidade NDA — Dark Safe (DarkSafe).*
---

## Apêndice A — Catálogo Completo de Eventos da Trilha de Auditoria (`AuditLog`)

A tabela abaixo especifica os 30 eventos padronizados registrados de forma imutável (*append-only*) em `AuditLog`, garantindo rastreabilidade forense integral sem jamais persistir segredos em texto plano.

| # | Código do Evento (`action`) | Severidade | Ator Típico | Metadados Obrigatórios (Sanitizados) | Dados Estritamente Proibidos |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **01** | `AUTH_LOGIN_SUCCESS` | Info | `USER` / `ADMIN` | `userId`, `ipAddress`, `twoFactorUsed` | Senha, hash bcrypt, cookie JWT |
| **02** | `AUTH_LOGIN_FAILED` | Warning | Anônimo | `emailNormalized`, `ipAddress`, `reason` | Senha tentada |
| **03** | `AUTH_LOGOUT` | Info | `USER` / `ADMIN` | `userId`, `ipAddress` | Token JWT |
| **04** | `TWO_FACTOR_ENABLED` | High | `USER` / `ADMIN` | `userId`, `timestamp` | Segredo TOTP (`twoFactorSecret`) |
| **05** | `TWO_FACTOR_VERIFIED` | Info | `USER` / `ADMIN` | `userId`, `ipAddress` | Código TOTP utilizado |
| **06** | `TWO_FACTOR_FAILED` | Warning | `USER` / `ADMIN` | `userId`, `ipAddress` | Código TOTP tentado |
| **07** | `TWO_FACTOR_RESET` | Critical | `ADMIN` | `actorId`, `targetUserId`, `reason` | Novo segredo TOTP |
| **08** | `API_TOKEN_CREATED` | High | `USER` / `ADMIN` | `userId`, `tokenFingerprint` | Valor bruto do API Token |
| **09** | `API_TOKEN_ROTATED` | High | `USER` / `ADMIN` | `userId`, `rotatedBy` | Token antigo ou novo |
| **10** | `API_TOKEN_REVOKED` | High | `USER` / `ADMIN` | `userId`, `revokedBy` | Valor bruto do token |
| **11** | `CHARGE_CREATED` | Info | `USER` / Bot | `chargeId`, `gateway`, `amountBrl`, `isSandbox` | Chaves de API do gateway |
| **12** | `CHARGE_CONFIRMED_WEBHOOK` | High | Sistema | `chargeId`, `gateway`, `externalId`, `netAmount` | Segredo HMAC do webhook |
| **13** | `CHARGE_SIMULATED_SANDBOX` | Medium | `ADMIN` | `actorId`, `chargeId`, `amountBrl` | — |
| **14** | `GATEWAY_FAILOVER_TRIGGERED` | Warning | Sistema | `fromGateway`, `toGateway`, `errorCode` | Credenciais de gateway |
| **15** | `LEDGER_COMMISSION_CREDITED` | High | Sistema | `ledgerEntryId`, `userId`, `amount`, `balanceAfter` | — |
| **16** | `LEDGER_WITHDRAWAL_DEBITED` | High | Sistema | `ledgerEntryId`, `userId`, `amount`, `balanceAfter` | Dados de destino decifrados |
| **17** | `LEDGER_MANUAL_ADJUSTMENT` | Critical | `ADMIN` | `actorId`, `targetUserId`, `delta`, `balanceAfter`, `reason` | — |
| **18** | `TREASURY_SWAP_QUEUED` | Info | Sistema | `swapId`, `chargeId`, `stage` | Endereços sensíveis/chaves |
| **19** | `TREASURY_SWAP_STAGE_ADVANCED` | Medium | Sistema | `swapId`, `fromStage`, `toStage`, `providerRef` | Chaves privadas Liquid/Monero |
| **20** | `TREASURY_SWAP_FAILED` | High | Sistema | `swapId`, `stage`, `retryCount`, `sanitizedError` | Credenciais RPC / Tor |
| **21** | `TREASURY_SWAP_MANUAL_RETRY` | High | `ADMIN` | `actorId`, `swapId`, `stage`, `providerRef` | — |
| **22** | `WITHDRAWAL_REQUESTED` | Medium | `USER` | `withdrawalId`, `amount`, `channel` | `destinationInfo` em texto plano |
| **23** | `WITHDRAWAL_MOVED_TO_ESCROW` | High | `ADMIN` | `actorId`, `withdrawalId`, `channel`, `escrowReference` | `destinationInfo` em texto plano |
| **24** | `WITHDRAWAL_PAID` | High | `ADMIN` | `actorId`, `withdrawalId`, `channel`, `processedAt` | `destinationInfo` em texto plano |
| **25** | `WITHDRAWAL_REJECTED` | High | `ADMIN` | `actorId`, `withdrawalId`, `reason`, `refundEntryId` | `destinationInfo` em texto plano |
| **26** | `SYSTEM_CONFIG_UPDATED` | Critical | `ADMIN` | `actorId`, `configKey`, `isSecret` | Valor em texto plano quando `isSecret=true` |
| **27** | `SANDBOX_MODE_TOGGLED` | Critical | `ADMIN` | `actorId`, `previousValue`, `newValue` | — |
| **28** | `CREDENTIAL_CREATED` | Critical | `ADMIN` | `actorId`, `credentialId`, `category` | Payload do segredo |
| **29** | `CREDENTIAL_VIEWED` | Critical | `ADMIN` | `actorId`, `credentialId`, `category`, `ipAddress` | Payload do segredo |
| **30** | `CREDENTIAL_ROTATED` | Critical | `ADMIN` | `actorId`, `credentialId`, `category`, `rotatedAt` | Segredo antigo ou novo |

---

## Apêndice B — Matriz de Hardening de Containers Docker e Rede `darksafe-net`

| Container | Profile | Exposição de Portas no Host | Isolamento de Rede | Privilégios & Boas Práticas |
| :--- | :---: | :---: | :--- | :--- |
| **`darksafe-app`** | Padrão | Apenas porta interna encaminhada pelo Reverse Proxy TLS (ou loopback `127.0.0.1`) | Conectado à `darksafe-net` | Multi-stage build enxuto, usuário não-root, healthcheck nativo `/api/health`, variáveis críticas injetadas apenas em runtime. |
| **`darksafe-tor`** | `privacy-nodes` | **Nenhuma porta exposta no host** | Bridge privada `darksafe-net` + outbound Tor | Consumido exclusivamente via `socks-proxy-agent` pelo `darksafe-app` e pelo `darksafe-monero-rpc`. |
| **`darksafe-monero-rpc`** | `privacy-nodes` | **Nenhuma porta exposta no host** | Bridge privada `darksafe-net` (outbound via `darksafe-tor`) | Autenticação RPC obrigatória com credenciais gerenciadas no cofre AES-256-GCM; volume de carteira isolado. |

---

## Apêndice C — Procedimento de Preservação Forense e Análise Pós-Incidente

Caso um alerta de segurança ou anomalia financeira seja detectado em produção, a equipe executa a seguinte sequência padronizada de preservação forense:

1. **Preservação de Evidências sem Alteração de Estado:** Capturar snapshot somente-leitura do banco de dados e exportar os logs de container (`darksafe-app`, `darksafe-tor`, `darksafe-monero-rpc`) com timestamps UTC preservados.
2. **Correlação de Cadeia de Custódia Interna:** Reconstruir a linha do tempo cruzando `AuditLog` (`actorId`, `ipAddress`, `createdAt`) com os registros financeiros afetados (`Charge` -> `LedgerEntry` -> `TreasurySwap` -> `WithdrawalRequest`).
3. **Verificação de Integridade Criptográfica:** Executar varredura de validação de decifragem (`authTag` GCM) sobre todos os registros de `SystemConfig` e `PlatformCredential` para confirmar ausência de adulteração silenciosa.
4. **Reconciliação Contábil Completa:** Validar matematicamente todos os saldos de operadores (`SUM(LedgerEntry.amount) === latest.balanceAfter`) e confrontar totais com extratos dos gateways (`pix2depix`, `depixapp`, `flipdepix`).
5. **Relatório Post-Mortem e Endurecimento Preventivo:** Documentar causa raiz, janela de exposição, ações de contenção executadas e controles preventivos adicionados à matriz `SEC-01..SEC-20`.

---
---

## Apêndice D — Cabeçalhos de Segurança HTTP, Cookies e Árvore de Decisão do Edge Middleware

A primeira linha de defesa da camada web do **Dark Safe** combina políticas rigorosas de transporte no Reverse Proxy com o enforcement determinístico executado pelo **Next.js 15 Edge Middleware** (`middleware.ts`) sobre a biblioteca `jose`.

### D.1 Política de Cabeçalhos HTTP de Segurança (Reverse Proxy + Next.js)

| Cabeçalho HTTP | Política Aplicada | Ameaça Mitigada |
| :--- | :--- | :--- |
| **`Strict-Transport-Security`** | `max-age=63072000; includeSubDomains; preload` | Ataques de downgrade SSL/TLS (*SSL Stripping*) e interceptação MITM. |
| **`Content-Security-Policy`** | Restritiva (`default-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`) | Execução de scripts maliciosos injetados (XSS) e exfiltração de dados via DOM. |
| **`X-Frame-Options`** | `DENY` | Ataques de *Clickjacking* tentando induzir um `ADMIN` a aprovar saques P2P ou revelar credenciais. |
| **`X-Content-Type-Options`** | `nosniff` | Interpretação indevida de MIME types pelo navegador. |
| **`Referrer-Policy`** | `no-referrer` | Vazamento de IDs internos de rotas (ex.: `/admin/withdrawals/:id`) em cabeçalhos `Referer` externos. |
| **`Permissions-Policy`** | Desabilita APIs de navegador desnecessárias (`geolocation=()`, `microphone=()`, `camera=()`) | Redução da superfície de abuso em clientes comprometidos. |

### D.2 Atributos Obrigatórios do Cookie de Sessão JWT (`jose`)

| Atributo do Cookie | Valor em Produção | Garantia de Segurança |
| :--- | :---: | :--- |
| **`HttpOnly`** | `true` | Impede leitura do JWT via JavaScript (`document.cookie`), neutralizando roubo de sessão via XSS. |
| **`Secure`** | `true` | Garante transmissão exclusiva sobre conexões HTTPS (TLS 1.3). |
| **`SameSite`** | `Lax` (ou `Strict` em rotas críticas) | Proteção nativa contra ataques de falsificação de requisição entre sites (CSRF). |
| **`Path`** | `/` | Escopo controlado para toda a aplicação Next.js. |
| **`Max-Age` / `exp`** | Janela curta e explícita | Limita o impacto de uma sessão abandonada em estação de trabalho compartilhada. |

### D.3 Árvore de Decisão de Segurança do Edge Middleware (`middleware.ts`)

```mermaid
flowchart TD
    REQ["Requisição HTTP Recebida"] --> PUB{"Rota Pública?\n(/login, /api/health,\n/api/webhooks/*, /api/bot/*)"}
    PUB -->|"Sim — /api/webhooks/*"| WH["Encaminha para Handler\n(Exige Assinatura HMAC + Zod)"]
    PUB -->|"Sim — /api/bot/*"| BOT["Encaminha para Handler\n(Exige X-API-Key SHA-256)"]
    PUB -->|"Sim — /login ou /api/health"| ALLOW_PUB["Permite Acesso"]
    PUB -->|"Não (Rota Protegida)"| COOKIE{"Cookie JWT\nPresente?"}
    COOKIE -->|"Não"| DENY_401["Redireciona /login\nou 401 Unauthorized"]
    COOKIE -->|"Sim"| VERIFY{"jose.jwtVerify()\nAssinatura + exp OK?"}
    VERIFY -->|"Falha"| DENY_401
    VERIFY -->|"Válido"| TFA{"2FA Habilitado e\ntwoFactorVerified == false?"}
    TFA -->|"Sim"| ONLY_TFA{"Destino é\n/2fa ou /api/auth/2fa/*?"}
    ONLY_TFA -->|"Sim"| ALLOW_TFA["Permite Desafio 2FA"]
    ONLY_TFA -->|"Não"| REDIR_TFA["Bloqueia / Redireciona /2fa"]
    TFA -->|"Não (2FA OK)"| ADMIN_ROUTE{"Prefixo /admin\nou /api/admin/*?"}
    ADMIN_ROUTE -->|"Sim"| IS_ADMIN{"role === 'ADMIN'?"}
    IS_ADMIN -->|"Não"| DENY_403["403 Forbidden\n(RBAC Enforced)"]
    IS_ADMIN -->|"Sim"| ALLOW_ADMIN["Permite Acesso ADMIN"]
    ADMIN_ROUTE -->|"Não"| ALLOW_USER["Permite Acesso USER\n(Anti-IDOR no Handler)"]
```

### D.4 Proteções Adicionais Contra Abuso de Autenticação e Enumeração

- **Respostas Uniformes de Falha:** Endpoints de login nunca distinguem se o e-mail existe ou se apenas a senha está incorreta, retornando sempre a mesma mensagem genérica e código `401 Unauthorized`.
- **Limitação de Taxa (*Rate Limiting*):** Aplicada em borda/reverse proxy sobre `/api/auth/login`, `/api/auth/2fa/verify` e `/api/bot/*` para neutralizar tentativas automatizadas de força bruta e *credential stuffing*.
- **Invalidação Limpa no Logout:** O endpoint `/api/auth/logout` sobrescreve imediatamente o cookie com `Max-Age=0` e registra o evento no `AuditLog`.

---
---

## Apêndice E — Checklist de Revisão de Código Seguro (Secure Code Review — Fintech)

Este checklist sintetiza os 40 pontos de verificação técnica aplicados continuamente durante o desenvolvimento e a manutenção evolutiva do **Dark Safe**, organizados por domínio de segurança.

### E.1 Criptografia e Cofre AES-256-GCM (`src/lib/crypto.ts`)
1. Confirmar uso exclusivo de `aes-256-gcm` do módulo nativo `crypto` do Node.js (zero implementações criptográficas caseiras).
2. Verificar geração de novo `iv` de 96 bits via `crypto.randomBytes(12)` a cada operação de escrita ou rotação.
3. Confirmar persistência e validação obrigatória da `authTag` de 128 bits em toda decifragem.
4. Garantir comportamento *fail-closed* caso a `authTag` falhe ou a `ENCRYPTION_MASTER_KEY` esteja ausente/malformada.
5. Verificar que a Master Key nunca é gravada em banco, arquivo de log, resposta HTTP ou código-fonte.
6. Confirmar que `SystemConfig` (chaves sensíveis), `PlatformCredential`, `twoFactorSecretEnc`, `apiTokenEnc` e `destinationInfoEnc` nunca persistem valores em texto plano.
7. Validar que a rotação online de credenciais em `PlatformCredential` atualiza `rotatedAt` e gera novo `iv`.

### E.2 Autenticação, Sessão JWT (`jose`) e 2FA TOTP
8. Confirmar hashing de senhas exclusivamente com `bcryptjs` utilizando salt único e fator de custo adequado.
9. Validar que `jose.jwtVerify()` restringe explicitamente o algoritmo esperado (prevenção de `alg: none` e *algorithm confusion*).
10. Verificar atributos obrigatórios do cookie de sessão em produção: `HttpOnly`, `Secure`, `SameSite=Lax`, expiração explícita.
11. Confirmar mensagens genéricas e uniformes de erro em `/api/auth/login` (prevenção de enumeração de e-mails).
12. Verificar que sessões com `twoFactorEnabled: true` e `twoFactorVerified: false` são bloqueadas em todas as rotas fora de `/2fa` e `/api/auth/2fa/*`.
13. Confirmar que o segredo TOTP só é ativado após validação de um código válido gerado pelo aplicativo autenticador do usuário.
14. Validar janela restrita de tolerância temporal (RFC 6238) na verificação TOTP.

### E.3 Controle de Acesso (RBAC) e Prevenção de IDOR
15. Confirmar enforcement de `role === 'ADMIN'` no Edge Middleware (`middleware.ts`) para todos os prefixos `/admin/*` e `/api/admin/*`.
16. Revalidar `role === 'ADMIN'` defensivamente dentro de cada Route Handler administrativo (defesa em profundidade).
17. Verificar filtro obrigatório por `session.userId` em todas as consultas e ações de operadores (`USER`) sobre `Charge`, `LedgerEntry` e `WithdrawalRequest`.
18. Garantir que rotas de bot (`/api/bot/*`) nunca autorizem saques, leitura de cofre, alteração de `Plan` ou acesso administrativo.
19. Validar comparação em tempo constante (`timingSafeEqual`) na verificação de `apiTokenHash` e assinaturas de webhooks.
20. Confirmar revogação imediata do `apiTokenHash` anterior ao rotacionar o API Token do operador.

### E.4 Segurança de Webhooks e Validação Estrita (`Zod`)
21. Verificar que todos os endpoints `/api/webhooks/*` (`pix2depix`, `depixapp`, `flipdepix`) validam a assinatura criptográfica sobre o *raw body* antes de processar lógica de negócio.
22. Confirmar que o segredo de assinatura de cada gateway é carregado dinamicamente do cofre AES-256-GCM.
23. Validar 100% dos payloads de entrada (REST, Webhooks, Bot API e formulários) com schemas `Zod` estritos.
24. Rejeitar explicitamente valores monetários negativos, zero, `NaN`, `Infinity` ou strings malformadas.
25. Garantir proteção contra *Mass Assignment* mapeando apenas campos permitidos nas chamadas Prisma `create`/`update`.
26. Confirmar transição condicional atômica (`where: { externalId, status: 'PENDING' }`) impedindo duplicação por replay de webhook.

### E.5 Integridade Contábil do Ledger e Tesouraria
27. Confirmar que `LedgerEntry` é estritamente *append-only* na aplicação (nenhuma rota executa `UPDATE` ou `DELETE`).
28. Validar que todo `WITHDRAWAL_DEBIT` ocorre dentro de transação ACID verificando `balanceAfter >= 0`.
29. Confirmar que toda rejeição de `WithdrawalRequest` (`REJECTED`) emite lançamento compensatório atômico no ledger.
30. Verificar que `MANUAL_ADJUSTMENT` exige papel `ADMIN`, justificativa obrigatória e gravação simultânea em `AuditLog`.
31. Garantir que nenhuma chamada HTTP externa (gateway, SideSwap, Trocador, Monero RPC) é executada com transação de banco aberta.
32. Validar persistência prévia do `providerRef` em `TreasurySwap` antes de qualquer envio irreversível de fundos na Liquid Network.
33. Confirmar bloqueio absoluto de ações reais do `treasuryWorker` sobre registros marcados com `isSandbox: true`.
34. Validar que `/api/charges/:id/simulate-pay` exige simultaneamente `ADMIN` + Modo Sandbox ativo + cobrança com `isSandbox: true`.

### E.6 Rede Isolada, Privacidade, Logs e Releases
35. Confirmar que `darksafe-tor` e `darksafe-monero-rpc` (profile `privacy-nodes`) não publicam nenhuma porta na interface externa do host.
36. Verificar que chamadas sensíveis do `TrocadorService` utilizam `socks-proxy-agent` apontando exclusivamente para `darksafe-tor` na bridge `darksafe-net`.
37. Auditar que nenhum log de aplicação (`stdout`/`stderr`) ou campo `AuditLog.metadata` serializa segredos decifrados, senhas ou JWTs.
38. Confirmar respostas de erro HTTP padronizadas sem stack traces ou nomes de colunas SQL expostos ao cliente.
39. Verificar execução do container `darksafe-app` com privilégios mínimos e `HEALTHCHECK` ativo em `/api/health`.
40. Validar execução dos scripts `pack-release.ps1` / `pack-release.sh` garantindo exclusão de `.env*`, bancos locais e chaves temporárias.

---

## Apêndice F — Matriz de Responsabilidades Compartilhadas de Segurança

| Camada de Segurança | Responsabilidade Entregue na Engenharia do Dark Safe | Responsabilidade Operacional do Ambiente Produtivo |
| :--- | :--- | :--- |
| **Aplicação & Criptografia** | Cofre AES-256-GCM (`src/lib/crypto.ts`), JWT `jose`, `bcryptjs`, 2FA TOTP, RBAC, Zod, Ledger ACID, FSM idempotente e `AuditLog`. | Geração de `ENCRYPTION_MASTER_KEY` e `JWT_SECRET` com entropia forte e custódia segura fora do repositório. |
| **Transporte & Perímetro** | Cookies `Secure`/`HttpOnly`, rotas segregadas no Edge Middleware e cabeçalhos de segurança. | Terminação TLS 1.3 no Reverse Proxy, renovação de certificados, firewall de host e rate limiting de borda. |
| **Containers & Privacidade** | `Dockerfile` multi-stage, bridge `darksafe-net`, profile `privacy-nodes` (`darksafe-tor`, `darksafe-monero-rpc`) e `/api/health`. | Atualização do SO hospedeiro, Docker Engine, monitoramento de disco/memória e política de backups cifrados. |
| **Governança & Acesso** | Trilha `AuditLog`, rotação online de `PlatformCredential` e isolamento do Modo Sandbox. | Revisão periódica de logs, rotação regular de credenciais de gateways/P2P e gestão de acessos `ADMIN`. |

---

*Fim da Documentação Completa de Segurança, Criptografia e Conformidade NDA — Dark Safe (DarkSafe).*
---

## Apêndice G — Walkthroughs Detalhados de Segurança e Defesa em Profundidade

Para demonstrar como os controles de segurança do **Dark Safe** operam de forma coordenada em situações reais de ameaça, os seis walkthroughs abaixo rastreiam camada por camada a resposta do sistema diante de ataques concretos.

---

### Walkthrough 1 — Tentativa de Falsificação de Webhook Pix (`pix2depix` / `depixapp` / `flipdepix`)

- **Cenário de Ataque:** Um agente externo descobre a URL `/api/webhooks/pix2depix` e envia um `POST` forjado contendo o `externalId` de uma cobrança real `PENDING`, tentando acionar `COMMISSION_CREDIT` sem realizar o Pix.
- **Cadeia de Defesa Executada:**
  1. **Reverse Proxy (TLS 1.3):** Aceita a conexão HTTPS e encaminha o *raw body* intacto ao container `darksafe-app`.
  2. **Edge Middleware (`middleware.ts`):** Permite passagem para o prefixo `/api/webhooks/*` (autenticação delegada ao verificador criptográfico do gateway).
  3. **Cofre Criptográfico (`src/lib/crypto.ts`):** O Route Handler recupera o segredo do gateway em `PlatformCredential (GATEWAY)` e decifra via AES-256-GCM verificando a `authTag` de 128 bits.
  4. **Verificação HMAC em Tempo Constante:** Computa a assinatura esperada sobre o *raw body* e compara com o cabeçalho enviado usando `crypto.timingSafeEqual()`.
  5. **Bloqueio Imediato:** A assinatura diverge; o handler retorna `401 Unauthorized` **sem abrir transação Prisma**, sem alterar `Charge`, sem creditar `LedgerEntry` e sem criar `TreasurySwap`.

---

### Walkthrough 2 — Ataque de Replay Concorrente em Webhook Legítimo

- **Cenário de Ataque / Falha:** Um webhook legítimo e validamente assinado é entregue 5 vezes em paralelo dentro de uma janela de 10 milissegundos.
- **Cadeia de Defesa Executada:**
  1. Todas as 5 requisições passam pela verificação HMAC e pela validação estrita de schema `Zod`.
  2. As 5 requisições iniciam transações ACID no Prisma tentando executar a transição condicional `UPDATE Charge SET status = 'PAID' WHERE externalId = ? AND status = 'PENDING'`.
  3. O motor de banco serializa a escrita na linha da `Charge`: exatamente **1 requisição** obtém `count === 1`, credita `COMMISSION_CREDIT` no `LedgerEntry`, cria 1 `TreasurySwap` e grava `AuditLog`.
  4. As outras **4 requisições** recebem `count === 0`, realizam rollback/no-op limpo e devolvem `200 OK` idempotente ao gateway.
  5. **Resultado:** Zero duplicação de comissão e zero duplicação de swap na tesouraria.

---

### Walkthrough 3 — Tentativa de Escalação de Privilégio e IDOR por Operador (`USER`)

- **Cenário de Ataque:** Um operador autenticado (`role: 'USER'`, 2FA verificado) tenta: (a) acessar `GET /api/admin/credentials` para listar segredos do cofre; e (b) acessar `GET /api/charges/{chargeId_de_outro_operador}`.
- **Cadeia de Defesa Executada:**
  1. **Caso (a) — Edge Middleware (`middleware.ts`):** `jose.jwtVerify()` valida a assinatura do cookie `HttpOnly`, identifica `role === 'USER'` em rota `/api/admin/*` e bloqueia imediatamente na borda com `403 Forbidden`.
  2. **Caso (a) — Defesa em Profundidade:** Mesmo que a chamada atingisse o Route Handler diretamente, a checagem defensiva interna de papel `ADMIN` repetiria o bloqueio `403`.
  3. **Caso (b) — Anti-IDOR no Domínio:** O handler `/api/charges/:id` compõe a query Prisma obrigatoriamente com `where: { id, userId: session.userId }`. Como o registro pertence a outro operador, a consulta retorna nulo e a API responde `404 Not Found` sem vazar sequer a existência da cobrança alheia.

---

### Walkthrough 4 — Tentativa de Double-Withdrawal via Requisições Paralelas

- **Cenário de Ataque:** Um operador com saldo de R\$ 1.000,00 dispara simultaneamente 4 chamadas `POST /api/withdrawals` de R\$ 1.000,00 cada.
- **Cadeia de Defesa Executada:**
  1. Todas as 4 requisições passam por JWT `jose` + validação `Zod` (`amount >= Plan.minWithdrawal`).
  2. Cada requisição entra em transação ACID do Prisma lendo o último `LedgerEntry.balanceAfter` do usuário.
  3. A primeira transação valida `1000.00 - 1000.00 >= 0`, insere `WITHDRAWAL_DEBIT (-1000.00, balanceAfter: 0.00)`, cifra `destinationInfoEnc` em AES-256-GCM e cria `WithdrawalRequest (PENDING)`.
  4. As 3 transações concorrentes subsequentes leem `balanceAfter === 0.00`, falham na invariante `balanceAfter >= 0` e são rejeitadas com `422 Unprocessable Entity`.
  5. **Resultado:** Integridade contábil 100% preservada.

---

### Walkthrough 5 — Vazamento Hipotético de Backup SQLite/PostgreSQL

- **Cenário de Ataque:** Um invasor obtém acesso indevido a um arquivo de backup do banco de dados contendo todas as tabelas do **Dark Safe**.
- **Cadeia de Defesa Executada:**
  1. **Senhas (`User.passwordHash`):** Protegidas por `bcryptjs` com salt exclusivo por usuário e alto custo computacional.
  2. **Segredos TOTP (`twoFactorSecretEnc`), Tokens de Bot (`apiTokenEnc`), Chaves de Gateways/RPCs (`SystemConfig`, `PlatformCredential`) e Destinos de Saque (`destinationInfoEnc`):** Todos cifrados individualmente com **AES-256-GCM** utilizando `iv` CSPRNG exclusivo de 96 bits e `authTag` de 128 bits.
  3. **Segregação da Master Key:** A `ENCRYPTION_MASTER_KEY` nunca é persistida no banco nem nos arquivos de backup; sem ela, nenhum ciphertext pode ser decifrado nem forjado.
  4. **Validação de Integridade:** Qualquer tentativa de substituir registros no banco falha imediatamente na checagem de `authTag` (*fail-closed*).

---

### Walkthrough 6 — Tentativa de Abuso de Bot API Token Comprometido

- **Cenário de Ataque:** O servidor externo onde roda o bot de Telegram de um operador é comprometido e o invasor extrai o `X-API-Key`.
- **Cadeia de Defesa Executada:**
  1. **Contenção de Escopo (Menor Privilégio):** O invasor tenta chamar `POST /api/withdrawals`, `GET /api/admin/config` ou `GET /api/ledger` usando o `X-API-Key`; todas as rotas rejeitam a requisição (`401`/`403`) porque o Bot API Token só é aceito em `/api/bot/charges*`.
  2. **Zero Impacto em Outros Operadores:** O token resolve exclusivamente para o `userId` proprietário via `apiTokenHash` (SHA-256).
  3. **Revogação Instantânea:** O operador (ou um `ADMIN`) acessa o painel web autenticado com 2FA e executa `POST /api/user/api-token/rotate`.
  4. **Invalidação Imediata:** O `apiTokenHash` anterior é substituído atomicamente no banco, o evento `API_TOKEN_ROTATED` é gravado no `AuditLog` e todas as chamadas subsequentes do token vazado passam a receber `401 Unauthorized`.

---

### Resumo de Postura de Segurança Entregue

| Pilares de Segurança | Status | Referência no Documento |
| :--- | :---: | :--- |
| **Modelagem STRIDE (6 categorias)** | Completo | Seção 3 |
| **Cofre AEAD AES-256-GCM (`iv` + `authTag`)** | Completo | Seções 4 e 11 |
| **Edge JWT (`jose`) + `bcryptjs` + 2FA TOTP + RBAC** | Completo | Seções 5, 14 e Apêndice D |
| **Proteção de Webhooks (HMAC + Zod + Idempotência)** | Completo | Seções 6 e 14 |
| **Isolamento Docker `darksafe-net` + Tor SOCKS5** | Completo | Seção 7 e Apêndice B |
| **Trilha `AuditLog` (30 eventos, Zero-Secret)** | Completo | Seção 8 e Apêndice A |
| **Playbook de Incidentes & 40 Controles de Code Review** | Completo | Seção 9 e Apêndice E |

---

*Fim da Documentação Completa de Segurança, Criptografia e Conformidade NDA — Dark Safe (DarkSafe).*
---

## Apêndice H — Especificação de Segurança, Acesso e Retenção por Entidade Prisma

Abaixo está o mapeamento exato de segurança, criptografia em repouso, controle de acesso RBAC e política de retenção aplicado individualmente a cada uma das nove entidades persistidas pelo **Dark Safe**.

### H.1 `User`
- **Classificação:** Confidencial / Restrito Criptográfico (campos de credencial).
- **Criptografia em Repouso:** `passwordHash` (`bcryptjs`), `twoFactorSecretEnc` (`AES-256-GCM`), `apiTokenEnc` (`AES-256-GCM`), `apiTokenHash` (`SHA-256`).
- **Controle de Acesso:** `USER` lê apenas o próprio perfil sanitizado; `ADMIN` gerencia contas, planos e resets controlados de 2FA.
- **Proteção de Saída:** Hashes e segredos cifrados nunca são serializados em respostas de `/api/auth/me` ou listagens administrativas.
- **Retenção:** Contas desativadas são preservadas (soft-disable) para manter a integridade referencial do `LedgerEntry` e do `AuditLog`.

### H.2 `Plan`
- **Classificação:** Interno Operacional.
- **Criptografia em Repouso:** Não contém segredos criptográficos; integridade protegida por RBAC e validação `Zod`.
- **Controle de Acesso:** Leitura pública interna para operadores vinculados; criação e edição estritamente exclusivas de `ADMIN`.
- **Auditoria:** Toda alteração de `commissionRate`, `fixedFee` ou `minWithdrawal` gera registro em `AuditLog`.
- **Retenção:** Planos inativos são mantidos para rastreabilidade comercial histórica.

### H.3 `Charge`
- **Classificação:** Confidencial Financeiro.
- **Criptografia em Repouso:** Protegida por isolamento de volume/banco e segregação estrita da flag `isSandbox`.
- **Controle de Acesso:** `USER` e Bot API acessam estritamente cobranças onde `userId === actor.userId` (anti-IDOR); `ADMIN` possui visão global.
- **Integridade de Mutação:** Transição `PENDING -> PAID` permitida apenas via webhook com assinatura HMAC válida ou simulação Sandbox autorizada.
- **Retenção:** Retenção contábil integral para reconciliação com extratos de `pix2depix`, `depixapp` e `flipdepix`.

### H.4 `LedgerEntry`
- **Classificação:** Confidencial Financeiro (Fonte Única de Verdade Contábil).
- **Criptografia em Repouso:** Integridade garantida por transações ACID, modelo estritamente *append-only* e encadeamento `balanceAfter`.
- **Controle de Acesso:** Somente leitura para `USER` (próprio extrato) e `ADMIN` (extrato global); inserção exclusiva por serviços de domínio (`COMMISSION_CREDIT`, `WITHDRAWAL_DEBIT`, `MANUAL_ADJUSTMENT`).
- **Imutabilidade:** Nenhuma rota HTTP ou rotina de serviço executa `UPDATE` ou `DELETE` sobre registros históricos.
- **Retenção:** Permanente para auditoria contábil e reconciliação matemática contínua.

### H.5 `TreasurySwap`
- **Classificação:** Confidencial Financeiro / Operacional de Tesouraria.
- **Criptografia em Repouso:** Armazena apenas estado da FSM (`DEPIX_TO_LBTC`, `LBTC_TO_XMR`, `XMR_TO_LIQUIDITY`), valores e `providerRef` — nunca chaves privadas de carteira.
- **Controle de Acesso:** Estritamente exclusivo de `ADMIN` (painel de tesouraria) e do processo interno `treasuryWorker`.
- **Privacidade de Tráfego:** Operações externas associadas trafegam via `socks-proxy-agent` através do container `darksafe-tor` na rede `darksafe-net`.
- **Retenção:** Preservado para reconciliação de liquidez e análise de *slippage* histórico.

### H.6 `WithdrawalRequest`
- **Classificação:** Confidencial Financeiro / Restrito (`destinationInfoEnc`).
- **Criptografia em Repouso:** Dados sensíveis de destino cifrados em `destinationInfoEnc` via **AES-256-GCM** (`iv` + `authTag` exclusivos).
- **Controle de Acesso:** `USER` cria e consulta próprias solicitações; apenas `ADMIN` transita `IN_P2P_ESCROW`, `PAID` e `REJECTED` (`ROBOSATS`, `RETOSWAP`, `OTC_MANUAL`).
- **Salvaguarda Contábil:** Transições para `REJECTED` disparam estorno atômico no `LedgerEntry`.
- **Retenção:** Mantido integralmente com `escrowReference` e `processedAt` para governança P2P.

### H.7 `SystemConfig`
- **Classificação:** Restrito Criptográfico (quando `isSecret: true`).
- **Criptografia em Repouso:** **AES-256-GCM** com `iv` de 96 bits e `authTag` de 128 bits exclusivos por chave configurada.
- **Controle de Acesso:** Exclusivo de `ADMIN` (com 2FA ativo); valores sensíveis retornam mascarados na UI por padrão.
- **Integridade:** Falha de `authTag` aborta leitura em modo *fail-closed*.
- **Retenção:** Estado atual versionado logicamente por eventos `SYSTEM_CONFIG_UPDATED` no `AuditLog`.

### H.8 `PlatformCredential`
- **Classificação:** Restrito Criptográfico (`CARTEIRA`, `GATEWAY`, `PRIVACIDADE`, `P2P`).
- **Criptografia em Repouso:** **AES-256-GCM** integral com rotação obrigatória de `iv` e atualização de `rotatedAt`.
- **Controle de Acesso:** Estritamente `ADMIN` com 2FA; tanto visualização explícita (`CREDENTIAL_VIEWED`) quanto rotação (`CREDENTIAL_ROTATED`) são registradas no `AuditLog`.
- **Política Zero-Secret:** O payload decifrado nunca é gravado em logs nem exposto em respostas de erro.
- **Retenção:** Credenciais revogadas são sobrescritas/rotacionadas mantendo apenas o histórico sanitizado no `AuditLog`.

### H.9 `AuditLog`
- **Classificação:** Confidencial Forense (Imutável).
- **Criptografia em Repouso:** Trilha *append-only* estruturada; integridade reforçada por ausência total de rotas de edição ou exclusão.
- **Controle de Acesso:** Consulta paginada exclusiva de `ADMIN`; escrita interna executada pelos serviços de domínio.
- **Sanitização:** Filtros automáticos impedem gravação de segredos, senhas, códigos TOTP ou tokens JWT em `metadata`.
- **Retenção:** Retenção de longo prazo alinhada à governança de compliance interno e investigação pós-incidente.

---

*Fim da Documentação Completa de Segurança, Criptografia e Conformidade NDA — Dark Safe (DarkSafe).*
---

## Apêndice I — Ciclo de Manutenção Preventiva de Segurança e Auditoria Periódica

A entrega do **Dark Safe** em produção inclui uma cadência clara de manutenção preventiva de segurança, projetada para manter a plataforma resiliente à medida que dependências, ameaças e volumes operacionais evoluem.

### I.1 Cadência Recomendada de Revisão de Segurança

| Periodicidade | Atividade Preventiva | Escopo Técnico |
| :--- | :--- | :--- |
| **Diária (Automatizada)** | Monitoramento de `GET /api/health` e verificação de falhas em `TreasurySwap` / `AuditLog`. | Saúde do banco, `treasuryWorker`, `darksafe-tor`, `darksafe-monero-rpc` e tentativas anômalas `AUTH_LOGIN_FAILED`. |
| **Semanal** | Reconciliação contábil completa do `LedgerEntry` e revisão de eventos críticos no `AuditLog`. | Validação $\sum \text{amount} \equiv \text{balanceAfter}$ e conferência de `LEDGER_MANUAL_ADJUSTMENT` e `WITHDRAWAL_REJECTED`. |
| **Quinzenal / Mensal** | Revisão de avisos de segurança (CVEs) e atualização controlada de dependências críticas. | `next`, `react`, `prisma`, `jose`, `bcryptjs`, `zod`, `ws`, `socks-proxy-agent` e imagens base Docker. |
| **Trimestral** | Rotação preventiva de credenciais no cofre `PlatformCredential` e revisão de contas `ADMIN`/`USER`. | Categorias `GATEWAY`, `CARTEIRA`, `PRIVACIDADE` e `P2P`, verificação de 2FA ativo e revogação de contas inativas. |
| **Por Release** | Execução dos 20 controles da Matriz `SEC-01..SEC-20` em Modo Sandbox + validação dos pacotes `pack-release`. | Garantia de zero regressão em RBAC, webhooks, AES-256-GCM e higiene de empacotamento. |

### I.2 Declaração de Encerramento e Conformidade NDA

Este documento atesta que a arquitetura de segurança do **Dark Safe** foi concebida, implementada e entregue em produção seguindo práticas sólidas de criptografia autenticada (**AES-256-GCM**), controle de acesso em profundidade (**JWT `jose` + `bcryptjs` + 2FA TOTP + RBAC**), integridade contábil (**Double-Entry Ledger**), isolamento de privacidade em rede (**`darksafe-net` + Tor SOCKS5**) e auditabilidade forense (**`AuditLog`**), com toda a documentação de portfólio estritamente sanitizada sob **Freelance NDA**.

---

*Fim da Documentação Completa de Segurança, Criptografia e Conformidade NDA — Dark Safe (DarkSafe).*
---

## Apêndice J — Referências Normativas e Padrões Técnicos Adotados

A engenharia de segurança aplicada ao **Dark Safe** baseia-se em normas abertas amplamente auditadas pela indústria de segurança da informação e engenharia fintech:

### J.1 Padrões Criptográficos e de Autenticação

- **NIST SP 800-38D (AES-GCM):** Base normativa da implementação de cifragem autenticada **AES-256-GCM** em `src/lib/crypto.ts`, definindo o uso de vetor de inicialização (`iv`) exclusivo de 96 bits via CSPRNG e tag de autenticação (`authTag`) de 128 bits.
- **RFC 6238 (TOTP — Time-Based One-Time Password):** Padrão adotado para o segundo fator de autenticação (**2FA TOTP**) compatível com aplicativos autenticadores de mercado, com segredos cifrados em repouso.
- **RFC 7519 / RFC 7515 (JWT / JWS via `jose`):** Padrão de assinatura e verificação de tokens de sessão compatível com o Edge Runtime do Next.js 15 (`middleware.ts`), com validação explícita de algoritmo e expiração.
- **OpenBSD Blowfish / `bcryptjs`:** Função adaptativa de derivação de chave com *salt* exclusivo por conta para proteção de senhas contra ataques offline.
- **FIPS 180-4 (SHA-256):** Utilizado para indexação segura (`apiTokenHash`) e validação em tempo constante (`crypto.timingSafeEqual`) dos API Tokens de bots externos.

### J.2 Frameworks de Segurança de Aplicações e Modelagem de Ameaças

- **OWASP ASVS (Application Security Verification Standard — Nível 2):** Referência de controles de autenticação, gestão de sessão, controle de acesso RBAC, validação `Zod`, criptografia em repouso e auditoria imutável (`AuditLog`).
- **OWASP API Security Top 10:** Endereçamento sistemático de BOLA/IDOR (filtros obrigatórios por `userId`), Broken Function Level Authorization (dupla camada RBAC), Mass Assignment (`Zod` estrito) e Unrestricted Resource Consumption.
- **STRIDE Threat Modeling:** Metodologia aplicada sobre todos os fluxos financeiros críticos (cobranças Pix, webhooks multi-gateway, ledger de partidas dobradas, tesouraria multi-etapa e saques P2P).
- **Zero-Trust Network Segmentation (Docker):** Confinamento dos nós de privacidade (`darksafe-tor` e `darksafe-monero-rpc`) na bridge isolada `darksafe-net` sem exposição de portas ao host público.

---

*Fim da Documentação Completa de Segurança, Criptografia e Conformidade NDA — Dark Safe (DarkSafe).*
