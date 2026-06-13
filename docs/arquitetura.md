# Arquitetura Técnica — Projeto 07

## Fluxo n8n

### Nós utilizados

| Nó | Tipo | Função |
|----|------|--------|
| Schedule Trigger | Trigger | Dispara todo dia às 8h |
| Google Sheets Read | Action | Lê todas as obrigações da planilha |
| Code (JS) | Transform | Filtra por vencimento em 15/7/1 dia e verifica duplicata |
| IF | Lógica | Só prossegue se há obrigações a alertar |
| Telegram Send | Action | Envia mensagem formatada ao responsável |
| Google Sheets Update | Action | Atualiza `status` e `ultimo_alerta` na planilha |

### Lógica de Filtro (JavaScript)

```javascript
const hoje = new Date();
hoje.setHours(0, 0, 0, 0);

const diasAlerta = [15, 7, 1];

return items.filter(item => {
  const vencimento = new Date(item.json.vencimento);
  vencimento.setHours(0, 0, 0, 0);
  
  const diffDias = Math.round((vencimento - hoje) / (1000 * 60 * 60 * 24));
  
  // Verifica se é um dia de alerta
  if (!diasAlerta.includes(diffDias)) return false;
  
  // Verifica duplicata: não alerta se já enviou hoje
  const ultimoAlerta = item.json.ultimo_alerta 
    ? new Date(item.json.ultimo_alerta) 
    : null;
  
  if (ultimoAlerta) {
    ultimoAlerta.setHours(0, 0, 0, 0);
    if (ultimoAlerta.getTime() === hoje.getTime()) return false;
  }
  
  return true;
});
```

### Formato da Mensagem Telegram

```
⚠️ ALERTA DE PRAZO FISCAL

📋 Obrigação: SPED Fiscal
📅 Vencimento: 15/02/2024 (em 7 dias)
👤 Responsável: Ana Lima

Acesse a planilha para atualizar o status.
```

## Variáveis de Ambiente Necessárias

```env
TELEGRAM_BOT_TOKEN=          # Token do BotFather
GOOGLE_SHEETS_CREDENTIALS=  # JSON da service account
SPREADSHEET_ID=              # ID da planilha de obrigações
```

> Nenhuma dessas variáveis está neste repositório. Use sempre .env local ou variáveis do Railway.

## Controle de Duplicatas

A coluna `ultimo_alerta` na planilha registra a data do último envio. O nó Code verifica se já enviou alerta hoje para aquela obrigação — se sim, pula. Isso evita múltiplos alertas no mesmo dia caso o fluxo seja executado mais de uma vez.
