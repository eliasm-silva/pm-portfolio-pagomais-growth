# PagoMais — Backlog de Growth: 30 User Stories

---

## Épico 1: Onboarding (8 histórias)

| ID | Título | História | Critérios de Aceitação | Prioridade |
|---|---|---|---|---|
| US-001 | Cadastro em 4 telas | Como novo usuário, quero me cadastrar em menos de 3 minutos sem upload de documento, para não abandonar no meio do processo. | 4 telas; sem selfie obrigatória; auto-preenchimento disponível; progresso salvo; tempo < 3 min | P0 |
| US-002 | Seleção de perfil gig | Como usuário, quero informar meu tipo de trabalho durante o cadastro, para que o app seja personalizado para minha realidade. | 4 opções claras; seleção personaliza boas-vindas, home e notificações; persistente | P0 |
| US-003 | PIX pronto no onboarding | Como motorista, quero que minha chave PIX já esteja configurada ao final do cadastro, para poder receber gorjetas no mesmo dia. | Chave PIX gerada automaticamente; compartilhável via WhatsApp, cópia ou QR; tela de confirmação | P0 |
| US-004 | Tela de boas-vindas personalizada | Como motorista, quero ver cashback em combustível na tela de boas-vindas, para saber imediatamente o que o PagoMais oferece para mim. | Conteúdo diferente por perfil; CTA de ativação da feature principal; 1 tela, não tutorial longo | P0 |
| US-005 | Retomada de cadastro | Como usuário que pausou o cadastro, quero continuar de onde parei, para não perder o progresso. | Progresso salvo por 30 dias; retomada automática ao abrir app; dados não apagados | P0 |
| US-006 | KYC progressivo | Como usuário, quero poder usar a conta básica sem enviar documentos, e só fazer o processo de verificação quando quiser aumentar meu limite. | Conta básica: limite R$ 2.000/mês sem KYC; KYC solicitado apenas ao atingir limite ou pedir crédito | P1 |
| US-007 | Social proof no cadastro | Como usuário em dúvida, quero ver quantos motoristas da minha cidade usam o PagoMais, para ter mais confiança para continuar. | Número de usuários na cidade aparece na tela 1; atualizado semanalmente; mínimo 50 para exibir | P1 |
| US-008 | Onboarding por indicação | Como usuário que veio por indicação, quero que o código de referral do amigo seja aplicado automaticamente, para não perder o bônus. | Link de referral captura código; código visível e confirmado antes de finalizar cadastro; bônus aplicado em D0 | P0 |

---

## Épico 2: Notificações (7 histórias)

| ID | Título | História | Critérios de Aceitação | Prioridade |
|---|---|---|---|---|
| US-009 | Notificação contextual D2 | Como motorista inativo no D2, quero receber uma notificação sobre cashback em combustível, não uma mensagem genérica. | Notificação enviada apenas se sem login em D2; conteúdo por perfil (motorista: cashback; entregador: antecipação; freelancer: PIX clientes) | P0 |
| US-010 | Notificação de antecipação disponível | Como entregadora, quero ser notificada quando tenho saldo disponível para antecipar e meu saldo estiver baixo, para aproveitar sem precisar lembrar de verificar. | Trigger: saldo em conta < R$ 50 E saldo antecipável > R$ 100; enviada entre 18h–22h (horário de uso de entregadores); máximo 1x/dia | P0 |
| US-011 | Notificação de cashback ganho | Como usuário, quero receber uma notificação quando ganhar cashback, para reforçar o valor do PagoMais. | Push imediato após cashback creditado; valor exato mencionado; deep link para tela de cashback | P0 |
| US-012 | Controle de frequência de notificações | Como usuário, quero controlar quantas notificações recebo, para não achar que o app é spam. | Opções: todas/importantes/só cashback/nenhuma; limite global de 2 notificações/dia aplicado mesmo se usuário escolher "todas" | P1 |
| US-013 | Notificação de milestone | Como usuário próximo de um marco, quero ser lembrado que estou perto, para ter motivação para completar. | Enviada quando falta 1 ação para o próximo marco; deep link direto para a ação necessária | P1 |
| US-014 | Resumo semanal personalizado | Como usuário, quero receber toda segunda-feira um resumo do que ganhei/economizei na semana anterior, para ter consciência do valor que estou recebendo. | Enviado toda segunda 8h–10h (fora do horário pico de corrida); conteúdo: ganhos, cashback, transações, milestone atual | P1 |
| US-015 | Notificação de reativação D7 | Como usuário que não acessa há 7 dias, quero receber uma notificação de reativação com uma oferta real, para ter um motivo concreto para voltar. | Enviada D7 de inatividade; oferece: cashback extra 0,5% por 7 dias OU taxa reduzida de antecipação; não repetir se usuário voltou | P0 |

---

## Épico 3: Gamificação (5 histórias)

