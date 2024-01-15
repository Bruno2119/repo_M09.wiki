# Dev Sprint

## Use case: Consulta candidatura (UC2.01)

### Narrativa de C2.01
<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O estudante executa login.<br>
      2. O estudante acede à secção dos detalhes da candidatura.<br>
      3. O sistema exibe os detalhes da candidatura do estudante.<br>
      4. O estudante tem a opção de atualizar as informações da candidatura, se necessário.<br>
      5. O estudante pode aceder à secção de histórico da candidatura para visualizar as alterações ao longo do tempo.
    </td>
    <td>
      A1: Se não houver candidatura registada, o sistema informa que não há candidatura disponível.<br>
      A2: Se um utilizador não autenticado tentar aceder à secção de detalhes da candidatura, o sistema redireciona para a página de login.
    </td>
  </tr>
</table>


### Users Stories para UC2.01

**US3.1a** Como aluno, desejo poder consultar os detalhes da minha candidatura para acompanhar o processo, garantindo que, ao visualizar os detalhes, possa verificar informações corretas, atualizar os dados quando necessário e aceder ao histórico de alterações.

**US3.1b** Como aluno, desejo poder visualizar o status da minha candidatura de forma rápida e clara, para acompanhar o andamento do processo, sem a necessidade de aceder a detalhes específicos.

**US3.1c** Como aluno, quero receber notificações automáticas quando houver atualizações importantes no status da minha candidatura, para estar sempre informada sobre mudanças relevantes.

**US3.1d** Como aluno, gostaria de poder solicitar alterações nos dados da minha candidatura diretamente pela plataforma, para garantir que as informações estejam sempre atualizadas e precisas.


### Testes de Aceitação para US3.1a

 **1. Teste de Visualização de Detalhes de Candidatura:**
   * Estudante executa login.
   * Estudante acede a secção de detalhes da candidatura.
   * Verificar se os detalhes da candidatura são exibidos corretamente.

 **2. Teste de Mensagem sem Candidatura Registada:**
   * Estudante executa login.
   * Estudante tenta aceder à secção de detalhes da candidatura.
   * Verificar se é exibida uma mensagem informando que o estudante não tem candidatura registada.

 **3. Teste de Acesso Não Autorizado:**
   * Utilizador não autenticado tenta aceder à secção de detalhes da candidatura.
   * Verificar se é redirecionado para a página de login.

 **4. Teste de Atualização de Detalhes da Candidatura:**
   * Estudante executa login.
   * Estudante acede à secção de detalhes da candidatura.
   * Estudante atualiza informações na candidatura.
   * Verificar se as informações são atualizadas corretamente.

 **5. Teste de Visualização de Histórico de Candidatura:**
   * Estudante executa login.
   * Estudante acede à secção de histórico da candidatura.
   * Verificar se o histórico da candidatura é exibido corretamente.



## Use case: Gere os pedidos de estadias (UC2.02)

### Narrativa de C2.02
<table border="1">
  <tr>
    <th>Fluxo Principal:</th>
    <th>Fluxos Alternativos:</th>
  </tr>
  <tr>
    <td>
      1. O rececionista executa login.<br>
      2. O rececionista acede à secção de aprovação de pedidos de estadia.<br>
      3. O sistema apresenta os pedidos pendentes de aprovação, mostrando informações como período desejado e tipo de estadia.<br>
      4. O rececionista analisa os detalhes do pedido.<br>
      5. O rececionista aprova o pedido de estadia.<br>
      6. O sistema regista a aprovação, gerando um número de referência.<br>
      7. O aluno recebe uma notificação de confirmação da aprovação do pedido.
    </td>
    <td>
      A1: Em caso de erro durante a aprovação do pedido, o sistema exibe uma mensagem de erro.<br>
      A2: Se um pedido de estadia já estiver aprovado para o mesmo período e tipo, o sistema notifica o aluno sobre a redundância. Sugere revisão ou atualização do pedido existente.<br>
      A3: O aluno tem a opção de cancelar a aprovação antes da confirmação final. O sistema cancela a aprovação e informa o aluno sobre a conclusão da ação.
    </td>
  </tr>
</table>


### Users Stories para UC2.02

**5.1a Aprovação ou Reprovação Rápida de Pedidos:**
Como administrador da residência, desejo poder aprovar pedidos de estadia de forma eficiente na plataforma, garantindo um processo rápido e sem complicações, para otimizar a gestão das ocupações.

