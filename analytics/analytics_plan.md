# PagoMais — Plano de Analytics de Onboarding

---

## 1. Eventos de Onboarding (30+ eventos)

### Grupo 1: Pré-Cadastro

| Evento | Propriedades |
|---|---|
| `app_installed` | `source`, `campaign_id`, `platform` (ios/android) |
| `app_opened_first_time` | `source`, `referral_code` |
| `signup_screen_viewed` | `variant` (teste A/B em andamento) |
| `signup_cta_clicked` | `button_text`, `screen_variant` |

### Grupo 2: Cadastro (Fluxo de 4 Telas)

| Evento | Propriedades |
|---|---|
| `onboarding_step1_viewed` | `step: "dados_pessoais"` |
| `onboarding_step1_completed` | `time_on_step_seconds`, `autofill_used` |
| `onboarding_step2_viewed` | `step: "perfil_gig"` |
| `gig_profile_selected` | `profile_type` (motorista/entregador/freelancer/outro) |
| `onboarding_step2_completed` | `profile_type`, `time_on_step_seconds` |
| `onboarding_step3_viewed` | `step: "primeiro_recebimento"`, `profile_type` |
| `pix_key_shared` | `share_method` (whatsapp/copiar/qr_code), `profile_type` |
| `onboarding_step3_skipped` | `profile_type`, `reason` |
| `onboarding_step3_completed` | `time_on_step_seconds` |
| `onboarding_step4_viewed` | `step: "boas_vindas"`, `personalized_content` |
| `onboarding_completed` | `total_time_seconds`, `profile_type`, `pix_shared` |
| `onboarding_abandoned` | `last_step`, `time_spent_seconds`, `profile_type` |
| `onboarding_resumed` | `step_resumed_from`, `days_since_start` |

### Grupo 3: Gamificação

| Evento | Propriedades |
|---|---|
| `milestone_viewed` | `milestone_id`, `milestone_name`, `status` (locked/in_progress/completed) |
| `milestone_completed` | `milestone_id`, `days_to_complete`, `reward_type` |
| `reward_claimed` | `reward_type`, `reward_value_brl` |
| `progress_bar_clicked` | `current_milestone`, `next_milestone` |
| `milestone_notification_opened` | `milestone_id`, `notification_type` |

### Grupo 4: Notificações

| Evento | Propriedades |
|---|---|
| `push_notification_sent` | `notification_id`, `template_id`, `segment`, `user_id` |
| `push_notification_delivered` | `notification_id`, `delivery_status` |
| `push_notification_opened` | `notification_id`, `template_id`, `segment`, `time_since_sent_minutes` |
| `push_notification_dismissed` | `notification_id`, `template_id` |
| `in_app_notification_viewed` | `notification_id`, `placement` |
| `notification_preferences_updated` | `old_settings`, `new_settings` |

### Grupo 5: Primeiras Transações

| Evento | Propriedades |
|---|---|
| `first_pix_received` | `amount_brl`, `days_since_onboarding`, `source_bank` |
| `first_pix_sent` | `amount_brl`, `days_since_onboarding` |
| `first_anticipation_viewed` | `available_amount_brl`, `days_since_onboarding` |
| `first_anticipation_completed` | `amount_brl`, `fee_brl`, `days_since_onboarding` |
| `first_cashback_earned` | `amount_brl`, `partner_name` |

---

## 2. Cohort Analysis Setup

### Cohorts de Aquisição

Agrupamos usuários pela semana de ativação. Para cada cohort, rastreamos:

- **Retenção semanal:** D7, D14, D30, D60, D90
- **Retenção por número de transações:** 1+, 3+, 5+, 10+ transações cumulativas
- **Cohort por canal:** orgânico vs. pago vs. referral
- **Cohort por perfil:** motorista vs. entregador vs. freelancer

### Baseline de Retenção (Pré-Onboarding 2.0)

| Cohort | D7 | D14 | D30 | D60 | D90 |
|---|---|---|---|---|---|
| Orgânico | 38% | 31% | 24% | 18% | 15% |
| Pago (Meta Ads) | 29% | 23% | 17% | 12% | 10% |
| Referral | 52% | 44% | 37% | 29% | 25% |
| **Média** | **35%** | **28%** | **21%** | **16%** | **13%** |

### Meta de Retenção (Pós-Onboarding 2.0)

| Cohort | D7 | D14 | D30 |
|---|---|---|---|
| Orgânico | 52% | 44% | 36% |
| Pago | 42% | 35% | 28% |
| Referral | 65% | 58% | 50% |
| **Média** | **50%** | **42%** | **35%** |

---

## 3. Segmentação para Experimentos

Para garantir que experimentos sejam comparáveis, segmentamos usuários por:

1. **Perfil gig** (motorista/entregador/freelancer)
2. **Cidade** (SP, RJ, BH, Fortaleza, outros)
3. **Canal de aquisição** (orgânico, referral, paid)
4. **Horário de cadastro** (manhã/tarde/noite — proxy para rotina)
5. **Versão do app** (Android/iOS)

Splits de experimento são sempre por `user_id` (não por sessão) para evitar contaminação de variante.
