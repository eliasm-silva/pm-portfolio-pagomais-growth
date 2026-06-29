# PagoMais — Plano de Lançamento: Onboarding 2.0

---

## 1. Rollout Strategy com Feature Flags

O Onboarding 2.0 é implementado com rollout gradual usando LaunchDarkly para controle de feature flags. Isso permite rollback imediato sem deploy, e controle preciso do percentual de usuários recebendo a nova experiência.

### Fases de Rollout

| Fase | % de Novos Usuários | Duração | Critério para Avançar | Critério de Rollback |
|---|---|---|---|---|
| **Canary** | 5% | 1 semana | Sem aumento em crash rate; sem diferença negativa em ativação | Crash rate +0,5%; queda > 10% em onboarding completion |
| **Rollout A** | 25% | 1 semana | Onboarding completion ≥ 63%; sem aumento de suporte | Churn aumenta +5pp vs. controle |
| **Rollout B** | 50% | 1 semana | Onboarding completion ≥ 67%; NPS D7 ≥ 38 | Qualquer guardrail violado |
| **GA** | 100% | Definitivo | Resultados confirmados estatisticamente (p < 0.05) | — |

### Feature Flags Necessárias

```
ONBOARDING_2_0_ENABLED: boolean (controla fluxo de 4 telas vs. 7 telas)
CONTEXTUAL_NOTIFICATIONS_ENABLED: boolean (notificações segmentadas)
GAMIFICATION_MILESTONES_ENABLED: boolean (sistema de marcos)
REWARDS_ENGINE_ENABLED: boolean (recompensas reais — cashback, taxa)
```

---

## 2. Plano de Comunicação

### Comunicação Interna (antes do lançamento)

**-2 semanas:**
- Briefing para time de suporte: novos fluxos, perguntas esperadas, respostas prontas
- Briefing para time comercial: mudanças de produto, argumentos de venda atualizados
- Atualização da base de conhecimento com screenshots do novo onboarding

**-1 semana:**
- Alinhamento final com time de Risk/Compliance sobre recompensas
- QA final em Android e iOS
- Testes de carga no backend de recompensas

**No dia do lançamento:**
- War room: PM + Engineering + CS disponíveis por 4 horas
- Dashboard de monitoramento em TV no escritório
- Slack channel #onboarding-20-launch para comunicação em tempo real

### Comunicação Externa

**D0 (Lançamento GA):**
- Push notification para usuários que abandonaram onboarding nos últimos 30 dias: "Algo novo te espera. Cadastrar ficou muito mais fácil."
- Post no Instagram/LinkedIn: "Cadastro em 3 minutos. Para quem não tem tempo a perder."

**D+7:**
- E-mail para lista de leads não convertidos: "Mudamos. Mais rápido, mais simples, feito para você."

---

## 3. Critérios de Rollback

Rollback imediato se qualquer um dos seguintes acontecer em 24 horas após lançamento em qualquer fase:

- Crash rate do app > baseline + 0,5%
- Tempo de cadastro (P95) > 8 minutos (indica bug de performance)
- Tela 3 (PIX) com > 40% de skip rate (possível problema de UX severo)
- Erro 500 na API de recompensas > 1% das requisições
- Reclamação em App Store/Play Store com tema "perdeu dados de cadastro"

**Processo de rollback:**
1. PM ou Eng on-call desativa feature flag `ONBOARDING_2_0_ENABLED`
2. Rollback imediato, sem deploy (LaunchDarkly)
3. Investigação de root cause em 2 horas
4. Comunicado interno em 30 minutos após rollback

---

## 4. Métricas de Sucesso do Lançamento (30 dias)

| Métrica | Baseline | Meta GA | Status de Verificação |
|---|---|---|---|
| Onboarding completion | 51% | 67% | Amplitude, diário |
| Tempo de cadastro (mediana) | 11 min | 4 min | Amplitude, diário |
| Churn D30 | 41% | 30% (em 30 dias de GA) | Amplitude cohort, semanal |
| First transaction D0–D3 | 18% | 36% | Amplitude, diário |
| NPS D30 | 31 | 42 | NPS survey (Delighted), D30 |
| Open rate de notificações | 22% | 34% | Firebase, diário |
