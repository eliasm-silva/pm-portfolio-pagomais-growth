# PagoMais — Plano de Experimentação A/B

---

## Experimento 1: Número de Telas de Onboarding (4 vs. 7)

**Hipótese:** Reduzir o onboarding de 7 para 4 telas aumentará a taxa de conclusão do cadastro em pelo menos 15 pp.

| Campo | Detalhe |
|---|---|
| **Controle** | Onboarding original de 7 telas (selfie + doc + comp. renda) |
| **Tratamento** | Novo onboarding de 4 telas sem documentação obrigatória |
| **Métrica Primária** | Taxa de conclusão do onboarding (signup_completed / app_opened_first_time) |
| **Métrica Secundária** | Tempo médio de cadastro; taxa de first transaction em D3 |
| **Guardrail** | Fraude (tentativas de abertura de conta com CPF falso não devem aumentar > 0.3%) |
| **Cálculo de Amostra** | Baseline: 51%. Efeito mínimo detectável: +12pp (→ 63%). α=0.05, poder=0.80. N = **396 por variante** |
| **Duração** | ~3 semanas (assumindo 270 novos usuários/dia por variante durante rollout 25%) |
| **Resultado Esperado** | Tratamento: 71%. Melhoria de 20pp. |
| **Decision Framework** | Se p < 0.05 E completion ≥ 63% E fraude não aumentou: rollout 100%. Se neutro: investigar qual tela específica causa o drop. |

---

## Experimento 2: Notificação Contextual vs. Genérica (D2)

**Hipótese:** Notificações personalizadas por perfil gig terão pelo menos 40% mais abertura que notificações genéricas.

| Campo | Detalhe |
|---|---|
| **Controle** | "Complete seu cadastro e comece a usar o PagoMais!" |
| **Tratamento A (Motoristas)** | "Rodrigo, ative agora e economize até R$ 180/mês em combustível" |
| **Tratamento B (Entregadores)** | "Bianca, antecipe R$ [X] das suas entregas. Receba em 10 segundos." |
| **Tratamento C (Freelancers)** | "Lucas, sua chave PIX está pronta. Mande para seus clientes." |
| **Métrica Primária** | Open rate por segmento |
| **Métrica Secundária** | CTR (clique no deep link); first transaction em D7 |
| **Cálculo de Amostra** | Baseline open rate: 22%. EMD: +8pp (→ 30%). N = **548 por variante**. 3 tratamentos = 4 grupos. Total: **2.192 usuários** |
| **Duração** | 4 semanas |
| **Resultado Esperado** | Open rate médio dos tratamentos: 36%. Motoristas: 38%, Entregadores: 40%, Freelancers: 30% |

---

## Experimento 3: Gamificação — Recompensas Reais vs. Apenas Visuais (Badges)

**Hipótese:** Marcos com recompensas reais (cashback, taxa menor) terão pelo menos 2x mais usuários completando todos os 5 marcos do que marcos apenas com badges visuais.

| Campo | Detalhe |
|---|---|
| **Controle** | Sistema de marcos com badges visuais (sem valor monetário) |
| **Tratamento** | Sistema de marcos com recompensas reais (cashback, taxa reduzida) |
| **Métrica Primária** | % de usuários que completam todos os 5 marcos em 30 dias |
| **Métrica Secundária** | Retenção D30; ARPU primeiros 30 dias |
| **Guardrail** | Custo de recompensas não pode exceder R$ 12 por usuário (threshold de unit economics) |
| **Cálculo de Amostra** | Baseline estimado (sem gamificação): 8% completam todos os marcos. EMD: +8pp. N = **453 por variante** |
| **Duração** | 6 semanas |
| **Resultado Esperado** | Tratamento: 30% completam todos os marcos |

---

## Experimento 4: Tela 3 — "Compartilhe PIX" vs. "Pule para o Final"

**Hipótese:** Mostrar explicitamente o compartilhamento do PIX na tela 3 aumenta a taxa de usuários que recebem o primeiro PIX em D0–D3.