| ID | Título | História | Critérios de Aceitação | Prioridade |
|---|---|---|---|---|
| US-016 | Barra de progresso de marcos | Como usuário, quero ver claramente quanto falta para desbloquear o próximo benefício, para ter motivação para completar. | Barra de progresso no home; 5 marcos visíveis; cada um com: ícone, nome, recompensa, status; CTA para completar | P0 |
| US-017 | Recompensa real por marco | Como usuário que completou um marco, quero receber uma recompensa real (cashback, taxa menor), para que a gamificação não seja só visual. | Recompensa creditada automaticamente em < 5 minutos após conclusão do marco; notificação de confirmação; histórico de recompensas acessível | P0 |
| US-018 | Celebração de marco | Como usuário, quero ver uma celebração animada quando completo um marco, para ter sensação de conquista. | Animação de confete/estrelas; mensagem personalizada; compartilhamento opcional para WhatsApp | P1 |
| US-019 | Marco: Primeiro Recebimento | Como usuário, quero desbloquear o Marco 2 assim que receber qualquer valor no PagoMais, para sentir progressão imediata. | Trigger: qualquer PIX recebido, qualquer valor; recompensa: R$ 5 de cashback; notificação imediata | P0 |
| US-020 | Marco: PagoMais Completo | Como usuário que completou todos os 5 marcos, quero receber acesso a benefícios VIP, para sentir que minha lealdade é reconhecida. | Marco 5 desbloqueado após completar 1, 2, 3, 4; recompensa: acesso prioritário a crédito + cashback extra 0,5% por 3 meses; badge especial no perfil | P1 |

---

## Épico 4: Referral (5 histórias)

| ID | Título | História | Critérios de Aceitação | Prioridade |
|---|---|---|---|---|
| US-021 | Compartilhar convite | Como usuário ativo, quero compartilhar meu link de indicação facilmente, para ganhar bônus quando amigos se cadastram. | Link único por usuário; compartilhável via WhatsApp, Instagram Stories, cópia; tracking de cliques e conversões visível no app | P0 |
| US-022 | Bônus de referral em tempo real | Como usuário que indicou alguém, quero ver quando o amigo se cadastrou e ativou a conta, para saber que meu bônus foi creditado. | Notificação quando indicado completa cadastro; notificação quando bônus é creditado; página "Minhas indicações" com status | P0 |
| US-023 | Bônus para indicado | Como usuário que foi indicado, quero ter um bônus especial por vir via indicação, para ter mais incentivo para ativar a conta. | Bônus aplicado automaticamente: R$ 15 de cashback após primeira transação; visível durante onboarding | P0 |
| US-024 | Referral em grupos de WhatsApp | Como motorista ativo, quero uma mensagem pré-formatada para enviar no grupo de motoristas, para recomendar o PagoMais sem precisar escrever. | Template de mensagem pronto para WhatsApp com link de referral; "Copiar mensagem" com um toque | P1 |
| US-025 | Leaderboard de referrals | Como usuário engajado, quero ver um ranking de quem mais indicou no meu bairro/cidade, para ter motivação competitiva. | Ranking semanal (top 10 locais); recompensa para top 3: cashback extra; privacidade: mostrar nome + cidade, não dados financeiros | P2 |

---

## Épico 5: Cross-sell (5 histórias)

| ID | Título | História | Critérios de Aceitação | Prioridade |
|---|---|---|---|---|
| US-026 | Oferta de crédito contextual | Como motorista que tem histórico de transações, quero receber uma oferta de crédito personalizada quando precisar, para ter acesso a capital sem ir ao banco. | Oferta aparece após 60 dias de histórico de transações; valor proposto baseado em histórico; aprovação em < 2 minutos; sem holerite necessário | P1 |
| US-027 | Cross-sell de antecipação para freelancers | Como freelancer que nunca usou antecipação, quero entender quando ela seria útil para mim, para usar no momento certo. | Se freelancer com projetos recebíveis: notificação contextual "Você tem R$ X a receber nos próximos 30 dias — quer antecipar?" | P1 |
| US-028 | Seguro de renda in-app | Como motorista, quero poder contratar um microsseguro de renda dentro do app, para ter proteção quando fico doente ou com o carro quebrado. | Fluxo de contratação em 3 telas; cobertura de R$ 800/mês por R$ 29,90/mês; acionamento via app | P2 |
| US-029 | Conta PJ para freelancers | Como freelancer que emitiu MEI, quero uma conta PJ integrada ao PagoMais, para separar pessoa física e jurídica. | Abertura de conta PJ dentro do app; vinculada ao CNPJ MEI; pix separado; relatório de receitas para IR | P2 |
| US-030 | Cashback em manutenção de veículo | Como motorista, quero cashback quando levo o carro para manutenção em oficinas parceiras, para reduzir o custo do maior gasto operacional. | Rede de 200+ oficinas parceiras; cashback de 3%; mapa com localização; pagamento direto via PagoMais | P2 |
