# 02 - Partes interessadas

Planilha original entregue: [planilhas/1-partes-interessadas.xlsx](../planilhas/1-partes-interessadas.xlsx)  
Planilha com a aba de Histórias do Usuário: [planilhas/2-partes-e-historias-do-usuario.xlsx](../planilhas/2-partes-e-historias-do-usuario.xlsx)

## Classificação

Escalas usadas: Poder, Influência, Legitimidade, Urgência e Interesse (BAIXO, MÉDIO ou ALTO); Engajamento (DESCONHECE, RESISTENTE, NEUTRO, APÓIA ou LIDERA).

| Parte Interessada | Nome | Necessidades (What) | Motivações (Why) | Poder | Influência | Legitimidade | Urgência | Interesse | Engajamento |
|---|---|---|---|---|---|---|---|---|---|
| Usuário final | Carlos | Ver e registrar seus gastos e entradas e saber, em um só lugar, quanto deve, quanto gastou e quanto tem. | Organizar a vida financeira, acompanhar faturas e lançamentos futuros e não depender de vários aplicativos. | BAIXO | ALTO | ALTO | MÉDIO | ALTO | APÓIA |
| Desenvolvedor | Nicolas, Matheus, Daniel, Samuel | Construir e manter o aplicativo e a integração com a Pluggy (e, por meio dela, com os bancos). | Concluir o projeto da disciplina e fazer o produto funcionar. | ALTO | ALTO | ALTO | ALTO | ALTO | LIDERA |
| Provedor da API (Open Finance) | Pluggy | Fornecer a API que conecta o aplicativo aos bancos e padroniza os dados recebidos. | Ser remunerada pelo uso da API e ter mais aplicativos no seu ecossistema. | MÉDIO | MÉDIO | ALTO | BAIXO | MÉDIO | NEUTRO |
| Instituições financeiras (bancos) | - | Dar acesso aos dados das contas dos usuários por meio do Open Finance. | Cumprir a regulação e proteger os dados dos seus clientes. | ALTO | MÉDIO | ALTO | BAIXO | MÉDIO | NEUTRO |
| Suporte/atendimento ao usuário | - | Atender os usuários nas dúvidas e nos problemas de uso e de conexão. | Manter uma boa experiência do usuário e reduzir cancelamentos. | BAIXO | MÉDIO | ALTO | BAIXO | MÉDIO | APÓIA |

## Conduta por quadrante (Poder x Interesse)

| Quadrante | Partes envolvidas | Conduta no projeto |
|---|---|---|
| Gerenciar de perto (Alto Poder, Alto Interesse) | Equipe de desenvolvimento | Acompanhar o caminho crítico (integração Pluggy e persistência) e checar os critérios de aceite a cada entrega. |
| Manter satisfeito (Alto Poder, Médio Interesse) | Instituições financeiras | Seguir o fluxo de consentimento do Open Finance sem pedir nem guardar credenciais bancárias no aplicativo. |
| Manter informado (Baixo Poder, Alto Interesse) | Usuário final (Carlos) | Manter extrato, compromissos futuros e resumo mensal simples de ler e sem mistura entre saldo atual e contas a vencer. |
| Acompanhar (Médio/Baixo Poder, Médio Interesse) | Pluggy e suporte | Seguir o contrato do sandbox, sinalizar respostas simuladas e exibir mensagens de erro úteis para reconexão. |
