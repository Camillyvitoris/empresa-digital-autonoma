# GUIA DE NOTION PARA PRODUTIVIDADE
## Como organizar sua vida e negócio com Notion

**Empresa Digital Autônoma — Novembro 2026**

---

## 1. O QUE É NOTION

Notion é um workspace all-in-one que combina:
- Notas e documentos
- Tabelas e bancos de dados
- Kanban e calendários
- Wikis e bases de conhecimento
- Gestão de projetos

**Por que usar:**
- Gratuito (plano pessoal)
- Flexível (adapta a qualquer necessidade)
- Colaborativo (equipe)
- Multiplataforma (web, desktop, mobile)

---

## 2. CONCEITOS BÁSICOS

### 2.1 Blocos
Tudo no Notion é um bloco:
- Texto, títulos, listas
- Imagens, vídeos, arquivos
- Tabelas, kanban, calendário
- Código, equações, embeds

### 2.2 Páginas
- Página = documento
- Páginas podem conter subpáginas
- Estrutura hierárquica (como pastas)

### 2.3 Bancos de dados (Databases)
- Tabela (como Excel)
- Kanban (como Trello)
- Calendário (como Google Calendar)
- Galeria (como Pinterest)
- Lista (simples)

### 2.4 Views (visualizações)
- Uma database pode ter múltiplas views
- Ex: Tabela + Kanban + Calendário da mesma base

---

## 3. 10 TEMPLATES ESSENCIAIS

### 3.1 CRM de Clientes
**Campos:** Nome, E-mail, Telefone, Status, Último contato, Valor, Notas
**View:** Tabela (lista) + Kanban (por status)
**Uso:** Gerenciar leads e clientes

### 3.2 Gestão de Projetos
**Campos:** Projeto, Status, Responsável, Prazo, Prioridade, Notas
**View:** Kanban (por status) + Calendário (por prazo)
**Uso:** Acompanhar projetos e tarefas

### 3.3 Calendário de Conteúdo
**Campos:** Título, Plataforma, Tipo, Data, Status, Link
**View:** Calendário (por data) + Tabela (lista)
**Uso:** Planejar e agendar posts

### 3.4 Controle Financeiro
**Campos:** Data, Tipo (receita/despesa), Categoria, Valor, Descrição
**View:** Tabela + Gráfico (receita vs despesa)
**Uso:** Controlar finanças pessoais/negócio

### 3.5 Base de Conhecimento (Wiki)
**Estrutura:** Páginas por tema (Marketing, Vendas, Operações, etc.)
**Uso:** Centralizar informações da empresa

### 3.6 Tracker de Hábitos
**Campos:** Hábito, Data, Concluído (checkbox)
**View:** Calendário (visualização mensal)
**Uso:** Acompanhar hábitos diários

### 3.7 Lista de Leitura
**Campos:** Título, Autor, Status (a ler/lendo/lido), Avaliação, Notas
**View:** Galeria (capas) + Tabela (lista)
**Uso:** Gerenciar livros e artigos

### 3.8 Planejador Semanal
**Estrutura:** 7 dias, cada um com tarefas prioritárias
**Uso:** Planejar a semana

### 3.9 CRM de Parcerias/Afiliados
**Campos:** Parceiro, Tipo, Status, Comissão, Último contato
**View:** Tabela + Kanban
**Uso:** Gerenciar afiliados e parcerias

### 3.10 Dashboard Pessoal
**Conteúdo:** Tarefas do dia, métricas, links rápidos, notas
**Uso:** Visão geral diária

---

## 4. FÓRMULAS ÚTEIS

### 4.1 Status de tarefa
```
if(prop("Status") == "Concluído", "✅", if(prop("Status") == "Em andamento", "🔄", "⏳"))
```

### 4.2 Dias restantes
```
dateBetween(prop("Prazo"), now(), "days")
```

### 4.3 Receita total
```
sum(prop("Valor"))
```

### 4.4 Progresso (%)
```
prop("Concluídas") / prop("Total") * 100
```

---

## 5. INTEGRAÇÕES

### 5.1 Notion + Google Calendar
- Sincronize datas do Notion com Google Calendar
- Use: 2sync.com ou Zapier

### 5.2 Notion + Gmail
- Envie e-mails do Notion
- Use: Zapier ou Make

### 5.3 Notion + Slack
- Notificações automáticas
- Use: Zapier ou Make

### 5.4 Notion + WhatsApp
- Envie mensagens do Notion
- Use: Z-API + Make

---

## 6. PLANO DE 7 DIAS

### Dia 1: Setup
- [ ] Criar conta no Notion
- [ ] Criar workspace
- [ ] Configurar sidebar (favoritos)
- [ ] Criar página "Home/Dashboard"

### Dia 2: Tarefas
- [ ] Criar database de tarefas
- [ ] Configurar views (Kanban + Calendário)
- [ ] Adicionar tarefas da semana

### Dia 3: CRM
- [ ] Criar database de clientes
- [ ] Configurar campos
- [ ] Adicionar 5 clientes/leads

### Dia 4: Conteúdo
- [ ] Criar database de conteúdo
- [ ] Configurar calendário editorial
- [ ] Adicionar posts da semana

### Dia 5: Finanças
- [ ] Criar database financeiro
- [ ] Configurar receitas e despesas
- [ ] Adicionar transações do mês

### Dia 6: Conhecimento
- [ ] Criar wiki da empresa
- [ ] Organizar por categorias
- [ ] Adicionar documentos importantes

### Dia 7: Revisão
- [ ] Revisar estrutura
- [ ] Ajustar views e filtros
- [ ] Planejar manutenção semanal

---

## 7. COMO MONETIZAR NOTION

### 7.1 Vender templates
- Crie templates no Notion
- Publique no Notion Marketplace
- Ou venda no Gumroad/Kiwify/Etsy
- Preço: R$ 9-49 por template

### 7.2 Serviço de setup
- Configure Notion para clientes
- Preço: R$ 200-800/setup
- Tempo: 2-5 dias

### 7.3 Consultoria
- Ensine a usar Notion
- Preço: R$ 100-300/hora

### 7.4 Curso
- Crie curso de Notion
- Preço: R$ 47-197

---

## 8. ERROS COMUNS

1. **Over-engineering** — comece simples, adicione depois
2. **Não usar** — template bonito mas não usado é inútil
3. **Muitas databases** — consolide em poucas
4. **Não revisar** — revise semanalmente
5. **Copiar templates sem adaptar** — personalize para sua realidade

---

## 9. COMO MONETIZAR ESTE GUIA

1. **Venda direta:** R$ 19-29
2. **Bônus:** Ofereça em outros produtos
3. **Serviço:** Setup de Notion (R$ 200-800)
4. **Lead magnet:** 3 templates grátis (versão simplificada)

---

*© 2026 Empresa Digital Autônoma*
*Uso pessoal permitido. Proibida revenda como produto próprio.*
