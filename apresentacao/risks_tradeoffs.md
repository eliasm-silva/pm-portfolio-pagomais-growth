# PagoMais — Riscos e Trade-offs de Growth

---

## 1. Riscos de Growth

### Risco 1: Dark Patterns e Regulação do Banco Central

**Descrição:** Técnicas de growth agressivas (notificações excessivas, gamificação manipulativa, urgência artificial) podem ser interpretadas pelo Banco Central como práticas abusivas ou venda casada.

**Likelihood:** Médio (25%)  
**Impacto:** Alto — multa, reputação, possível cassação de licença  
**Mitigação:** 
- Revisão de cada experimento pelo time jurídico/compliance antes da implementação
- Política interna: toda notificação deve ter valor real para o usuário, não apenas para o negócio
- Limite de notificações hardcoded no sistema (não contornável por configuração de produto)
- Documentar que recompensas são reais e não condicionadas a compra de produtos financeiros

### Risco 2: Churn Induzido por Notificações Excessivas

**Descrição:** O smart notifications engine pode, se mal calibrado, enviar notificações em excesso, causando opt-out em massa e piora na retenção.

**Likelihood:** Alto (40%)  
**Impacto:** Médio-Alto  
**Mitigação:**
- Limite global de 2 notificações/dia, hardcoded
- Experimento 8 testando o limite ótimo antes de escalar
- Monitoramento diário de opt-out rate como guardrail

### Risco 3: Custo das Recompensas Ultrapassando Unit Economics

**Descrição:** Se o sistema de gamificação viralizar além do esperado, o custo de cashback e taxa reduzida de antecipação pode superar a receita gerada.

**Likelihood:** Baixo (15%)  
**Impacto:** Médio  
**Mitigação:**
- Cap de R$ 12 por usuário em recompensas de onboarding (hardcoded)
- Monitoramento diário de custo de recompensas vs. receita gerada por usuário
- Cláusula de revisão: se LTV/CAC cair abaixo de 5x, revisar valor das recompensas no próximo ciclo

### Risco 4: Fraude no KYC Progressivo

**Descrição:** Remover documentação obrigatória do onboarding pode facilitar abertura de contas fraudulentas para lavagem ou golpes.

**Likelihood:** Médio-Alto (35%)  
**Impacto:** Alto — financeiro + regulatório  
**Mitigação:**
- Limite de R$ 2.000/mês sem KYC completo (abaixo do threshold do COAF)
- Análise comportamental: padrão de transação de conta nova analisada em tempo real
- KYC completo exigido automaticamente ao atingir qualquer limite ou solicitar crédito
- Time de risk dedicado revisando novas contas nos primeiros 7 dias

### Risco 5: Dependência de Canal Único (Push Notifications)

**Descrição:** Se Apple ou Google mudarem as políticas de push notifications (como fizeram com tracking em iOS 14), toda a estratégia de notificações pode ser comprometida.

**Likelihood:** Baixo (10%)  
**Impacto:** Alto  
**Mitigação:**
- Diversificar canais: WhatsApp Business API como canal secundário
- Construir hábito orgânico de abertura do app (relatório semanal, cashback diário)

---

## 2. Trade-offs Centrais

### Trade-off 1: Velocidade de Experimentação vs. Qualidade Estatística

**Dilema:** Time de growth quer rodar 3 experimentos por semana. Time de dados diz que muitos experimentos simultâneos causam contaminação de resultados (interaction effects).

**Decisão:** Máximo 3 experimentos simultâneos, com segmentos completamente separados por user_id. Experimentos que testam o mesmo funil (ex: dois experimentos de onboarding) não rodam ao mesmo tempo.

**Custo:** Ciclo de aprendizado mais lento. Contrapartida: resultados confiáveis que não geram decisões equivocadas.

### Trade-off 2: Personalização vs. Privacidade

**Dilema:** Quanto mais dados coletamos sobre o perfil gig do usuário, mais personalizadas são as notificações e ofertas — mas mais dados sensíveis ficamos armazenando.

**Decisão:** Coletar apenas o mínimo necessário: tipo de trabalho (selecionado pelo usuário), horário de transações (padrão comportamental, não localização), saldo médio. Não rastrear localização, não acessar dados das plataformas gig sem consentimento explícito.

**Comunicação:** Política de privacidade reescrita em linguagem simples, específica para o segmento gig: "Usamos o tipo de trabalho que você nos disse para enviar ofertas relevantes. Nada mais."

### Trade-off 3: Growth Rápido vs. Sustentabilidade do CAC

**Dilema:** Aumentar gasto em mídia paga pode acelerar crescimento de base — mas se a qualidade dos usuários adquiridos via pago for inferior (menor retenção), o LTV não justifica o CAC.

**Decisão:** Manter máximo 40% do orçamento de aquisição em mídia paga. Priorizar referral e orgânico — qualidade demonstravelmente superior (D30 retention: referral 37% vs. pago 17%). Só aumentar mix de pago se testes mostrarem que Onboarding 2.0 melhora retenção de usuários pagos proporcionalmente.
