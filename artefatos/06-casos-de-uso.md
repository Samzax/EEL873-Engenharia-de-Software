# 06 - Casos de Uso

Diagrama de casos de uso do sistema e 4 narrativas completas (uma por integrante do Grupo K), seguindo a estrutura das aulas de Casos de Uso (Narrativa).

## 1. Diagrama de Casos de Uso

![Diagrama de Casos de Uso](../docs/assets/diagrama-casos-de-uso.svg)

## 2. Lista de Casos de Uso

| ID | Caso de Uso | Atores | Resumo | Detalhamento |
|---|---|---|---|---|
| UC01 | Cadastrar e Autenticar Usuário | Usuário Final | Criação de conta com e-mail/senha, login e logout mantendo os dados salvos. | Breve |
| UC02 | Conectar Conta Bancária (Pluggy) | Usuário Final, API Pluggy, Bancos | Fluxo de consentimento Open Finance para vincular bancos ao usuário. | Completo (Nicolas) |
| UC03 | Sincronizar e Persistir Dados Bancários | Usuário Final, API Pluggy, Bancos | Importa contas, cartões, faturas, boletos, lançamentos futuros e investimentos sem duplicar registros. | Completo (Samuel) |
| UC04 | Registrar Lançamento Manual | Usuário Final | Permite cadastrar, editar ou excluir entradas e saídas manuais. | Completo (Daniel) |
| UC05 | Consultar Extrato Consolidado | Usuário Final | Lista movimentações bancárias e manuais com filtro por mês, banco e tipo. | Breve |
| UC06 | Acompanhar Faturas, Boletos e Futuros | Usuário Final | Mostra faturas abertas, boletos e lançamentos futuros separados das movimentações efetivadas. | Breve |
| UC07 | Gerar Resumo e Balanço Mensal | Usuário Final | Calcula e exibe o balanço mensal (entradas, saídas, saldo, compromissos futuros e investimentos). | Completo (Matheus) |
| UC08 | Gerenciar Consentimentos Bancários | Usuário Final, API Pluggy | Consulta status das conexões, renova consentimento expirado ou desconecta um banco. | Breve |
| UC09 | Tratar Falha / Fallback Simulado da API | API Pluggy | Estende UC03 quando a API de teste não retorna algum tipo de dado ou falha, usando resposta simulada identificada. | Breve |
| UC10 | Prestar Suporte a Conexões e Uso | Suporte ao Usuário | Ajuda o usuário em dúvidas ou falhas de conexão usando as mensagens de erro do app. | Breve |

---

## 3. Narrativas Completas (1 por integrante)

### UC02 - Conectar Conta Bancária via Open Finance (Pluggy)
- **Responsável:** Nicolas Juliano Tavares Campos
- **Atores:** Usuário Final - Carlos (primário); API Open Finance - Pluggy (secundário); Instituição Financeira - Banco (secundário).
- **Gatilho:** Usuário clica em "Conectar banco" na tela de conexões bancárias.
- **Interessados:** Usuário Final, Instituições Financeiras, Pluggy e equipe de desenvolvimento.
- **Pré-condições:** Usuário logado no aplicativo (UC01) e ambiente de teste da Pluggy configurado.
- **Pós-condições de sucesso:** Conexão salva com status ativa e `itemId` vinculado ao usuário (sem senha bancária), disparando a primeira sincronização (UC03).

**Fluxo Principal**
1. O Usuário acessa "Conexões Bancárias" e seleciona "Conectar banco".
2. O Sistema pede à API Pluggy um token temporário de conexão (*Connect Token*).
3. A API Pluggy retorna o token e a lista de bancos disponíveis.
4. O Sistema mostra a lista de bancos ao Usuário.
5. O Usuário escolhe o banco que quer conectar.
6. O Sistema informa os dados que serão lidos (contas, cartões, faturas, boletos e investimentos, somente leitura) e direciona o Usuário para autorizar no Banco via Pluggy.
7. O Usuário confirma a autorização no ambiente do Banco.
8. O Banco valida o consentimento e avisa a API Pluggy.
9. A API Pluggy devolve o `itemId` autorizado ao Sistema.
10. O Sistema salva a conexão, confirma na tela e chama `UC03 - Sincronizar e Persistir Dados Bancários`.

