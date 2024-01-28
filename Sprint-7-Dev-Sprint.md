# Dev Sprint

## Use case: Executa pagamento (UC2.06)

### Narrativa de C1.09
<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O estudante acede à secção de pagamentos mensais na plataforma.<br>
      2. O sistema exibe os detalhes dos pagamentos mensais do aluno, incluindo valores e datas.<br>
      3. O aluno realiza o pagamento mensal conforme as instruções fornecidas pelo sistema.<br>
      4. O sistema regista o pagamento e atualiza as informações de pagamento do aluno.
    </td>
    <td>
      B1. Se o aluno não tiver pagamentos mensais pendentes, o sistema informa que não há pagamentos a serem feitos.<br>
      B2. Em caso de erro no acesso ou no processo de pagamento, o sistema exibe uma mensagem de erro e oferece opções de recuperação.
    </td>
  </tr>
</table>


### Users Stories para UC2.06

**US4.1a** Como estudante, gostaria de aceder facilmente à secção de pagamentos mensais na plataforma da residência universitária, para que eu possa verificar os detalhes dos meus pagamentos mensais, incluindo valores e datas, e assim, realizar o pagamento mensal de forma eficiente e sem complicações.

**US4.1b** Como aluno, desejo receber lembretes automáticos sobre o vencimento dos pagamentos mensais, para evitar atrasos e garantir que eu cumpra as datas de pagamento estabelecidas.

**US4.1c** Como aestudante, quero poder escolher entre diferentes métodos de pagamento na plataforma de pagamentos mensais, proporcionando flexibilidade e conveniência no processo de pagamento das mensalidades.

**US4.1d** Como estudante, gostaria de ter acesso a um histórico detalhado dos meus pagamentos mensais anteriores na plataforma, para poder acompanhar e verificar todas as transações realizadas ao longo do tempo.


### Testes de Aceitação para US5.1a

 **1. Teste de Visualização de Detalhes de Pagamentos Mensais:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * Verificar se os detalhes dos pagamentos mensais, incluindo valores e datas, são exibidos corretamente.

 **2. Teste de Pagamento Mensal Bem-Sucedido:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * O aluno realiza o pagamento mensal conforme as instruções fornecidas pelo sistema.
   * Verificar se o sistema regista o pagamento corretamente e atualiza as informações de pagamento do aluno.

 **3. Teste de Mensagem sem Pagamentos Pendentes:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * Verificar se o sistema informa que não há pagamentos mensais pendentes, caso não haja.

 **4. Teste de Recuperação de Erro no Acesso:**
   * O aluno não autenticado tenta aceder à secção de pagamentos mensais.
   * Verificar se o sistema exibe uma mensagem de erro apropriada e oferece opções de recuperação.

 **5. Teste de Recuperação de Erro no Processo de Pagamento:**
   * O aluno executa login.
   * O aluno acede à secção de pagamentos mensais na plataforma.
   * O aluno tenta realizar o pagamento, mas ocorre um erro.
   * Verificar se o sistema exibe uma mensagem de erro apropriada e oferece opções de recuperação.

## Use case: Verifica disponibilidade dos quartos (UC1.02)

### Narrativa de C1.02

<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O administrador executa login.<br>
      2. O administrador acede à secção de atualização de disponibilidade dos quartos.<br>
      3. O sistema exibe a lista de quartos com informações sobre a ocupação e disponibilidade.<br>
      4. O administrador seleciona um quarto para atualizar a disponibilidade.<br>
      5. O administrador atualiza a disponibilidade do quarto, indicando se está disponível ou ocupado.<br>
      6. O sistema regista a alteração e atualiza as informações de disponibilidade dos quartos.<br>
    </td>
    <td>
      B1: Se o administrador tentar aceder sem autenticação, o sistema redireciona para a página de login.<br>
      B2: Em caso de falha na atualização da disponibilidade, o sistema exibe uma mensagem de erro e oferece opções de correção.<br>
      B3: Se o funcionário selecionar um quarto que não existe, o sistema informa sobre a seleção inválida.<br>
    </td>
  </tr>
</table>




### Users Stories para UC1.02

**6.1a Verificação Rápida de Disponibilidade:**
Como responsável pela gestão de quartos, desejo poder verificar e atualizar a disponibilidade dos quartos de forma rápida e eficiente na plataforma, garantindo uma gestão ágil e precisa das informações de ocupação.

