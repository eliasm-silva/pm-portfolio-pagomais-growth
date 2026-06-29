# PagoMais — Growth Dashboards

---

## Dashboard 1: Acquisition Dashboard

**Audiência:** Head de Growth, Marketing  
**Ferramenta:** Amplitude + Meta Ads / Google Analytics  
**Frequência:** Diária

| Widget | Métrica | Fonte |
|---|---|---|
| Novos cadastros/dia | Trend 30 dias | Amplitude `signup_completed` |
| Novos usuários ativados/dia | Distinção: cadastrou vs. ativou (1ª transação) | Amplitude |
| CAC por canal | (Gasto / Novos usuários ativados) por canal | Meta Ads + Google + Amplitude |
| Referrals gerados/dia | Usuários que indicaram e geraram conversão | Amplitude `referral_converted` |
| Funil de aquisição | Download → Cadastro → Ativação por canal | Amplitude Funnel |
| Top 5 cidades por aquisição | Heatmap de crescimento geográfico | Amplitude + Mixpanel |

---

## Dashboard 2: Activation Funnel Dashboard

**Audiência:** Product Manager, Growth PM  
**Ferramenta:** Amplitude  
**Frequência:** Diária

| Widget | Métrica | Meta |
|---|---|---|
| Funnel de onboarding | Conversão por tela (T1→T2→T3→T4→Completo) | > 71% completion |
| Tempo médio de onboarding | Mediana em minutos | < 4 min |
| Onboarding por perfil gig | Completion por motorista/entregador/freelancer | Motorista > 75% |
| First transaction em D0–D3 | % de novos usuários com primeira transação | > 40% |
| Milestone completion rate | % completando cada marco da gamificação | Milestone 1: 100%; M5: > 30% |
| Abandono por tela | Onde os usuários param no onboarding | Identificar gargalos |
| Variante A/B ativa | Conversão por variante de experimento ativo | Ver exp. plan |

---

## Dashboard 3: Retention Cohort Dashboard

**Audiência:** CPO, Product Manager  
**Ferramenta:** Amplitude  
**Frequência:** Semanal

| Widget | Métrica | Meta |
|---|---|---|
| Curva de retenção semanal | D7/D14/D30/D60/D90 por cohort de aquisição | D30 > 75% |
| Retenção por segmento | Motorista vs. Entregador vs. Freelancer | Freelancer tende a ser maior |
| Stickiness (DAU/MAU) | Trend mensal | > 27% |
| Churn D30 trend | Gráfico mensal de evolução do churn | < 25% meta |
| Usuários "em risco" | D10–D25 sem login nos últimos 5 dias | Ação de reativação |
| NPS por cohort | NPS médio por semana de aquisição | ≥ 45 no D30 |

---

## Dashboard 4: Revenue Dashboard

**Audiência:** CFO, Head de Growth  
**Ferramenta:** BigQuery + Looker  
**Frequência:** Semanal

| Widget | Métrica | Meta |
|---|---|---|
| ARR/MRR | Trend mensal | MRR: R$ 6,5M (Dez/24) |
| ARPU | Receita média/usuário ativo/mês | R$ 52 (meta anual) |
| Breakdown de receita | Antecipação / Crédito / Cartão / Parceiros | Ver mix no overview |
| LTV estimado por cohort | LTV projetado com base em retenção observada | > R$ 500 |
| CAC por canal | Trend mensal — verificar sustentabilidade | < R$ 60 (meta) |
| LTV/CAC ratio | Saúde dos unit economics | > 8x |
