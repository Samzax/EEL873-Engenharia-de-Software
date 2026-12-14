# 03 - Desejos das Partes Interessadas e MoSCoW

Desejos levantados a partir das partes interessadas do Grupo K, priorizados pelo método MoSCoW (Must, Should, Could, Won't).

| ID | Parte Interessada | Desejo | MoSCoW | Motivo da classificação |
|---|---|---|---|---|
| D01 | Usuário final (Carlos) | Conectar mais de um banco com autorização via Open Finance para puxar contas, cartões, faturas, boletos e investimentos. | Must | É a ideia central do aplicativo; sem isso o usuário volta a usar vários apps. |
| D02 | Usuário final (Carlos) | Ver um resumo mensal persistente com entradas, saídas, saldo e compromissos futuros separados das movimentações efetivadas. | Must | Responde direto quanto o usuário tem, gastou e deve sem misturar conta futura com saldo atual. |
| D03 | Usuário final (Carlos) | Registrar manualmente entradas e saídas (por exemplo, gastos em dinheiro) junto com o extrato dos bancos. | Must | Sem lançamento manual, gastos fora do banco ficam de fora do balanço mensal. |
| D04 | Instituições financeiras | Acesso aos dados só com consentimento explícito pelo Open Finance, sem o app pedir ou salvar senha do banco. | Must | Obrigação regulatória e de segurança básica para lidar com dados bancários. |
| D05 | Desenvolvedor (Grupo K) | Sincronização que não duplica lançamentos ao rodar de novo e aviso claro quando algum dado vier simulado no sandbox da Pluggy. | Must | Está direto nos critérios de aceite do planejamento do projeto. |
| D06 | Usuário final (Carlos) | Filtrar o extrato por mês, banco e tipo (entrada/saída) e olhar meses anteriores. | Should | Ajuda muito a conferir o histórico, mas não bloqueia o funcionamento básico. |
| D07 | Usuário final (Carlos) | Editar ou apagar lançamentos feitos manualmente. | Should | Importante para corrigir erro de digitação sem estragar o fechamento do mês. |
| D08 | Suporte ao usuário | Mensagens de erro claras quando a conexão bancária cair ou o consentimento vencer, com opção de reconectar. | Should | Evita chamados repetidos e facilita orientar o usuário. |
| D09 | Pluggy (API) | Seguir o fluxo padrão de conexão da API e não fazer requisições desnecessárias em loop. | Should | Mantém a integração estável dentro dos limites do serviço. |
| D10 | Usuário final (Carlos) | Destaque visual para boletos e faturas perto do vencimento. | Could | Útil no dia a dia, mas pode entrar depois da primeira versão. |
| D11 | Usuário final (Carlos) | Exportar o resumo mensal em CSV ou PDF. | Could | Bom extra para quem quer guardar o fechamento fora do app. |
| D12 | Usuário final (Carlos) | Pagar boletos, fazer Pix ou categorizar gastos automaticamente com IA dentro do app. | Won't | Ficou explicitamente fora do escopo desta versão demonstrável. |
