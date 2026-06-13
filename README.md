# Projeto 07 — Alerta de Vencimento de Obrigações Fiscais

> Automação de alertas preventivos para escritórios contábeis: nunca mais perder um prazo fiscal.

---

## Problema

Escritórios contábeis gerenciam dezenas de obrigações fiscais com prazos diferentes para múltiplos clientes. O controle manual via planilha ou memória falha — um prazo esquecido gera multa, prejuízo ao cliente e risco de perda do contrato.

## Solução

Fluxo automatizado que lê uma planilha de obrigações no Google Sheets, identifica vencimentos próximos (15, 7 e 1 dia) e envia alertas automáticos no Telegram para o responsável — sem IA generativa, lógica pura de datas.

## Stack

- **n8n** — orquestração do fluxo
- **Google Sheets** — base de dados das obrigações
- **Telegram Bot API** — canal de alertas

## Como Funciona

```
Schedule: todo dia às 8h
        ↓
Lê planilha de obrigações (Google Sheets)
        ↓
Filtra obrigações com vencimento em 15, 7 ou 1 dia
        ↓
Verifica duplicatas (já enviou alerta hoje?)
        ↓
Envia alerta no Telegram com nome, prazo e responsável
        ↓
Atualiza coluna "status" na planilha
```

## Estrutura da Planilha

| obrigacao | vencimento | responsavel | status | telegram_chat_id | ultimo_alerta |
|-----------|------------|-------------|--------|------------------|---------------|
| SPED Fiscal | 2024-02-15 | Ana Lima | pendente | -1001234567 | |
| DCTF | 2024-02-20 | Carlos Souza | pendente | -1001234567 | |
| GFIP | 2024-02-25 | Ana Lima | enviado | -1001234567 | 2024-02-18 |

[📥 Download da planilha modelo](docs/planilha-modelo.md)

## Resultado (dados fictícios — Escritório Modelo Contabilidade)

| Métrica | Antes | Depois |
|---------|-------|--------|
| Tempo gasto em controle de prazos/semana | ~3h | ~10 min |
| Multas por prazo esquecido (últimos 6 meses) | 2 ocorrências | 0 |
| Alertas enviados automaticamente | 0 | 100% das obrigações |

## Portfólio Completo

Documentação disponível em breve no Notion.

## Sobre

Desenvolvido por **Cauã Almeida** — Automação de processos para pequenas empresas.  
Ribeirão Preto/SP · [LinkedIn](https://linkedin.com/in/cauaalmeidacintra) · cauaalmeidacintra@gmail.com
