# PagoMais — User Research: Discovery de Churn

**Período:** Fevereiro–Abril 2024  
**Foco:** Entender por que 41% dos usuários abandonam o produto nos primeiros 30 dias

---

## 1. Metodologia

### Fase 1: Análise Quantitativa de Cohort

- Analisamos cohorts de usuários dos últimos 6 meses (Jan–Jun 2024)
- Identificamos o ponto exato de abandono no funil de ativação
- Segmentamos por: perfil (motorista/entregador/freelancer), cidade, canal de aquisição

**Descoberta quantitativa crítica:**
- 48% dos churners D30 nunca fizeram uma transação após criar a conta
- Do restante que fez alguma transação: 71% fizeram apenas 1 transação e abandonaram
- O "cliff" de churn acontece entre D3 e D7 — quem sobrevive à primeira semana tem 68% de retenção em D30

### Fase 2: Entrevistas de Churn

- 18 entrevistas com usuários que abandonaram o produto entre D7 e D30
- Recrutamento via SMS após detecção de inatividade
- Incentivo: R$ 30 em créditos PagoMais (validando que ainda usariam se voltassem)

### Fase 3: NPS Detractors Interviews

- 12 entrevistas com usuários que deram NPS 0–6
- Foco em: o que frustrou, o que esperavam, o que usam hoje

### Fase 4: Survey Quantitativo

- 340 respondentes (usuários inativos D15–D60)
- Pergunta central: "Por que você parou de usar o PagoMais?"

---

## 2. Descobertas Principais

### Insight 1: O usuário não entendeu a proposta de valor da antecipação

> *"Eu sabia que tinha alguma coisa de antecipação, mas nunca cliquei para ver. Ficou lá escondido. Quando precisei de dinheiro urgente, usei o cheque especial do banco mesmo."*  
> — Camila, entregadora iFood, Salvador

A antecipação de recebíveis é o diferencial mais poderoso do produto, mas ficava na aba 3 do app. 62% dos churners nunca clicaram na feature. Produto estava escondendo seu maior argumento de valor.

### Insight 2: O onboarding era longo demais para a realidade do usuário

> *"Eu tava na fila esperando chamar no app. Abri para cadastrar mas travei naquele negócio de selfie com documento. Larguei. Quando tentei de novo, já tinha desistido."*  
> — Marcelo, motorista Uber, São Paulo

O onboarding original tinha 7 etapas, incluindo upload de documentos + selfie, comprovante de renda, e configuração de limites. Em média 11 minutos. O contexto de uso (esperando uma corrida, em trânsito) não comporta esse tempo.

### Insight 3: As notificações eram genéricas e ignoradas

> *"Esse negócio fica mandando notificação de 'complete seu cadastro'. Eu já completei! Pelo menos é o que eu acho."*  
> — Ricardo, freelancer de design, Curitiba

O sistema enviava a mesma notificação para todos os usuários, independentemente do progresso real de onboarding. Resultado: 78% das notificações ignoradas, e a credibilidade das futuras notificações comprometida.

### Insight 4: Usuários não percebem diferença de outras contas digitais na primeira semana

> *"É mais um banco digital. Abri o PagoMais, o Neon, o C6 na mesma semana. Fui ficando com os que eu usei primeiro."*  
> — Ana, freelancer de marketing, Belo Horizonte

O efeito de "more of the same" é real. Na primeira semana, o PagoMais parece igual a qualquer conta digital. O diferencial (antecipação, crédito gig) não é visível na experiência inicial.

### Insight 5: Usuários que receberam dinheiro no PagoMais ficaram

> *"Quando meu cliente pagou pelo PagoMais e eu vi o dinheiro cair em segundos, entendi o produto. Antes parecia só mais um app."*  
> — Felipe, prestador de serviços, Porto Alegre

**Dado crítico:** Usuários que receberam um PIX ou pagamento pelo PagoMais nos primeiros 3 dias têm taxa de retenção D30 de 74% (vs. 29% da média). O "moment of value" é receber dinheiro, não apenas ter uma conta.

### Insight 6: Cashback em combustível é desejo específico de motoristas — mas não era comunicado

> *"Se eu soubesse que tinha cashback em posto, teria ativado o cartão desde o primeiro dia. Descobri por acidente depois de 3 semanas."*  
> — Robson, motorista 99, Campinas

Feature de alto valor para o segmento de motoristas, invisível durante o onboarding.

### Insight 7: Medo de pagar taxas escondidas

> *"Banco digital gratuito. Tudo bem, acredito. Mas fico esperando a surpresa. O que vai cobrar no 31º dia?"*  
> — Juliana, entregadora Rappi, Recife

Desconfiança institucional com produtos financeiros. O usuário não acredita que é realmente gratuito. Transparência radical sobre modelo de receita é necessária para criar confiança.

### Insight 8: Contexto de uso é mobile, rápido, em movimento

> *"Não tenho computador em casa. Tudo pelo celular mesmo. App lento ou que trava na selfie eu desisto na hora."*  
> — Tiago, motorista Uber, Manaus

Performance do app é fator crítico de retenção. Qualquer delay acima de 2-3 segundos em ação crítica é abandono.

### Insight 9: Referência de colega é o canal mais confiável

> *"Meu parceiro de trabalho que me indicou. Ele mostrou que recebeu a corrida em 2 minutos no PagoMais. Aí eu quis."*  
> — Marcos, motorista, São Paulo

72% dos usuários ativos D60 citaram indicação de colega como motivo principal para abrir a conta. O programa de indicação é subutilizado.

### Insight 10: Necessidade de crédito rápido para custeio operacional

> *"Às vezes preciso de R$ 500 para pneu, para manutenção. O banco pede tudo quanto é documento. Se o PagoMais libera rápido, fico."*  
> — Renato, motorista app, Fortaleza

A funcionalidade de crédito não estava disponível para novos usuários (exigia 60 dias de histórico). Muitos que saíram foram buscar crédito informal e não voltaram.

---

## 3. Moments of Truth Identificados

| Momento | Tempo | Impacto na Retenção |
|---|---|---|
| **Cadastro bem-sucedido** | D0, < 5 minutos | Base — se demorar mais, perde |
| **Primeiro recebimento** | D0–D3 | 74% retenção D30 se acontece em D0–D3 |
| **Primeira antecipação** | D0–D7 | 81% retenção D30 para quem usa |
| **Primeiro cashback** | D0–D14 | Aumenta frequência de uso em 2,3x |
| **Primeiro crédito aprovado** | D0–D30 | NPS sobe 22 pontos para quem recebe crédito |

A hierarquia é clara: **fazer o usuário receber dinheiro rápido no D0–D3 é o único momento que importa.**