**6.1b Histórico de Alterações na Disponibilidade:**
Como responsável pela gestão de quartos, quero visualizar um histórico detalhado de alterações na disponibilidade dos quartos ao longo do tempo, possibilitando uma análise completa das mudanças realizadas.

**6.1c Notificações de Quartos Ocupados:**
Como responsável pela gestão de quartos, gostaria de receber notificações automáticas quando um quarto for marcado como ocupado, permitindo uma resposta rápida para consultas ou solicitações.

**6.1d Sincronização Automática com Reservas:**
Como responsável pela gestão de quartos, desejo que as atualizações de disponibilidade estejam automaticamente sincronizadas com as reservas existentes, evitando conflitos e garantindo uma visão consistente do estado dos quartos.



### Testes de Aceitação para US6.1a

**1. Teste de Atualização Rápida de Disponibilidade:**
   * Responsável pela gestão de quartos executa o login na plataforma.
   * Acede à secção de gestão de disponibilidade de quartos.
   * Atualiza a disponibilidade de um quarto específico de forma rápida.
   * Verificar se o sistema regista corretamente a atualização.
   * Recebe uma notificação de confirmação da atualização.

**2. Teste de Histórico de Alterações na Disponibilidade:**
   * Responsável pela gestão de quartos executa login na plataforma.
   * Acede à secção de histórico de disponibilidade de quartos.
   * Visualiza o histórico detalhado de alterações na disponibilidade dos quartos.
   * Verificar se todas as alterações estão registadas e exibidas corretamente.

**3. Teste de Notificações de Quartos Ocupados:**
   * Responsável pela gestão de quartos realiza login na plataforma.
   * Marca um quarto como ocupado na secção de gestão de disponibilidade.
   * Verificar se o sistema emite automaticamente uma notificação de ocupação.
   * Confirma se a notificação é recebida de forma adequada.

**4. Teste de Sincronização Automática com Reservas:**
   * Responsável pela gestão de quartos executa o login na plataforma.
   * Atualiza a disponibilidade de um quarto na secção de gestão.
   * Confirma se a alteração na disponibilidade está automaticamente sincronizada com as reservas existentes.
   * Verificar se não há conflitos entre a disponibilidade atualizada e as reservas.


## Planeamento da Sprint

<table border="1">
  <tr>
    <th>UC</th>
    <th>User Story</th>
    <th>Fluxos</th>
    <th>Estimativa</th>
    <th>7th SB</th>
  </tr>
  <tr>
    <td>C2.06</td>
    <td>5.1a</td>
    <td>FN, A1, A2, A3</td>
    <td>4d</td>
    <td>X</td>
  </tr>
  <tr>
    <td>C2.06</td>
    <td>5.1b</td>
    <td>FN</td>
    <td>2d</td>
    <td></td>
  </tr>
  <tr>
    <td>C2.06</td>
    <td>5.1c</td>
    <td>FN</td>
    <td>3d</td>
    <td></td>
  </tr>
  <tr>
    <td>C2.06</td>
    <td>5.1d</td>
    <td>FN</td>
    <td>3d</td>
    <td></td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>6.1a</td>
    <td>FN, B1, B2, B3</td>
    <td>5d</td>
    <td>X</td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>6.1b</td>
    <td>FN</td>
    <td>3d</td>
    <td></td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>6.1c</td>
    <td>FN</td>
    <td>4d</td>
    <td>X</td>
  </tr>
  <tr>
    <td>C1.02</td>
    <td>6.1d</td>
    <td>FN</td>
    <td>2d</td>
    <td></td>
  </tr>
</table>



  ## Interface Mockups

  ### Mockup para UC2.06
 Executa pagamento

![UC02 06 Mockup](https://github.com/Bruno2119/repo_M09/assets/122217482/9663d2b2-a504-4134-afa5-c78f89008c0a)


  ### Mockup para UC1.02
 Verifica disponibilidade dos quartos

![UC01 02 Mockup](https://github.com/Bruno2119/repo_M09/assets/122217482/ac744843-4f8e-4818-b81a-0e7c08a977e2)


  ## Diagrama de Sequência para UC1.02

![imagee](https://github.com/Bruno2119/repo_M09/assets/122217482/e83f1bd2-481c-4ef0-9b23-851f62099d89)


  ## Diagrama de Classes Completo
  

![diagrama de classes](https://github.com/Bruno2119/repo_M09/assets/122217482/55ee83e1-6cb5-420a-a434-18bbffe9bae9)
