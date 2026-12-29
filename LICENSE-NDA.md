# Aviso de Confidencialidade, Propriedade Intelectual e Acordo de Sigilo (NDA)

> **International Recruiters & Technical Reviewers (EN Summary):**
> This repository contains **documentation-only architectural, security, and engineering specifications** for **Dark Safe (DarkSafe)**, a production Fintech & Digital Treasury platform delivered under a **Freelance Software Engineering Contract protected by a Non-Disclosure Agreement (NDA)**. No proprietary source code, private keys, wallet seeds, gateway tokens, RPC credentials, database dumps, or real financial records are included or exposed here.

---

## 1. Natureza deste Repositório

Este repositório tem finalidade estritamente **educacional, demonstrativa e de portfólio profissional de Engenharia de Software**. Ele documenta a arquitetura de sistemas, decisões técnicas (ADRs), modelagem de dados conceitual, postura de segurança criptográfica, topologia de infraestrutura e desafios de engenharia superados durante o desenvolvimento e a entrega em produção da plataforma **Dark Safe**.

Todo o conteúdo aqui presente foi elaborado em conformidade estrita com as cláusulas contratuais de sigilo profissional (**NDA — Non-Disclosure Agreement**) estabelecidas no contrato de prestação de serviços de desenvolvimento **Freelance Full-Stack & FinTech Systems Engineering**.

---

## 2. Propriedade Intelectual (IP)

- **Código-Fonte Proprietário:** O código-fonte completo, scripts de implantação produtiva, configurações proprietárias de gateways, regras de negócio confidenciais e ativos operacionais pertencem exclusivamente ao contratante/proprietário do projeto **Dark Safe**.
- **Documentação Técnica Sanitizada:** Os diagramas arquiteturais, descrições conceituais de padrões de projeto (como *Adapter Pattern*, *Double-Entry Ledger*, *Finite State Machines* e *Envelope Encryption*) e análises de engenharia contidas neste repositório representam a autoria técnica e a experiência aplicada pelo engenheiro responsável, cuidadosamente sanitizadas para não violar nenhum segredo comercial ou técnico do cliente.
- **Restrição de Uso:** É proibida a reprodução, redistribuição ou utilização comercial dos materiais deste repositório sem autorização expressa, bem como qualquer tentativa de engenharia reversa ou inferência de infraestrutura produtiva real.

---

## 3. Garantias de Sanitização e Conformidade

Para assegurar conformidade integral com o NDA e com as melhores práticas de segurança da informação (*Security by Design*), este repositório segue rigorosamente as seguintes diretrizes:

| Categoria | Política Aplicada neste Repositório |
| :--- | :--- |
| **Código-Fonte** | Nenhum arquivo `.ts`, `.tsx`, `.sql`, `.sh`, `.ps1` ou `Dockerfile` proprietário foi copiado ou reproduzido. |
| **Segredos e Credenciais** | Zero chaves privadas, mnemônicos (*seeds*), tokens de API, segredos de webhook, hashes reais ou chaves mestras AES. |
| **Infraestrutura Real** | Nenhum endereço IP, domínio produtivo, endereço `.onion`, porta exposta real ou certificado TLS está presente. |
| **Dados Financeiros e PII** | Zero registros de transações reais, saldos de usuários, chaves Pix, endereços Liquid/Monero ou dados pessoais identificáveis. |
| **Contratos de API** | Apresentados exclusivamente em nível conceitual (tabelas de rotas, estados e invariantes), sem expor payloads proprietários sensíveis de parceiros. |

---

## 4. Status do Projeto

O projeto **Dark Safe** encontra-se **100% concluído, entregue e operacional em produção**, mantendo uma arquitetura modular preparada para evolução contínua, manutenção preventiva, otimizações de tesouraria e aprimoramentos constantes de segurança.

---

## 5. Contato para Avaliação Técnica e Recrutamento

Recrutadores, CTOs, Tech Leads e equipes de engenharia interessados em aprofundar a discussão sobre a arquitetura, decisões de design, modelagem contábil de partidas dobradas, segurança criptográfica ou liderança técnica aplicada neste projeto podem solicitar uma **sessão técnica guiada (Architecture Walkthrough)** sob limites éticos de confidencialidade.

---

*Copyright © 2025–2026 — Documentação de Portfólio Técnico (Freelance NDA Compliant). Todos os direitos reservados aos respectivos titulares.*

---

## 6. Diretrizes para Avaliação Técnica e Recrutamento

Para facilitar a avaliação por equipes de engenharia, arquitetos de software e recrutadores técnicos sem comprometer nenhuma obrigação contratual de confidencialidade:

- **O que pode ser discutido em entrevistas técnicas:** Decisões arquiteturais (ADRs 001–009), trade-offs entre SQLite WAL e PostgreSQL, modelagem de Ledger de Partidas Dobradas, implementação de cifragem autenticada AES-256-GCM, resiliência de WebSockets (`ws`), orquestração de máquinas de estados assíncronas, isolamento de rede Docker com Tor SOCKS5 e estratégias de testes de concorrência.
- **O que permanece sob sigilo absoluto (NDA):** Código-fonte proprietário do cliente, credenciais de gateways/carteiras, volumes financeiros reais, identidades de operadores ou clientes finais, endereços de servidores produtivos e acordos comerciais privados.
- **Navegação Recomendada para Revisores Técnicos:**
  1. [README.md](./README.md) — Visão executiva, diagramas arquiteturais, módulos funcionais, contratos conceituais e desafios superados.
  2. [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — Modelo C4, 9 ADRs detalhados, dicionário de dados, FMEA e runbooks operacionais.
  3. [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md) — Modelo STRIDE, conformidade OWASP ASVS, engenharia criptográfica e playbook de resposta a incidentes.
