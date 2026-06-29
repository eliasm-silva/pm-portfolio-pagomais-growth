# PagoMais — Visão Geral do Produto

---

## 1. Contexto do Produto

### O Mercado Gig no Brasil

O Brasil tem cerca de **25,4 milhões de trabalhadores na economia gig** (IBGE, 2024) — pessoas que trabalham por conta própria, sem vínculo empregatício formal, gerando renda por plataformas (Uber, iFood, Rappi, 99, Workana) ou como prestadores de serviço autônomos.

Esse grupo tem características financeiras únicas:
- **Renda variável e imprevisível:** não têm o 5º dia útil do mês
- **Alta frequência de transações pequenas:** muitos recebem diariamente (entregadores recebem por entrega)
- **Exclusão do sistema de crédito convencional:** sem holerite, sem score Serasa adequado
- **Alta necessidade de liquidez:** precisam de capital para combustível, manutenção, ferramentas
- **Baixo interesse em produtos bancários complexos:** não querem investimentos, querem simplicidade e confiança

### O Problema de Inclusão Financeira

Apesar do avanço de bancos digitais (Nubank, C6, Neon), a maioria foi desenhada para CLTs. O trabalhador gig ainda enfrenta:
- Conta que fica inativa por não ter débito automático de salário
- Score de crédito baixo por causa da irregularidade de renda
- Antecipação de recebíveis com juros abusivos (factorings informais cobram 15-25% ao mês)
- Tarifas que consumem uma parcela significativa de ganhos pequenos

**PagoMais** foi criado para resolver especificamente esses problemas para esse segmento.

---

## 2. Modelo de Negócio

### Fontes de Receita

| Fonte | Descrição | Contribuição Estimada |
|---|---|---|
| **Antecipação de Recebíveis** | Taxa de 2,5% sobre valor antecipado (vs. 8-25% no mercado informal) | 45% da receita |
| **Crédito Gig** | Empréstimos pessoais com score alternativo (baseado em histórico de transações no app) | 28% da receita |
| **Intercâmbio de Cartão** | Percentual sobre transações no cartão de débito/crédito PagoMais | 15% da receita |
| **Parceiros e Benefícios** | Cashback pago por parceiros (postos de combustível, oficinas) | 8% da receita |
| **Float** | Rendimento sobre saldo médio mantido pelos usuários | 4% da receita |

### Unit Economics (Estimativas para Usuário Ativo)

| Métrica | Valor |
|---|---|
| **ARPU mensal (usuário ativo)** | R$ 38 |
| **LTV (24 meses, churn 5%/mês)** | R$ 456 |
| **CAC (blended)** | R$ 68 |
| **LTV / CAC** | 6,7x |
| **Payback period** | 1,8 meses |
| **Margem de contribuição** | 62% |

*Nota: usuário ativo = ao menos 2 transações no mês*

### Por que Retenção é o Problema Central

Com CAC de R$ 68 e LTV de R$ 456, a empresa é saudável — **se o usuário ficar**. Com churn D30 de 41%, quase metade dos usuários vai embora antes de qualquer monetização significativa. Cada ponto percentual de churn reduzido vale aproximadamente R$ 340K de LTV adicional para uma base de 50.000 usuários adquiridos por mês.

---

## 3. Posicionamento Competitivo

| | PagoMais | Neon | PicPay | Mercado Pago |
|---|---|---|---|---|
| **Foco em gig workers** | ✅ Core | ❌ Genérico | ❌ Genérico | ❌ Genérico |
| **Antecipação de recebíveis** | ✅ 2,5% | ❌ Não | ❌ Não | Parcial (Mercado Crédito) |
| **Score alternativo** | ✅ Baseado em gig data | ❌ Serasa tradicional | ❌ Serasa | Parcial |
| **Cashback combustível** | ✅ Rede própria | ❌ | ❌ | ❌ |
| **Conta gratuita** | ✅ | ✅ | ✅ | ✅ |
| **Crédito para gig** | ✅ Dedicado | Limitado | Limitado | Limitado |

---

## 4. Visão de Crescimento

### North Star: Transações por Usuário Ativo por Mês

**Meta 12 meses:** 8 transações/usuário ativo/mês (atual: 5,3)

O crescimento do PagoMais depende de duas alavancas:
1. **Ativar usuários** que abrem conta mas não transacionam (problema central do Onboarding 2.0)
2. **Aumentar frequência** de uso dos usuários já ativos (cross-sell de antecipação e crédito)

### Trajetória de Crescimento

| Mês | Base de Usuários Ativos | Churn D30 | MAU | ARR |
|---|---|---|---|---|
| Jun 2024 (baseline) | 180.000 | 41% | 95.000 | R$ 43,4M |
| Dez 2024 (meta) | 260.000 | 27% | 170.000 | R$ 77,5M |
| Jun 2025 (meta) | 380.000 | 22% | 270.000 | R$ 123M |