| Campo | Detalhe |
|---|---|
| **Controle** | Tela 3: "Sua conta está pronta. Vamos lá!" (sem foco em PIX) |
| **Tratamento** | Tela 3: "Compartilhe sua chave PIX agora" com botão de WhatsApp/Copiar |
| **Métrica Primária** | % de usuários com primeiro recebimento via PIX em D0–D3 |
| **Métrica Secundária** | Tempo de permanência na tela 3; completion rate da tela 3 |
| **Cálculo de Amostra** | Baseline: 18%. EMD: +8pp. N = **462 por variante** |
| **Duração** | 3 semanas |
| **Resultado Esperado** | Tratamento: 32% recebem PIX em D0–D3 |

---

## Experimento 5: Notificação de Reativação D7 — Oferta vs. Sem Oferta

**Hipótese:** Incluir uma oferta real (cashback extra por 7 dias) na notificação de D7 de inatividade aumenta o retorno ao app em 25%.

| Campo | Detalhe |
|---|---|
| **Controle** | "Sentimos sua falta! O PagoMais está esperando por você." |
| **Tratamento** | "Temos um presente: cashback extra de 0,5% por 7 dias se voltar hoje." |
| **Métrica Primária** | % de usuários que abrem o app em 24h após notificação |
| **Métrica Secundária** | % que realiza transação em 48h; custo da oferta vs. LTV recuperado |
| **Cálculo de Amostra** | Baseline de reativação: 8%. EMD: +5pp. N = **815 por variante** |
| **Duração** | 4 semanas |

---

## Experimento 6: Onboarding Segmentado por Plataforma (Uber/iFood OAuth)

**Hipótese:** Permitir login com conta Uber ("Continue com Uber") no cadastro reduz o tempo de onboarding para motoristas em 60% e aumenta a completion rate para esse segmento.

| Campo | Detalhe |
|---|---|
| **Controle** | Onboarding padrão 4 telas para motoristas |
| **Tratamento** | Opção "Continue com sua conta Uber" na tela 1; dados pré-preenchidos via OAuth |
| **Métrica Primária** | Onboarding completion rate para motoristas |
| **Métrica Secundária** | Tempo de cadastro; taxa de erros de dados (CPF errado, etc.) |
| **Dependência** | Requer parceria técnica com Uber (API OAuth) — pode não ser viável em Q1 |
| **Duração** | 4 semanas (após acordo com Uber) |

---

## Experimento 7: Posição do CTA de Antecipação no Home

**Hipótese:** Mover o CTA de antecipação de recebíveis para a posição mais destacada do home (acima do dobro, botão grande) aumenta a taxa de ativação da feature nos primeiros 7 dias.

| Campo | Detalhe |
|---|---|
| **Controle** | Antecipação na aba 3 do menu inferior |
| **Tratamento A** | Antecipação como card prominente no home se usuário tem saldo antecipável |
| **Tratamento B** | Antecipação como botão de ação rápida no home (junto com "Receber" e "Enviar") |
| **Métrica Primária** | % de usuários que usam antecipação nos primeiros 7 dias |
| **Métrica Secundária** | Receita de antecipação/usuário no primeiro mês |
| **Cálculo de Amostra** | Baseline ativação D7: 8%. EMD: +5pp. N = **700 por variante** |

---

## Experimento 8: Frequência de Notificações — Máx. 1/dia vs. Máx. 2/dia

**Hipótese:** Reduzir o limite de notificações diárias de 2 para 1 aumenta o open rate e reduz opt-outs, sem impacto significativo na retenção.

| Campo | Detalhe |
|---|---|
| **Controle** | Máximo 2 notificações/dia (configuração atual) |
| **Tratamento** | Máximo 1 notificação/dia (prioridade: notificações de valor real sobre genéricas) |
| **Métrica Primária** | Taxa de opt-out de notificações (desativação de push) |
| **Métrica Secundária** | Open rate; retenção D30 |
| **Guardrail** | Retenção D30 não pode cair > 2pp |
| **Resultado Esperado** | Opt-out reduz 35%; open rate aumenta 15% (menos fadiga) |
| **Cálculo de Amostra** | Baseline opt-out: 12%/mês. EMD: -4pp. N = **820 por variante** |
| **Duração** | 6 semanas |
