# Orça_IA-Obras
Sistema inteligente de captação e qualificação de orçamentos para construção civil utilizando Make, Gemini AI, Tally Forms e Google Sheets.
# 🏗️ OrçaIA Obras

Sistema inteligente de captação, qualificação e organização de solicitações de orçamento para construção civil utilizando Inteligência Artificial.

## 📌 Sobre o Projeto

O OrçaIA Obras foi desenvolvido para automatizar o processo inicial de atendimento de clientes interessados em reformas, construções e ampliações.

A solução utiliza formulários digitais, automação de processos e Inteligência Artificial para analisar as solicitações recebidas, organizar os dados e auxiliar na tomada de decisão.

---

## 🎯 Objetivo

Reduzir o tempo gasto na triagem de clientes e melhorar a organização dos pedidos de orçamento.

O sistema permite:

- Capturar solicitações automaticamente.
- Organizar informações dos clientes.
- Gerar análises utilizando IA.
- Classificar leads.
- Sugerir próximas ações.
- Registrar tudo em uma planilha centralizada.

---

## ⚙️ Tecnologias Utilizadas

- Tally Forms
- Make
- Google Gemini AI
- Google Sheets
- Gmail

---

## 🔄 Fluxo da Automação

```text
Cliente
   ↓
Tally Form
   ↓
Make
   ↓
Google Gemini AI
   ↓
Google Sheets
   ↓
Gmail
```

---

## 📋 Informações Coletadas

O formulário coleta:

- Nome
- Telefone
- E-mail
- Endereço da obra
- Tipo de serviço
- Metragem aproximada
- Prazo para início
- Descrição da necessidade
- Fotos da obra

---

## 🤖 Análise com Inteligência Artificial

O Google Gemini analisa os dados enviados pelo cliente e gera:

- Complexidade da obra
- Classificação do lead
- Resumo técnico da solicitação
- Próxima ação recomendada

### Exemplo

```json
{
  "complexidade": "Média",
  "classificacao": "Morno",
  "resumo": "Reforma de banheiro com troca de revestimentos e louças.",
  "proxima_acao": "Agendar visita técnica."
}
```

---

## 📊 Estrutura da Planilha

Campos armazenados:

| Campo |
|---------|
| Data |
| Nome |
| Telefone |
| E-mail |
| Endereço |
| Serviço |
| Metragem |
| Prazo |
| Descrição |
| Fotos |
| Origem |
| Status |
| Complexidade IA |
| Classificação |
| Resumo IA |
| Próxima Ação |

---

## 📧 Notificações

Após o processamento:

- Os dados são registrados na planilha.
- Um e-mail é enviado automaticamente contendo:
  - Resumo da solicitação.
  - Classificação do lead.
  - Próxima ação recomendada.

---

## 🚀 Melhorias Futuras

- Dashboard de indicadores.
- Lead Score (0 a 100).
- Integração com WhatsApp.
- Pré-orçamento automático.
- CRM para gestão de obras.
- Painel de acompanhamento de clientes.

---

## 📂 Estrutura do Projeto

```text
orcaia-obras/
│
├── README.md
├── docs/
│   ├── arquitetura.md
│   ├── prompts.md
│   └── fluxo.md
│
└── imagens/
    └── fluxo-automacao.png
```

---

## 👨‍💻 Autor

**Josileido Gomes**

Projeto desenvolvido como estudo prático de Inteligência Artificial, Automação Digital e aplicação de IA na Construção Civil.

---

## 📄 Licença

Projeto desenvolvido para fins educacionais e de demonstração de portfólio.

https://us2.make.com/public/shared-scenario/loL04plI1Gq/orca-ia-clientes
