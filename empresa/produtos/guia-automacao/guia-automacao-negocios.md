# GUIA DE AUTOMAÇÃO PARA NEGÓCIOS
## Como automatizar tarefas com Make, Zapier e n8n (sem programar)

**Empresa Digital Autônoma — Novembro 2026**

---

## 1. O QUE É AUTOMAÇÃO

Automação é fazer o computador executar tarefas repetitivas por você.
Exemplo: quando alguém preenche um formulário no seu site, automaticamente:
- Envia e-mail de boas-vindas
- Adiciona ao CRM
- Notifica você no WhatsApp
- Agenda follow-up em 3 dias

**Tempo economizado:** 15-30 min por lead

---

## 2. FERRAMENTAS GRATUITAS

| Ferramenta | Grátis? | Melhor para | Link |
|------------|---------|-------------|------|
| Make (Integromat) | 1000 ops/mês | Fluxos complexos | make.com |
| Zapier | 100 tasks/mês | Simplicidade | zapier.com |
| n8n | Self-hosted grátis | Controle total | n8n.io |
| IFTTT | Limitado | Automações simples | ifttt.com |

**Recomendação:** Comece com Make (mais generoso no plano grátis).

---

## 3. 10 AUTOMAÇÕES ESSENCIAIS

### Automação 1: Novo lead → E-mail + CRM + WhatsApp

**Gatilho:** Formulário preenchido (Google Forms / Typeform)
**Ações:**
1. Enviar e-mail de boas-vindas (Gmail)
2. Adicionar ao Google Sheets (CRM)
3. Enviar mensagem no WhatsApp (via API ou ManyChat)
4. Criar tarefa de follow-up (Google Tasks)

**Tempo economizado:** 15 min/lead

### Automação 2: Novo seguidor Instagram → DM automática

**Gatilho:** Novo seguidor (via ManyChat)
**Ações:**
1. Enviar DM de boas-vindas
2. Oferecer lead magnet (link)
3. Adicionar à lista de e-mail

**Tempo economizado:** 5 min/seguir

### Automação 3: Venda confirmada → Entrega + Agradecimento

**Gatilho:** Pagamento confirmado (Kiwify/Hotmart)
**Ações:**
1. Enviar e-mail com link de download
2. Enviar mensagem de agradecimento (WhatsApp)
3. Adicionar à lista de clientes (Google Sheets)
4. Agendar follow-up em 7 dias

**Tempo economizado:** 10 min/venda

### Automação 4: Novo comentário → Resposta automática

**Gatilho:** Novo comentário no Instagram (via ManyChat)
**Ações:**
1. Responder com mensagem padrão
2. Se contém palavra-chave → enviar DM
3. Registrar no Google Sheets

**Tempo economizado:** 5 min/comentário

### Automação 5: Publicação de conteúdo → Multi-plataforma

**Gatilho:** Novo post no Instagram
**Ações:**
1. Repostar no Facebook
2. Criar tweet com link
3. Adicionar ao Pinterest
4. Enviar para newsletter

**Tempo economizado:** 20 min/post

### Automação 6: Agendamento de reunião → Lembrete

**Gatilho:** Novo agendamento (Calendly)
**Ações:**
1. Enviar e-mail de confirmação
2. Criar evento no Google Calendar
3. Enviar lembrete 1h antes (WhatsApp)
4. Enviar lembrete 24h antes (e-mail)

**Tempo economizado:** 10 min/reunião

### Automação 7: Backup automático de dados

**Gatilho:** Diário (cron)
**Ações:**
1. Copiar Google Sheets para backup
2. Enviar resumo por e-mail
3. Alertar se houver erro

**Tempo economizado:** 15 min/dia

### Automação 8: Monitoramento de menções

**Gatilho:** Nova menção no Twitter/Instagram
**Ações:**
1. Registrar no Google Sheets
2. Notificar no Slack/WhatsApp
3. Se negativa → criar tarefa de resposta

**Tempo economizado:** 10 min/dia

### Automação 9: Relatório semanal automático

**Gatilho:** Toda segunda-feira (cron)
**Ações:**
1. Buscar métricas da semana (Google Analytics, Instagram)
2. Gerar resumo
3. Enviar por e-mail

**Tempo economizado:** 30 min/semana

### Automação 10: Follow-up automático (3 dias)

**Gatilho:** Lead não respondeu em 3 dias
**Ações:**
1. Enviar e-mail de follow-up
2. Enviar mensagem no WhatsApp
3. Se não responder em +3 dias → marcar como "frio"

**Tempo economizado:** 5 min/lead

---

## 4. COMO CRIAR SUA PRIMEIRA AUTOMAÇÃO (Make)

### Passo 1: Criar conta
1. Acesse make.com
2. Crie conta gratuita
3. Verifique e-mail

