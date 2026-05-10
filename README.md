# sales-playbook-writer

Skill de **sales enablement** — ajuda a produzir conteúdo de playbook de vendas: battlecards, contornos de objeção, scripts de discovery, talk tracks (cold call, demo, follow-up, recap, close), case studies, e aplicação de frameworks de qualificação (BANT, MEDDIC, SPIN, Sandler).

## Estrutura

```
sales-playbook-writer/
├── SKILL.md                              ← roteador (sempre carregado)
├── README.md                             ← este arquivo
└── references/
    ├── battlecards.md                    ← análise competitiva aplicada
    ├── objection-handling.md             ← contorno de objeções
    ├── discovery-scripts.md              ← qualificação aplicando frameworks
    ├── talk-tracks.md                    ← scripts pra momentos específicos
    ├── case-studies.md                   ← estruturação de prova social
    └── sales-frameworks.md               ← reference cross-disciplina (BANT/SPIN/MEDDIC)
```

## Como funciona

`SKILL.md` é o roteador: identifica o tipo de pedido (battlecard / objeção / discovery / talk track / case) e carrega só a reference correspondente. Mantém contexto enxuto e entrega focada.

Princípios universais (capturar contexto antes de produzir, especificidade > sofisticação, sub-ICP é tudo, etc) ficam no `SKILL.md`.

Cada reference tem seu próprio framework, formato de saída obrigatório e princípios específicos.

## Quando essa skill dispara

Quando o usuário pede:
- "Escreva uma battlecard vs [concorrente]"
- "Como contornar a objeção '[X]'?"
- "Perguntas de discovery pra qualificar [perfil]"
- "Script de cold call pra [contexto]"
- "Talk track pra abertura/fechamento de demo"
- "Estruture esse case study"
- "Que framework usar pra [tipo de venda]?"

## Quando NÃO dispara

- Marketing copy (anúncios, landing pages, posts) → use `marketing-b2b-saas`
- Planejamento de campanha → use `marketing-b2b-saas`
- Análise de funil/CAC/LTV → use `marketing-b2b-saas`
- Conteúdo educacional pra cliente final → não é sales playbook

## Como ela se relaciona com `marketing-b2b-saas`

Skills irmãs, escopos complementares:

| Marketing | Sales Enablement |
|---|---|
| Audiência ampla, comunicação de massa | Conversa 1:1, contexto específico |
| Atrair → qualificar → converter (funil) | Qualificar → educar → fechar (ciclo de venda) |
| AIDA, PAS, FAB (frameworks de copy) | BANT, MEDDIC, SPIN, Sandler (frameworks de venda) |
| Cold email pra 1.000 leads | Cold call pra 1 prospect específico |
| Landing page / ad / post | Battlecard / talk track / discovery script |

Ambas podem ser instaladas juntas — Claude escolhe pelo contexto.

## Instalação

### Claude.ai (web/app)
1. Settings → Capabilities → Skills
2. Upload da pasta `sales-playbook-writer/` (ou empacote como `.zip`)

### Claude Code
```bash
# Global
cp -r sales-playbook-writer ~/.claude/skills/

# Via CLI universal
npx skills add caminho/para/sales-playbook-writer -g
```

### Via GitHub
```bash
npx skills add SEU-USUARIO/sales-playbook-writer -g
```

## Próximos passos pra evoluir

- **v1.1**: adicionar `references/email-sequences.md` (sequências de venda detalhadas — cold + nurture + reativação)
- **v1.2**: adicionar `references/proposal-writing.md` (estrutura de proposta comercial, RFP response)
- **v1.3**: adicionar `references/negotiation.md` (tática de negociação, ZOPA, BATNA)
- **v1.4**: scripts auxiliares (qualification-scorer, deal-health-checker)
- **v2**: skill irmã `customer-success-playbook` cobrindo onboarding, expansion, churn risk

## Calibragem

Os princípios e frameworks são gerais. Pra calibrar pro seu contexto específico:
- Crie variantes por sub-ICP nas referências (ex: nas battlecards, sempre indique "pra Iniciante / Generalista / Especialista")
- Adicione `references/seu-mercado-frameworks.md` se sua vertical tem frameworks específicos (ex: Method-of-the-Year em saúde, MEDDPICC++ em cybersecurity)
- Mantenha database de cases atualizada — referenciar caso específico via metadata (sub-ICP, vertical, dor)

## Uso recomendado com Project no Claude.ai

Esta skill funciona MUITO melhor combinada com um Project no Claude.ai que tenha:
- Contexto da empresa (briefing, posicionamento, ICP)
- Lista de concorrentes reais com pricing
- Cases reais já capturados
- Documentação do produto/oferta

Sem contexto do Project, a skill produz conteúdo bem estruturado mas genérico. Com contexto = conteúdo pronto pra usar em campo.
