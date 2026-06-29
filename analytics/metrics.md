# PagoMais — Métricas e Growth Model

---

## 1. North Star Metric

### **"Transações por Usuário Ativo por Mês"**

**Valor atual:** 5,3 transações/MAU/mês  
**Meta 12 meses:** 8,0 transações/MAU/mês

**Por que esta métrica:**
- Captura tanto ativação (usuário que nunca transacionou não conta) quanto engajamento (frequência)
- Correlaciona diretamente com receita (cada transação gera receita via intercâmbio, antecipação ou crédito)
- Não pode ser manipulada por crescimento de base inativa (ao contrário de "cadastros")
- Detecta early se uma feature de retenção está funcionando — usuário mais engajado → mais transações

---

## 2. Árvore de Métricas (Metric Tree)

```
North Star: Transações / MAU / Mês (8.0)
│
├── MAU (Usuários Ativos Mensais)
│   ├── Novos Usuários Ativados / Mês  → meta: 29.000/mês
│   └── Retenção D30  → meta: 75% (churn 25%)
│       ├── Onboarding Completion Rate  → meta: 71%
│       ├── First Value em D0-D3  → meta: 40%
│       └── D7 Retention  → meta: 50%
│
└── Transações por Usuário
    ├── Transações de Recebimento (PIX in)  → 3,2/mês
    ├── Transações de Pagamento (PIX out, Boleto)  → 2,1/mês
    ├── Antecipações de Recebível  → 0,8/mês (usuários que usam)
    ├── Transações de Cartão  → 1,5/mês
    └── Crédito + Empréstimo  → 0,4/mês
```

---

## 3. OKRs por Quarter

### Q1 2024 — Ativação

**Objective:** Fazer o Onboarding 2.0 funcionar e entregar primeiros resultados de retenção

| Key Result | Meta | Status |
|---|---|---|
| KR1: Churn D30 | 41% → 32% | 🟡 Em andamento |
| KR2: Onboarding completion | 51% → 65% | 🟡 Em andamento |
| KR3: First transaction em D0–D3 | 18% → 30% | 🔴 Atrasado |
| KR4: Open rate de notificações | 22% → 33% | 🟡 Em andamento |

### Q2 2024 — Retenção

**Objective:** Construir hábito de uso no D7–D30

| Key Result | Meta |
|---|---|
| KR1: Churn D30 | 32% → 27% |
| KR2: Usuários ativos D30 ativando antecipação | 38% → 52% |
| KR3: DAU/MAU ratio | 18% → 24% |
| KR4: NPS D30 | 31 → 42 |

### Q3 2024 — Receita por Usuário

**Objective:** Aumentar ARPU sem aumentar churn

| Key Result | Meta |
|---|---|
| KR1: ARPU mensal | R$ 38 → R$ 52 |
| KR2: % usuários com produto de crédito ativo | 8% → 18% |
| KR3: NRR | 94% → 108% |

### Q4 2024 — Escala

**Objective:** Crescer base mantendo unit economics saudáveis

| Key Result | Meta |
|---|---|
| KR1: MAU | 95.000 → 170.000 |
| KR2: ARR | R$ 43M → R$ 78M |
| KR3: CAC | R$ 68 → R$ 55 (efeito de referral e escala) |

---

## 4. Funil de Ativação com Benchmarks

| Etapa | Benchmark Fintech (Latam) | PagoMais Atual | PagoMais Meta |
|---|---|---|---|
| Download → Cadastro iniciado | 75–85% | 82% | 87% |
| Cadastro → Conta ativa | 55–70% | 51% | 71% |
| Conta ativa → 1ª transação | 55–65% | 34% | 55% |
| 1ª transação → D7 ativo | 60–75% | 29% | 50% |
| D7 ativo → D30 ativo | 55–70% | 59% | 76% |

---

## 5. Guardrail Metrics

| Guardrail | Threshold | Ação |
|---|---|---|
| Taxa de fraude | > 0,5% do volume transacional | Acionar time de risco imediatamente |
| NPS geral | < 25 | Revisão de produto urgente — parar roadmap |
| App Store Rating | < 4,0 estrelas | Análise de reviews e plano de melhoria em 30 dias |
| Inadimplência em crédito | > 8% da carteira | Ajuste de modelo de score — parar novas concessões |
| Tempo de resposta do app | > 3s em ação crítica | Bug P0 |
| Reclamações no Banco Central | > 0,3% da base/mês | Revisão de processo de suporte |