**5.1b Notificação de Pedidos Pendentes:**
Como administrador da residência, gostaria de receber notificações sobre pedidos de estadia pendentes de aprovação, para poder analisar e aprovar rapidamente, contribuindo para uma resposta ágil aos alunos.

**5.1c Revisão Detalhada de Pedidos:**
Como administrador da residência, quero poder visualizar detalhes específicos de cada pedido de estadia, incluindo informações como período desejado e tipo de estadia, para uma análise aprofundada antes da aprovação.

**5.1d Registo Detalhado de Aprovações:**
Como administrador da residência, desejo que o sistema registe de forma detalhada todas as aprovações de pedidos de estadia, gerando números de referência para rastreabilidade e registro eficiente.


### Testes de Aceitação para US4.1a

 **1. Teste de Aprovação Bem-Sucedida:**
   * Administrador executa o login na plataforma.
   * Administrador acede à secção de aprovação de pedidos de estadia.
   * Sistema apresenta os pedidos pendentes de aprovação.
   * Administrador aprova um pedido de estadia.
   * Verificar se o sistema regista corretamente a aprovação, gerando um número de referência.
   * Administrador recebe uma notificação de confirmação da aprovação do pedido.

 **2. Teste de Notificação de Pedidos Pendentes:**
   * Administrador executa o login na plataforma.
   * Administrador recebe uma notificação sobre pedidos de estadia pendentes.
   * Administrador acede à secção de aprovação de pedidos de estadia.
   * Verificar se a lista de pedidos pendentes está disponível para análise.
   * Administrador aprova um pedido de estadia.
   * Verificar se o sistema regista corretamente a aprovação, gerando um número de referência.

 **3. Teste de Revisão Detalhada de Pedidos:**
   * Administrador executa o login na plataforma.
   * Administrador acede à secção de aprovação de pedidos de estadia.
   * Sistema apresenta detalhes específicos de um pedido de estadia.
   * Administrador analisa as informações, como período desejado e tipo de estadia.
   * Administrador aprova o pedido.
   * Verificar se o sistema regista corretamente a aprovação, gerando um número de referência.

 **4. Teste de Registo Detalhado de Aprovações:**
   * Administrador executa o login na plataforma.
   * Administrador acede à secção de histórico de aprovações.
   * Sistema exibe uma lista detalhada de todas as aprovações anteriores.
   * Administrador verifica se as informações são precisas, incluindo números de referência.
   * Administrador aprova um novo pedido de estadia.
   * Verificar se o sistema regista corretamente a nova aprovação, gerando um número de referência adicional.


## Planeamento da Sprint

<table border="1">
 <tr> 
    <th>UC</th>
    <th>User Story</th>
    <th>Fluxos</th>
    <th>Estimativa</th>
    <th> 6th SB</th>
  </tr>
  <tr>
    <td>C2.01</td>
    <td>3.1a</td>
    <td>FN, A1, A2</td>
    <td> 4d </td>
    <td>  X </td>
  </tr>
 <tr>
    <td>C2.01</td>
    <td>3.1b</td>
    <td> FN</td>
    <td> 2d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C2.01</td>
    <td>3.1c</td>
    <td> FN</td>
    <td> 2d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C2.01</td>
    <td>3.1d</td>
    <td>FN</td>
    <td> 5d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C2.02</td>
    <td>4.1a</td>
    <td>FN, B2</td>
    <td> 6d </td>
    <td>  X </td>
  </tr>
  <tr>
    <td>C2.02</td>
    <td>4.1b</td>
    <td>FN</td>
    <td> 3d </td>
    <td>   </td>
  </tr>
  <tr>
    <td>C2.02</td>
    <td>4.1c</td>
    <td>FN</td>
    <td> 4d </td>
    <td>  X </td>
  </tr>
  <tr>
    <td>C2.02</td>
    <td>4.1d</td>
    <td>FN</td>
    <td> 2d </td>
    <td>   </td>
  </tr>
  </table>

  ## Interface Mockups

  ### Mockup para UC2.01
  Consulta candidatura

![UC2 011 Mockup](https://github.com/Bruno2119/repo_M09/assets/122217482/396660f6-9088-4b5f-8654-ff375b51bd46)



  ### Mockup para UC2.02
  Gere os pedidos de estadia

![UC2 02 Mockup](https://github.com/Bruno2119/repo_M09/assets/122217482/99d1711b-0eb0-492d-be87-c4e146eb58ce)



  ## Diagrama de Sequencia para UC1.01
  Consulta candidatura

  ![image](https://github.com/pokepark99/repo_M03/assets/120483565/6db89d1c-94b2-47e6-9306-fb1b601e2f38)


