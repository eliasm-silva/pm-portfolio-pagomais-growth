# PRD — PagoMais Onboarding 2.0

**Versão:** 1.0  
**Status:** Aprovado  
**Data:** 15/março/2024  
**Autor:** Growth PM  
**Stakeholders:** CPO, Head de Engineering, Head de Design, Head de Growth

---

## 1. Executive Summary

O Onboarding 2.0 é o projeto de maior impacto no roadmap de growth do H1 2024. O objetivo é reduzir o churn D30 de 41% para 25% através de três intervenções: (1) redução do onboarding de 7 para 4 telas, (2) substituição de notificações genéricas por notificações contextuais segmentadas, e (3) implementação de sistema de gamificação com recompensas reais para marcos de ativação.

**Impacto esperado em ARR:** +R$ 18,4M em 12 meses (baseado em 50.000 novos usuários/mês, redução de churn de 16 pp, ARPU R$ 38/mês, LTV 24 meses).

---

## 2. Problema de Ativação

### Funil Atual (Baseline — Fevereiro 2024)

| Etapa | % de Novos Usuários que Chegam | Drop-off |
|---|---|---|
| Download do app | 100% | — |
| Inicia cadastro | 82% | -18% |
| Completa cadastro (7 telas) | 51% | -31% |
| Realiza primeira transação | 34% | -17% |
| Retorna no D7 | 29% | -5% |
| Retorna no D30 | 21% | -8% |

**Drop-off crítico:** 31 pontos percentuais perdidos no cadastro de 7 telas.

### Funil Proposto (Meta — Junho 2024)

| Etapa | % Meta | Melhoria |
|---|---|---|
| Download do app | 100% | — |
| Inicia cadastro | 87% (+5pp) | Melhoria de comunicação pré-app store |
| Completa cadastro (4 telas) | 71% (+20pp) | Core da intervenção |
| Realiza primeira transação | 55% (+21pp) | First Value Fast |
| Retorna no D7 | 50% (+21pp) | Notificações contextuais + gamificação |
| Retorna no D30 | 41% (+20pp) | Meta de churn: 59% retenção D30 = churn 41% → 27% |

---

## 3. Features do Onboarding 2.0

### Feature 1: Onboarding em 4 Telas

**Tela 1 — Perfil em 60 segundos:** Nome, CPF, data de nascimento, e-mail. Documento e selfie removidos do fluxo inicial (migrados para verificação de identidade em background ou quando necessário para limite maior).

**Tela 2 — Qual é seu trabalho?:** Seleção do perfil gig (Motorista de app / Entregador / Freelancer / Outro autônomo). Personaliza toda a experiência subsequente.

**Tela 3 — Seu primeiro recebimento:** Instruções para compartilhar chave PIX com cliente/plataforma + botão "Compartilhar minha chave PIX". Foco em fazer o primeiro recebimento acontecer ainda no D0.

**Tela 4 — Boas-vindas personalizada:** Baseada no perfil selecionado: Motorista vê "Ative seu cashback em combustível"; Entregador vê "Antecipe seus recebíveis do iFood em 2 cliques"; Freelancer vê "Sua conta para receber projetos".

### Feature 2: Notificações Contextuais por Segmento

Sistema de notificações que substitui mensagens genéricas por mensagens baseadas em:
- Perfil do usuário (motorista/entregador/freelancer)
- Progresso real no onboarding (não assumir que o usuário está em um passo específico)
- Momento do dia (motoristas dirigem mais à noite — não notificar às 10h da manhã)
- Comportamento recente (7 dias sem login = mensagem diferente de 2 dias sem login)

**Exemplos de notificações segmentadas:**

| Segmento | Momento | Notificação Genérica (antes) | Notificação Contextual (depois) |
|---|---|---|---|
| Motorista | D2, sem transação | "Complete seu cadastro!" | "Rodrigo, ative seu cashback e economize até R$ 120/mês em combustível" |
| Entregadora | D1, após 1ª corrida | "Complete seu cadastro!" | "Bianca, você fez R$ 87 hoje. Quer antecipar agora? Receba em 10 segundos." |
| Freelancer | D3, sem login | "Complete seu cadastro!" | "Lucas, compartilhe sua chave PIX com seus clientes — leva 30 segundos." |

### Feature 3: Gamificação "Desbloqueie seu PagoMais"

Sistema de 5 marcos com recompensas reais:

