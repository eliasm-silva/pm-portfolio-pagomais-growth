# PagoMais — Super-App Financeiro para a Economia Gig

![Status](https://img.shields.io/badge/status-em%20produção-brightgreen)
![Projeto](https://img.shields.io/badge/projeto-Onboarding%202.0-blue)
![Fase](https://img.shields.io/badge/fase-experimentação-orange)
![Churn](https://img.shields.io/badge/churn%2030d-antes%2041%25%20→%20depois%2024%25-green)

## Visão Geral

**PagoMais** é um super-app financeiro desenhado para os 25 milhões de trabalhadores da economia gig no Brasil — motoristas de aplicativo, entregadores, freelancers e autônomos. O produto oferece conta digital sem tarifas, antecipação de recebíveis, crédito com score alternativo e cashback em combustível.

Este repositório documenta o projeto **"PagoMais Onboarding 2.0"** — uma iniciativa de Growth focada em reduzir o churn nos primeiros 30 dias de uso, que era o principal gargalo de crescimento do produto.

> "Eu baixei 4 apps de banco digital no último ano. Uso dois. Os outros ficaram no celular até eu precisar de espaço."  
> — Rodrigo, motorista de app, São Paulo

---

## O Problema de Retenção

**Churn D30 antes do projeto:** 41% dos usuários que ativavam a conta abandonavam o produto nos primeiros 30 dias.

### Diagnóstico

Análise de cohort + 18 entrevistas de churn + análise de NPS detractors revelou:

- **48% dos churners** nunca realizaram a primeira transação após abrir a conta
- **62%** nunca ativaram a feature de antecipação de recebíveis (maior diferencial do produto)
- O onboarding levava em média **11 minutos** com 7 telas de formulário
- Usuários não entendiam a proposta de valor até o 5° dia de uso — tarde demais
- Notificações genéricas ("Complete seu cadastro!") ignoradas por 78% dos usuários

---

## Solução: Onboarding 2.0

Três mudanças estruturais:

1. **First Value Fast:** Novo onboarding em 4 telas (de 7) — usuário realiza primeira transação em < 3 minutos
2. **Notificações Contextuais:** Substituição de notificações genéricas por mensagens personalizadas baseadas no perfil do usuário (motorista de app vs. entregador vs. freelancer)
3. **Gamificação de Ativação:** Sistema de progresso visual "Desbloqueie seu PagoMais completo" com 5 marcos de ativação com recompensas

---

## Resultados (Simulados — 90 dias pós-lançamento)

| Métrica | Antes | Depois | Variação |
|---|---|---|---|
| Churn D30 | 41% | 24% | **-41%** |
| Tempo até primeira transação | 4,2 dias | 1,1 dia | **-74%** |
| Ativação de antecipação | 38% | 61% | **+60%** |
| DAU/MAU | 18% | 27% | **+50%** |
| NPS D30 | 31 | 47 | **+16 pts** |

---

## Principais Decisões de Produto

| Decisão | Alternativa | Justificativa |
|---|---|---|
| Onboarding em 4 telas (redução de 7) | Manter 7 telas mas melhorar UX | Cada tela adicional custa ~8% de conversão (benchmarks de fintech) |
| First Value em < 3 min (transferência simbólica de R$ 0,01) | Feature tour estático | Usuário que faz uma transação tem 3x mais chance de ficar ativo no D7 |
| Notificação por segmento (motorista/entregador/freelancer) | Notificação genérica | Testes internos mostraram +34% de abertura com mensagens segmentadas |
| Gamificação com recompensas reais (cashback extra) | Gamificação apenas visual (badges) | Recompensas reais têm impacto 4x maior em métricas de ativação |

---

## Stack Utilizada

**Frontend:** React Native (iOS + Android)  
**Backend:** Go (microserviços) + Kafka para eventos  
**Analytics:** Segment → Amplitude + BigQuery  
**Feature Flags:** LaunchDarkly  
**Notificações:** Firebase Cloud Messaging + OneSignal  
**Experimentos:** Statsig  

---

## Estrutura do Projeto

```
project-2-pagomais/
├── README.md
├── docs/
│   └── overview.md               # Contexto, modelo de negócio, unit economics
├── research/
│   ├── market_research.md        # Mercado gig, TAM, concorrentes
│   └── user_research.md          # Discovery de churn, insights, moments of truth
├── personas/
│   └── personas.md               # 3 personas da economia gig
├── prd/
│   └── prd_retention_v1.md       # PRD do Onboarding 2.0
├── roadmap/
│   └── roadmap.md                # Roadmap de growth com ICE scoring
├── analytics/
│   ├── metrics.md                # NSM, growth model, OKRs
│   ├── analytics_plan.md         # Instrumentação de onboarding
│   └── dashboard.md              # 4 dashboards de growth
├── design/
│   ├── user_journey.md           # Jornada do download até primeiro valor
│   └── wireframes.md             # Telas do Onboarding 2.0
├── backlog/
│   └── user_stories.md           # 30 user stories de growth
└── apresentacao/
    ├── launch_plan.md            # Rollout strategy com feature flags
    ├── experimentation_plan.md   # 8 experimentos A/B
    └── risks_tradeoffs.md        # Riscos de growth e trade-offs
```