**Fluxos Alternativos**
- **2a. API Pluggy indisponível ou timeout:**
  - 2a.1. O Sistema registra o erro e avisa que o serviço está indisponível no momento.
  - 2a.2. O Sistema permite tentar de novo ou usar o modo simulado de demonstração.
  - 2a.3. Se o Usuário cancelar, o caso de uso termina sem salvar conexão.
- **5a. Banco já conectado pelo mesmo usuário:**
  - 5a.1. O Sistema detecta a conexão existente e pergunta se o Usuário quer apenas sincronizar (UC03).
  - 5a.2. Caso aceite, redireciona para UC03 e encerra.
- **7a. Usuário cancela ou recusa o consentimento no banco:**
  - 7a.1. O Banco interrompe a autorização e retorna o cancelamento via Pluggy.
  - 7a.2. O Sistema avisa que nenhuma conta foi vinculada e volta para a tela de conexões.

**Requisitos Especiais:** Não coletar nem armazenar senha bancária; toda comunicação via HTTPS.  
**Frequência:** Baixa (na configuração inicial e quando algum consentimento expirar).  
**Questões em aberto:** Prazo de validade padrão do consentimento em produção (90 ou 180 dias).

---

### UC03 - Sincronizar e Persistir Dados Bancários
- **Responsável:** Samuel Vitor Pedro e Araujo
- **Atores:** Usuário Final - Carlos (primário); API Open Finance - Pluggy (secundário); Instituição Financeira - Banco (secundário).
- **Gatilho:** Conclusão de UC02 ou clique do Usuário em "Sincronizar bancos".
- **Interessados:** Usuário Final, equipe de desenvolvimento e suporte.
- **Pré-condições:** Usuário logado e pelo menos uma conexão bancária ativa (UC02).
- **Pós-condições de sucesso:** Contas, transações efetivadas, faturas, boletos, lançamentos futuros e investimentos salvos na base sem duplicatas, com data/hora da última sincronização atualizada.

**Fluxo Principal**
1. O Usuário clica em "Sincronizar bancos" (ou o Sistema dispara ao terminar UC02).
2. O Sistema busca as conexões ativas do Usuário.
3. Para cada conexão, o Sistema solicita à API Pluggy contas, transações, cartões/faturas, boletos, lançamentos futuros e investimentos.
4. A API Pluggy consulta o Banco e devolve os registros com um identificador externo único (`externalId`).
5. O Sistema separa movimentações efetivadas, compromissos futuros e investimentos.
6. O Sistema verifica cada `externalId` na base: grava apenas registros novos e atualiza registros alterados, sem duplicar nada.
7. O Sistema atualiza a data/hora da última sincronização de cada banco.
8. O Sistema recalcula os totais e informa quantos registros novos foram trazidos.

**Fluxos Alternativos**
- **4a. Tipo de dado indisponível no sandbox (estende via UC09):**
  - 4a.1. O Sistema percebe que um recurso (ex.: boletos abertos) não veio da API de teste.
  - 4a.2. O Sistema carrega a resposta simulada e marca esses itens como `Simulado (teste)`.
  - 4a.3. Retorna ao passo 5.
- **4b. Consentimento expirado ou revogado no banco:**
  - 4b.1. A API Pluggy retorna erro de autorização para aquele banco.
  - 4b.2. O Sistema marca a conexão como pendente de reconexão, mantém o histórico já salvo e mostra o botão de reconectar (UC08).
  - 4b.3. Segue sincronizando os outros bancos normalmente.
- **6a. Sincronização repetida sem novidades:**
  - 6a.1. Todos os `externalId` já existem na base.
  - 6a.2. Nenhum item duplicado é criado; o Sistema atualiza o horário e informa que já está tudo atualizado (0 novos).

**Requisitos Especiais:** Sincronização idempotente (repetir não muda os totais); falha em um banco não pode travar os demais.  
**Frequência:** Alta (várias vezes por semana).  
**Questões em aberto:** Quantos meses de histórico trazer na primeira sincronização (3 meses ou 12 meses).

---