### Passo 2: Criar cenário
1. Clique em "Create a new scenario"
2. Clique no "+" para adicionar módulo
3. Escolha o app (ex: Google Forms)
4. Selecione o gatilho (ex: "Watch responses")
5. Conecte sua conta Google

### Passo 3: Adicionar ações
1. Clique no "+" após o gatilho
2. Escolha o app (ex: Gmail)
3. Selecione a ação (ex: "Send an email")
4. Configure o e-mail (para, assunto, corpo)
5. Use variáveis do gatilho (ex: {{nome}}, {{email}})

### Passo 4: Testar
1. Clique em "Run once"
2. Preencha o formulário de teste
3. Verifique se o e-mail foi enviado

### Passo 5: Ativar
1. Clique em "ON" (switch)
2. A automação agora roda automaticamente

---

## 5. TEMPLATES DE AUTOMAÇÃO (Make)

### Template A: Lead → CRM + E-mail

```
Gatilho: Google Forms (novo formulário)
  ↓
Ação 1: Google Sheets (adicionar linha)
  ↓
Ação 2: Gmail (enviar e-mail)
  ↓
Ação 3: Google Tasks (criar tarefa follow-up)
```

### Template B: Venda → Entrega + Agradecimento

```
Gatilho: Webhook (Kiwify/Hotmart)
  ↓
Ação 1: Gmail (enviar link de download)
  ↓
Ação 2: Google Sheets (registrar venda)
  ↓
Ação 3: HTTP (enviar WhatsApp via API)
```

### Template C: Conteúdo → Multi-plataforma

```
Gatilho: RSS (novo post no blog)
  ↓
Ação 1: Twitter (tweet com link)
  ↓
Ação 2: Facebook (post com link)
  ↓
Ação 3: Pinterest (criar pin)
```

---

## 6. INTEGRAÇÕES MAIS ÚTEIS

| De | Para | Uso |
|----|------|-----|
| Google Forms | Gmail | E-mail automático |
| Google Forms | Google Sheets | CRM |
| Calendly | Google Calendar | Agendamento |
| Calendly | Gmail | Confirmação |
| Instagram | Google Sheets | Registro de leads |
| Kiwify/Hotmart | Gmail | Entrega de produto |
| Typeform | Mailchimp | Lista de e-mail |
| Webhook | WhatsApp API | Notificação |

---

## 7. CUSTOS E LIMITES

### Make (plano grátis)
- 1000 operações/mês
- Cenários ilimitados
- Módulos ilimitados
- Suficiente para 10-20 leads/dia

### Zapier (plano grátis)
- 100 tasks/mês
- 5 Zaps
- Suficiente para 3-5 leads/dia

### n8n (self-hosted)
- Ilimitado (se hospedar no seu servidor)
- Requer conhecimento técnico
- Grátis (custo de servidor ~$5/mês)

---

## 8. ERROS COMUNS

### Erro 1: Não testar antes de ativar
**Solução:** Sempre teste com dados reais antes de ativar.

### Erro 2: Loops infinitos
**Solução:** Use filtros para evitar que a automação se dispare a si mesma.

### Erro 3: Dados sensíveis
**Solução:** Nunca passe senhas ou dados de cartão por automação.

### Erro 4: Muitas automações de uma vez
**Solução:** Comece com 1, teste bem, depois adicione mais.

---

## 9. PLANO DE IMPLEMENTAÇÃO (7 dias)

### Dia 1: Fundação
- [ ] Criar conta no Make
- [ ] Conectar Google (Gmail, Sheets, Forms)
- [ ] Testar 1 automação simples

### Dia 2: Leads
- [ ] Criar formulário de contato
- [ ] Automatizar: formulário → e-mail + Sheets
- [ ] Testar com 3 envios

### Dia 3: Vendas
- [ ] Conectar Kiwify/Hotmart (webhook)
- [ ] Automatizar: venda → entrega + registro
- [ ] Testar com compra de teste

### Dia 4: Atendimento
- [ ] Conectar Instagram (via ManyChat)
- [ ] Automatizar: comentário → resposta
- [ ] Testar com 5 comentários

### Dia 5: Conteúdo
- [ ] Automatizar: post → multi-plataforma
- [ ] Testar com 1 post

### Dia 6: Relatórios
- [ ] Criar relatório semanal automático
- [ ] Testar envio

### Dia 7: Revisão
- [ ] Revisar todas as automações
- [ ] Corrigir erros
- [ ] Documentar fluxos

---

## 10. COMO MONETIZAR ESTE GUIA

1. **Venda direta:** R$ 29-49 (Gumroad/Kiwify)
2. **Bônus:** Ofereça como bônus em outros produtos
3. **Serviço:** Configure automações para clientes (R$ 200-500/setup)
4. **Lead magnet:** Versão gratuita (3 automações) para capturar e-mails

---

*© 2026 Empresa Digital Autônoma*
*Uso pessoal permitido. Proibida revenda como produto próprio.*
