# Planilha Modelo — Obrigações Fiscais

## Como usar

1. Crie uma cópia da planilha modelo no Google Sheets
2. Preencha com as obrigações reais do escritório
3. Compartilhe com a service account do Google (e-mail da credencial JSON)
4. Cole o ID da planilha na variável `SPREADSHEET_ID` do n8n

## Colunas

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `obrigacao` | Texto | Nome da obrigação (ex: SPED Fiscal, DCTF, GFIP) |
| `vencimento` | Data (YYYY-MM-DD) | Data de vencimento |
| `responsavel` | Texto | Nome do responsável pelo envio |
| `status` | Texto | `pendente` ou `enviado` |
| `telegram_chat_id` | Número | ID do chat/grupo do Telegram para receber o alerta |
| `ultimo_alerta` | Data (YYYY-MM-DD) | Preenchido automaticamente pelo fluxo |

## Dados de Exemplo (fictícios)

```
obrigacao         | vencimento  | responsavel  | status   | telegram_chat_id | ultimo_alerta
SPED Fiscal       | 2024-02-15  | Ana Lima     | pendente | -1001234567      |
DCTF Mensal       | 2024-02-20  | Carlos Souza | pendente | -1001234567      |
GFIP              | 2024-02-25  | Ana Lima     | pendente | -1001234567      |
ECF               | 2024-03-31  | Carlos Souza | pendente | -1001234567      |
EFD Contribuições | 2024-02-15  | Ana Lima     | pendente | -1001234567      |
```

## Obrigações Comuns para Incluir

- SPED Fiscal (EFD ICMS/IPI)
- SPED Contribuições (EFD PIS/COFINS)
- ECF (Escrituração Contábil Fiscal)
- DCTF Mensal
- GFIP/SEFIP
- GPS (Guia da Previdência Social)
- DARF (vários impostos)
- DIRF (anual)
- RAIS (anual)
