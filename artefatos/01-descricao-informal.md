# 01 - Descrição Informal do Projeto e 5W2H

Documento original entregue: [entregas-originais/descricao-informal-grupo-k.pdf](../entregas-originais/descricao-informal-grupo-k.pdf)

## Descrição informal

> Um aplicativo de controle financeiro pessoal, onde o usuário consegue registrar seus gastos (entradas e saídas) em um só lugar, pra saber quanto deve, quanto gastou, quanto tem. Com acesso a diversos bancos.
>
> O usuário se cadastra e conecta suas contas bancárias, o que já traz automaticamente cartões de crédito, boletos abertos, títulos de investimento e outros disponíveis com a devida autorização através do aplicativo do banco. Com isso, o aplicativo já inclui automaticamente valores de fatura e lançamentos futuros, além da possibilidade de inserção manual das transações.
>
> Por fim, o sistema é capaz de montar um resumo mensal com dados persistentes, permitindo a criação de um balanço financeiro em um só lugar, sem necessidade de qualquer aplicação adicional.

## 5W2H

| Pergunta | Resposta |
|---|---|
| **What (O quê)** | Aplicativo de controle financeiro pessoal que junta contas bancárias, cartões, faturas, boletos abertos, investimentos, lançamentos futuros e registros manuais em um resumo mensal persistente. |
| **Why (Por quê)** | Quem usa mais de um banco precisa abrir vários aplicativos ou montar planilha na mão para saber quanto tem, quanto gastou e quanto ainda vai vencer no mês. |
| **Where (Onde)** | Aplicação web (funciona em computador e celular) integrada a bancos via API de Open Finance (Pluggy). |
| **When (Quando)** | Cronograma base de 20 dias úteis (30/11/2026 a 28/12/2026), para entrega ao final de EEL873 (2026/2). |
| **Who (Quem)** | Grupo K (Nicolas, Matheus, Daniel e Samuel) desenvolvendo para o usuário final (Carlos), integrando com a Pluggy e os bancos. |
| **How (Como)** | Cadastro e login próprios, conexão bancária com consentimento via Pluggy (ambiente de teste com fallback simulado quando algum dado não existir na API), sincronização sem duplicatas, lançamento manual e cálculo do balanço mensal. |
| **How Much (Quanto)** | Orçamento planejado (BAC) de R\$ 14.280,00 (223 horas da equipe = R\$ 14.160,00 + R\$ 120,00 de hospedagem em nuvem de teste). |