### UC04 - Registrar Lançamento Manual (Entrada ou Saída)
- **Responsável:** Daniel Emílio Kubrusly Provenzano
- **Atores:** Usuário Final - Carlos (primário).
- **Gatilho:** Usuário clica em "Novo lançamento manual".
- **Interessados:** Usuário Final e equipe de desenvolvimento.
- **Pré-condições:** Usuário logado no aplicativo (UC01).
- **Pós-condições de sucesso:** Lançamento salvo na base com origem manual, exibido no extrato (UC05) ou compromissos futuros (UC06) e somado no resumo mensal (UC07).

**Fluxo Principal**
1. O Usuário acessa o formulário de lançamento manual.
2. O Sistema apresenta os campos: tipo (Entrada ou Saída), status (Efetivado ou Compromisso futuro), descrição, valor e data.
3. O Usuário preenche os campos e clica em "Salvar lançamento".
4. O Sistema valida se a descrição está preenchida, se o valor é maior que zero e se a data é válida.
5. O Sistema grava o lançamento marcado com origem `Manual`.
6. O Sistema atualiza a listagem e recalcula os totais do mês correspondente.
7. O Sistema exibe confirmação na tela.

**Fluxos Alternativos**
- **4a. Campo obrigatório vazio ou valor menor ou igual a zero:**
  - 4a.1. O Sistema avisa qual campo precisa de correção, mantendo o restante preenchido.
  - 4a.2. Retorna ao passo 3.
- **3a. Usuário edita ou exclui um lançamento manual existente:**
  - 3a.1. No extrato ou na lista de futuros, o Usuário escolhe editar ou excluir um item `Manual`.
  - 3a.2. O Sistema aplica a mudança/remoção, recalcula os totais do mês e encerra.
- **3b. Tentativa de alterar lançamento vindo do banco:**
  - 3b.1. Lançamentos importados via Open Finance ficam como somente leitura para bater com o extrato real do banco.

**Requisitos Especiais:** Persistir imediatamente para continuar disponível após logout e novo login.  
**Frequência:** Média/alta (diária ou semanal).  
**Questões em aberto:** Suporte futuro a anexar foto de comprovante ou escolher categoria.

---

### UC07 - Gerar Resumo e Balanço Mensal
- **Responsável:** Matheus da Silva Conceição
- **Atores:** Usuário Final - Carlos (primário).
- **Gatilho:** Usuário abre a aba "Resumo Mensal" ou muda o mês selecionado.
- **Interessados:** Usuário Final e equipe de desenvolvimento.
- **Pré-condições:** Usuário logado no aplicativo (UC01).
- **Pós-condições de sucesso:** Totais do mês selecionado calculados e exibidos, separando o que já foi efetivado dos compromissos futuros e mostrando os investimentos.

**Fluxo Principal**
1. O Usuário abre "Resumo Mensal" ou escolhe um mês no seletor.
2. O Sistema busca na base todas as movimentações efetivadas, compromissos futuros e títulos de investimento daquele mês.
3. O Sistema soma:
   - Total de entradas efetivadas;
   - Total de saídas efetivadas;
   - Saldo do mês (entradas efetivadas menos saídas efetivadas);
   - Total de compromissos futuros (faturas abertas, boletos e agendados, separados do saldo);
   - Total em investimentos.
4. O Sistema agrupa entradas e saídas por origem (cada banco conectado e lançamentos manuais).
5. O Sistema exibe os totais, a quebra por origem e a tabela de investimentos.
6. O Usuário confere o balanço e pode ir direto ao extrato (UC05) ou aos compromissos futuros (UC06).

**Fluxos Alternativos**
- **2a. Mês sem lançamentos:**
  - 2a.1. O Sistema exibe os totais zerados (R\$ 0,00) e informa que não há movimentações no período.
  - 2a.2. O caso de uso termina normalmente.
- **2b. Existência de dados simulados no mês:**
  - 2b.1. Os itens entram nos totais da demonstração e ficam identificados com a etiqueta de dado simulado.
  - 2b.2. Segue normalmente no passo 3.

**Requisitos Especiais:** Cálculo exato em centavos; compromissos futuros nunca somam junto com saídas já efetivadas.  
**Frequência:** Alta (consultado na maioria dos acessos).  
**Questões em aberto:** Exportação do resumo em PDF/CSV e gráfico comparando vários meses.
