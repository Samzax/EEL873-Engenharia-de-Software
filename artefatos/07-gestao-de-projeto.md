# 07 - Gestão de projeto (Escopo, EAP, Rede CPM, Cronograma e BAC)

Arquivos originais do Grupo K:
- [entregas-originais/grupo-k-planejamento-do-projeto.pdf](../entregas-originais/grupo-k-planejamento-do-projeto.pdf)
- [planilhas/3-cronograma-e-bac.xlsx](../planilhas/3-cronograma-e-bac.xlsx)

## 1. Descrição do escopo

Desenvolver uma versão demonstrável do aplicativo para que uma pessoa acompanhe, em um só lugar, entradas, saídas, saldo e compromissos financeiros de diferentes bancos.

Entregas do produto: cadastro e autenticação, conexão bancária autorizada, importação e armazenamento do histórico, lançamento manual de entradas e saídas, extrato consolidado e resumo mensal. A demonstração inclui contas, cartões e faturas, boletos em aberto, lançamentos futuros e títulos de investimento.

Limites e premissas: a integração tem a Pluggy como referência e usa ambiente de teste com dados fictícios. Se um tipo de dado não estiver disponível na API de teste, a demonstração usa uma resposta simulada identificada. Pagamentos, transferências, categorização e operação em produção ficam fora do escopo.

Critérios de aceitação: demonstrar duas conexões bancárias de teste, repetir a sincronização sem duplicar lançamentos e recuperar o histórico após novo login. Registrar manualmente uma entrada e uma saída, conferir os totais mensais contra a base de teste e exibir compromissos futuros separadamente das movimentações efetivadas.

## 2. Estrutura Analítica do Projeto (EAP)

| Código | Pacote de trabalho | Atividades | Descrição |
|---|---|---|---|
| 1.1 | Direção do projeto | A | Escopo e critérios de aceite acordados para a demonstração. |
| 1.2 | Projeto da solução | B, C | Fluxos, telas, modelo de dados e ambiente de teste preparados. |
| 1.3 | Integração bancária | D, F, G | Contrato da API, fluxo de autorização, sincronização e dados persistidos. |
| 1.4 | Aplicativo | E, H, I | Cadastro, autenticação, lançamento manual, extrato e resumo mensal. |
| 1.5 | Validação e entrega | J, K, L, M | Versão integrada, evidências de teste, guia e demonstração homologada. |

## 3. Diagrama de rede e tabela CPM

![Diagrama de rede CPM](../docs/assets/diagrama-rede-cpm.svg)

Prazo total: 20 dias úteis (30/11/2026 a 28/12/2026, segunda a sexta, excluindo 25/12).  
Caminhos críticos: `A -> C -> F -> G -> J -> K -> M` e `A -> D -> F -> G -> J -> K -> M`.

| ID | Atividade | Dias | Pred. | PDI | PDT | UDI | UDT | FT | FL | Início | Término | Crítica |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---|---|---|
| A | Planejar escopo e aceite | 2 | - | 1 | 2 | 1 | 2 | 0 | 0 | 30/11 | 01/12 | Sim |
| B | Desenhar fluxos e telas | 3 | A | 3 | 5 | 4 | 6 | 1 | 0 | 02/12 | 04/12 | - |
| C | Preparar modelo de dados e ambiente | 3 | A | 3 | 5 | 3 | 5 | 0 | 0 | 02/12 | 04/12 | Sim |
| D | Verificar cobertura e contrato da API | 3 | A | 3 | 5 | 3 | 5 | 0 | 0 | 02/12 | 04/12 | Sim |
| E | Implementar cadastro e autenticação | 3 | B, C | 6 | 8 | 7 | 9 | 1 | 0 | 07/12 | 09/12 | - |
| F | Implementar conexão e consentimento | 4 | C, D | 6 | 9 | 6 | 9 | 0 | 0 | 07/12 | 10/12 | Sim |
| G | Sincronizar e persistir dados bancários | 4 | F | 10 | 13 | 10 | 13 | 0 | 0 | 11/12 | 16/12 | Sim |
| H | Implementar registro manual | 3 | E | 9 | 11 | 11 | 13 | 2 | 2 | 10/12 | 14/12 | - |
| I | Construir extrato e resumo mensal | 4 | E | 9 | 12 | 10 | 13 | 1 | 1 | 10/12 | 15/12 | - |
| J | Integrar telas, fontes e totais | 2 | G, H, I | 14 | 15 | 14 | 15 | 0 | 0 | 17/12 | 18/12 | Sim |
| K | Testar fluxos, falhas e privacidade | 3 | J | 16 | 18 | 16 | 18 | 0 | 0 | 21/12 | 23/12 | Sim |
| L | Preparar guia e roteiro de demonstração | 2 | J | 16 | 17 | 17 | 18 | 1 | 1 | 21/12 | 22/12 | - |
| M | Homologar e entregar a versão | 2 | K, L | 19 | 20 | 19 | 20 | 0 | 0 | 24/12 | 28/12 | Sim |

Marcos: 01/12 (escopo fechado), 16/12 (dados bancários integrados), 28/12 (homologação final).

## 4. Recursos, orçamento e BAC

Tarifas por hora (premissas acadêmicas): Samuel R\$ 55, Nicolas R\$ 70, Daniel R\$ 65, Matheus R\$ 60.  
Esforço total: 223 h | Mão de obra: R\$ 14.160,00 | Serviços (nuvem): R\$ 120,00 | BAC: R\$ 14.280,00.

| ID | Atividade | Sam. (h) | Nic. (h) | Dan. (h) | Mat. (h) | Ferramenta / Serviço | Outros | Total |
|---|---|---:|---:|---:|---:|---|---:|---:|
| A | Planejar escopo e aceite | 8 | - | 4 | - | Quadro de tarefas | - | R\$ 700,00 |
| B | Desenhar fluxos e telas | - | - | - | 12 | Ferramenta de prototipação | - | R\$ 720,00 |
| C | Preparar modelo de dados e ambiente | - | - | 12 | - | Nuvem de teste (1 mês) | R\$ 120,00 | R\$ 900,00 |
| D | Verificar cobertura e contrato da API | - | 15 | - | - | Documentação e sandbox | - | R\$ 1.050,00 |
| E | Implementar cadastro e autenticação | - | - | 15 | 3 | Ambiente de teste compartilhado | - | R\$ 1.155,00 |
| F | Implementar conexão e consentimento | - | 20 | - | - | API de teste (acesso) | - | R\$ 1.400,00 |
| G | Sincronizar e persistir dados bancários | - | 20 | 8 | - | Banco de dados no ambiente de teste | - | R\$ 1.920,00 |
| H | Implementar registro manual | - | - | 9 | 3 | Ambiente de teste compartilhado | - | R\$ 765,00 |
| I | Construir extrato e resumo mensal | 4 | - | - | 16 | Base fictícia de validação | - | R\$ 1.180,00 |
| J | Integrar telas, fontes e totais | 4 | 4 | 6 | 8 | Ambiente de teste compartilhado | - | R\$ 1.370,00 |
| K | Testar fluxos, falhas e privacidade | 12 | 6 | 6 | 6 | Cenários de teste e dados fictícios | - | R\$ 1.830,00 |
| L | Preparar guia e roteiro de demonstração | 2 | - | - | 6 | Editor e repositório | - | R\$ 470,00 |
| M | Homologar e entregar a versão | 8 | 2 | - | 4 | Roteiro e ambiente de demonstração | - | R\$ 820,00 |
| Total | BAC planejado | 38 | 67 | 60 | 58 | - | R\$ 120,00 | R\$ 14.280,00 |
