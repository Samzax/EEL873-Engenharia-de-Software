# 04 - Análise de valor (Pirâmides B2C e B2B)

Proposta de valor mapeada pelas pirâmides de Elementos de Valor da Bain & Company (B2C para o usuário final e B2B para os parceiros de Open Finance).

## Pirâmide B2C (Usuário final: Carlos)

| Camada | Elemento de valor | Justificativa no aplicativo |
|---|---|---|
| Funcional | Saves Time (Economiza tempo) | Substitui a rotina de abrir vários aplicativos bancários e copiar lançamentos para uma planilha no fim do mês. |
| Funcional | Simplifies (Simplifica) | Coloca conta corrente, cartão de crédito, boleto, investimento e gasto em dinheiro na mesma interface. |
| Funcional | Organizes (Organiza) | Separa o que já foi pago ou recebido dos compromissos futuros e agrupa o histórico mês a mês. |
| Funcional | Integrates (Integra) | Reúne instituições financeiras diferentes pelo Open Finance sem obrigar o usuário a concentrar tudo em um único banco. |
| Funcional | Informs (Informa) | Mostra diretamente quanto o usuário tem, quanto gastou no período e quanto ainda vence em faturas e boletos. |
| Funcional | Reduces Effort (Reduz esforço) | A importação automática elimina a digitação manual da maior parte das transações. |
| Emocional | Reduces Anxiety (Reduz ansiedade) | Enxergar faturas abertas e boletos futuros antes do vencimento diminui a incerteza sobre quanto sobra no mês. |

## Pirâmide B2B (Pluggy e instituições financeiras)

| Camada | Elemento de valor | Justificativa no aplicativo |
|---|---|---|
| Requisitos básicos | Regulatory Compliance | Opera somente sobre consentimento explícito no modelo Open Finance, sem pedir nem armazenar senhas bancárias. |
| Requisitos básicos | Data Security | Solicita permissão restrita à leitura dos dados financeiros e permite revogação da conexão pelo titular. |
| Funcional | Scalability / Revenue | Para a Pluggy, novos aplicativos conectados ampliam a base de conexões ativas e o uso dos planos pagos da API em produção. |
| Facilidade de negócio | Integration / Standardization | Consome o contrato padronizado da API com sincronização sob demanda e controle de duplicidade, evitando chamadas redundantes. |
| Facilidade de negócio | Transparency | Na versão de teste, separa claramente o que veio da API daquilo que usa resposta simulada, facilitando validação e suporte. |
