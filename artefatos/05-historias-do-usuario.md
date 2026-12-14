# 05 - Histórias do Usuário

Planilha com as duas abas (Aba 1: Partes Interessadas, Aba 2: Histórias do Usuário):  
[planilhas/2-partes-e-historias-do-usuario.xlsx](../planilhas/2-partes-e-historias-do-usuario.xlsx)

| ID | Épico | Papel (WHO) | Requisito (WHAT) | Motivo (WHY) | MoSCoW | Critérios de Aceitação |
|---|---|---|---|---|---|---|
| US-01 | Acesso e Conta | Usuário final (Carlos) | me cadastrar com e-mail e senha e fazer login | manter meu histórico salvo e acessar de novo quando voltar ao app | Must | Valida e-mail e senha; após sair e entrar de novo, os dados continuam salvos. |
| US-02 | Conexão Bancária | Usuário final (Carlos) | conectar minhas contas bancárias com autorização via Open Finance (Pluggy) | importar minhas informações financeiras automaticamente sem digitar tudo | Must | Permite conectar pelo menos dois bancos de teste após o consentimento. |
| US-03 | Conexão Bancária | Usuário final (Carlos) | ver quais bancos estão conectados e revogar o acesso quando quiser | manter controle sobre quais contas compartilham dados com o app | Must | Lista cada banco conectado, a última sincronização e o botão de desconectar. |
| US-04 | Sincronização | Usuário final (Carlos) | sincronizar contas, cartões, faturas, boletos abertos e títulos de investimento | acompanhar tudo em um só lugar | Must | Traz os tipos de dados disponíveis na API (ou marcados como simulados no ambiente de teste). |
| US-05 | Sincronização | Usuário final (Carlos) | que sincronizar de novo não duplique lançamentos já importados | evitar saldo ou gastos somados duas vezes | Must | Rodar a sincronização repetidas vezes mantém a mesma quantidade de itens e os mesmos totais. |
| US-06 | Lançamentos Manuais | Usuário final (Carlos) | cadastrar manualmente entradas e saídas (descrição, valor, data e status) | incluir gastos em dinheiro ou movimentações fora dos bancos conectados | Must | O item salvo aparece no extrato e entra na conta do resumo mensal. |
| US-07 | Lançamentos Manuais | Usuário final (Carlos) | editar ou apagar lançamentos que cadastrei manualmente | corrigir erros de digitação sem estragar o balanço | Should | Só permite editar/apagar itens manuais; os totais são recalculados na hora. |
| US-08 | Extrato | Usuário final (Carlos) | ver o extrato consolidado filtrando por mês, banco e tipo (entrada/saída) | conferir o que entrou e saiu sem abrir vários aplicativos | Must | Junta lançamentos dos bancos e manuais por data, com filtros funcionando. |
| US-09 | Compromissos Futuros | Usuário final (Carlos) | ver faturas abertas, boletos e lançamentos futuros separados das movimentações já efetivadas | saber quanto ainda vou pagar sem misturar com o saldo atual | Must | Faturas, boletos e agendamentos aparecem em área própria e não alteram o saldo efetivado. |
| US-10 | Resumo Mensal | Usuário final (Carlos) | ver um resumo mensal com total de entradas, saídas, saldo do mês, compromissos futuros e investimentos | montar meu balanço financeiro mensal em um só lugar | Must | Os totais batem exatamente com os lançamentos do mês e ficam salvos entre logins. |
| US-11 | Resumo Mensal | Usuário final (Carlos) | trocar o mês exibido no resumo mensal | comparar meses anteriores | Should | O seletor de mês carrega os dados persistidos daquele período. |
| US-12 | Integração | Desenvolvedor (Grupo K) | usar resposta simulada identificada quando algum dado não existir no sandbox da Pluggy | demonstrar todos os tipos de conta mesmo com limites do ambiente de teste | Must | Itens simulados aparecem marcados claramente como simulados. |
| US-13 | Segurança | Instituição financeira (Banco) | que o app use apenas consentimento Open Finance sem coletar nem guardar senha bancária | cumprir a regulação e proteger os dados do cliente | Must | Nenhuma senha de banco é pedida ou salva pelo sistema. |
| US-14 | Suporte | Suporte ao usuário | que o app mostre mensagens claras quando a conexão falhar ou o consentimento vencer | reduzir chamados repetidos e facilitar a reconexão | Should | Erro de API mostra aviso legível e opção de tentar de novo ou reconectar. |
| US-15 | Evolução | Usuário final (Carlos) | ver destaque em boletos e faturas perto do vencimento | evitar atrasos e juros | Could | Destaca compromissos com vencimento nos próximos 5 dias. |