| Marco | Ação | Recompensa |
|---|---|---|
| 🥉 Conta criada | Cadastro completo | Sem tarifa para sempre (já garantido, mas enfatizado) |
| 🥈 Primeiro recebimento | Recebe qualquer valor no PagoMais | R$ 5 de cashback no próximo combustível |
| 🥇 Primeira semana ativa | 3 transações na primeira semana | Limite de antecipação dobrado por 30 dias |
| 💎 Ativa antecipação | Usa antecipação de recebíveis pela primeira vez | Taxa de antecipação reduzida para 1,8% (vs. 2,5%) por 60 dias |
| 👑 PagoMais Completo | Completa todos os marcos | Acesso à fila prioritária de crédito + cashback extra de 0,5% por 3 meses |

---

## 4. User Stories com Critérios de Aceitação

### Épico: Onboarding Simplificado

**US-001:** Como novo usuário, quero criar minha conta em menos de 3 minutos, para começar a usar o app sem perder uma corrida esperando.

*Critérios de Aceitação:*
- [ ] Telas 1–4 completáveis em < 3 minutos em conexão 4G
- [ ] Campos auto-preenchidos quando possível (nome, CPF via Google/Apple ID)
- [ ] Progresso salvo automaticamente — se usuário sair, volta do mesmo ponto
- [ ] Sem upload de documento obrigatório para conta básica (limite R$ 2.000/mês sem KYC completo)
- [ ] Confirmação visual de conta criada com animação de celebração

**US-002:** Como motorista de app, quero que o app reconheça meu perfil e me mostre features relevantes desde o início, para não precisar explorar o app para encontrar o cashback em combustível.

*Critérios de Aceitação:*
- [ ] Seleção de perfil na tela 2 personaliza: tela de boas-vindas, ordem de features no home, notificações subsequentes
- [ ] Motorista vê cashback em combustível como primeira feature destacada
- [ ] Entregador vê antecipação de recebíveis como primeira feature destacada
- [ ] Freelancer vê chave PIX e compartilhamento como primeira feature destacada
- [ ] Personalização persistente — não reseta a cada login

**US-003:** Como novo usuário, quero ver claramente quanto falta para "desbloquear" cada benefício, para ter motivação para completar as ações.

*Critérios de Aceitação:*
- [ ] Barra de progresso visível no home (5 marcos)
- [ ] Cada marco não completado tem call-to-action claro e tempo estimado ("2 minutos")
- [ ] Recompensa de cada marco visível antes de completar o marco
- [ ] Animação e mensagem de celebração ao completar cada marco
- [ ] Push notification opcional quando está "perto" de desbloquear (ex: "Falta 1 transação!")

**US-004:** Como entregadora, quero receber uma notificação relevante para minha realidade quando fico inativa por 2 dias, para lembrar de usar o PagoMais.

*Critérios de Aceitação:*
- [ ] Sistema identifica perfil do usuário + tempo de inatividade
- [ ] Notificação enviada apenas se usuário não fez login em 48h
- [ ] Conteúdo personalizado por perfil (ver tabela de exemplos no PRD)
- [ ] Notificação não enviada entre 23h e 7h para todos os perfis
- [ ] Motoristas: não notificar entre 7h e 12h (geralmente dormem após turno noturno)
- [ ] Máximo 1 notificação de reativação a cada 3 dias (anti-spam)

**US-005:** Como usuário no onboarding, quero que meu progresso seja salvo se eu pausar o cadastro, para poder voltar exatamente onde parei sem perder o que já preencheu.

*Critérios de Aceitação:*
- [ ] Estado salvo localmente e no servidor após cada tela
- [ ] Ao reabrir o app, mostrar "Continue seu cadastro" com indicador de progresso
- [ ] Dados de CPF e e-mail não precisam ser reinseridos
- [ ] Progresso salvo por 30 dias (após isso, limpar por segurança)

*(20+ user stories completas estão no arquivo [`backlog/user_stories.md`](../backlog/user_stories.md))*

---

## 5. Dependências

| Dependência | Tipo | Prazo |
|---|---|---|
| Feature flag system (LaunchDarkly) | Infraestrutura | Já disponível |
| Segmentação de usuários por perfil gig | Analytics (Amplitude) | 2 semanas de implementação |
| Sistema de recompensas (cashback engine) | Backend | 3 semanas |
| Firebase Cloud Messaging — templates por segmento | Mobile | 1 semana |
| Aprovação jurídica das recompensas (sorteio ou promoção?) | Compliance | 2 semanas |

---

## 6. Métricas de Sucesso do Projeto

| Métrica | Baseline | Meta 90 dias |
|---|---|---|
| Churn D30 | 41% | 25% |
| Completion rate do onboarding | 51% | 71% |
| Tempo médio de onboarding | 11 min | < 4 min |
| Taxa de primeiro recebimento em D0–D3 | 18% | 40% |
| Open rate de notificações | 22% | 38% |
