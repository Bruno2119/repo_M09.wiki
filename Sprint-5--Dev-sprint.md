# Dev Sprint


# Planeamento da sprint e desenvolvimento

## Use case: Gere ebtradas e saídas de quartos (UC1.01)

### Narrativa de C1.01
<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos: </th>
  </tr>
  <tr>
    <td>
      1. O estudante realiza o check-in.<br>
      2. O check-in é registado e o estudante passa a integrar a residência.<br>
      3. No fim da estadia, o estudante realiza o check-out. <br>
      4. O sistema regista o check-out e o estudante deixa de integrar a residência.</td>
    <td>
      A1. Se o estudante não realizar o check-in dentro do prazo, o mesmo é notificado sobre a ausência do registo.<br>
      A2. Em caso de erro em qualquer um dos processos, o sistema exibe uma mensagem de erro e oferece opções de correção.</td>
  </tr>
</table>

### Users Stories para UC1.01

**US1.1a** Como estudante residente na universidade, quero realizar o check-in e check-out de forma rápida e eficiente. 


### Testes de Aceitação para US1.1a

 **1. Teste de Check-In Bem-Sucedido:**
   * Acedo à plataforma.
   * Registo o check-in.
   * O check-in é registado pelo sistema.
   * O status é atualizado para "presente".

 **2. Teste de Check-Out Bem-Sucedido:**
   * Como estudante, realizo o check-out no fim da minha estadia.
   * O sistema regista o meu check-out com sucesso.
   * O status é atualizado para "ausente".

 **3. Teste de Notificação de Ausência de Check-In:**
   * Não realizo o check-in no prazo estipulado.
   * Recebo uma notificação informando sobre a ausência de registo.

 **4. Teste de Tratamento de Erro durante Check-In ou Check-Out:**
   * Ao tentar realizar o check-in ou check-out com dados inválidos, o sistema mostra uma mensagem de erro.
   * Oferece opções para corrigir os dados e concluir a operação com sucesso.


## Use case: Faz Pedido de Estadia (UC2.05)

### Narrativa: Faz pedido de estadia C2.05

<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos: </th>
  </tr>
  <tr>
    <td>
      1. O estudante utiliza a opção de solicitar estadia na plataforma.<br>
      2. O sistema orienta o estudante na elaboração do pedido, auxiliando na escolha do período e do tipo de alojamento.<br>
      3. O estudante valida o pedido e recebe uma notificação automática de confirmação.</td>
    <td>
      B1. Caso o estudante tente efetuar um pedido sem estar autenticado, o sistema redireciona-o para o processo de autenticação.<br>
      B2. Se ocorrer uma falha no processamento do pedido, o sistema informa o estudante sobre a ocorrência do problema.</td>
  </tr>
</table>

### Users Stories para UC2.05

**US2.1a** Como estudante, desejo poder solicitar estadia de maneira simples e rápida, além de receber notificações sobre o status do meu pedido.

### Testes de Aceitação para US2.1a

**1. Teste de Submissão de Pedido de Estadia Bem-Sucedido:**
   * Como estudante, entro na secção destinada aos pedidos de alojamento na plataforma.
   * Escolho fazer um novo pedido de estadia.
   * Completei os campos obrigatórios, incluindo datas e preferências para o quarto.
   * O sistema aceita o pedido e exibe uma confirmação.
   * Certifico-me de que o pedido está registrado no sistema.

  * **Teste de Consulta de Pedidos de Estadia:**
      * Depois de submeter o pedido, verifico a secção de consultas.
      * O sistema exibe corretamente o pedido de estadia recentemente efetuado.
   
**2. Teste de Modificação de Pedido de Estadia:**
   * Como estudante, opto por realizar modificações no pedido de alojamento já submetido.
   * Entro na secção de pedidos e seleciono a opção para modificar o pedido.
   * Realizo as alterações necessárias e confirmo as mudanças.
   * O sistema atualiza o pedido de estadia com as novas informações.

   * **Teste de Consulta de Estadia Atualizada:**
      * Depois de alterar o pedido, confirmo se as mudanças estão visíveis na secção de consultas.
      * O sistema exibe as informações atualizadas do pedido de alojamento.

**3. Teste de Cancelamento de Pedido de Estadia:**
   * Como estudante, opto por cancelar um pedido de alojamento que já foi submetido.
   * Acedo à secção de pedidos e seleciono a opção para cancelar o pedido.
   * Uma confirmação é solicitada antes do cancelamento definitivo.
   *O sistema cancela o pedido de alojamento e exibe uma confirmação.

   * **Teste de Notificação de Cancelamento:**
     * Após o cancelamento, verifico se recebo uma notificação confirmando o cancelamento do pedido de alojamento.
## Planeamento da Sprint

<table border="1">
 <tr> 
    <th>UC</th>
    <th>UC Story</th>
    <th>Fluxos</th>
    <th>Estimativa</th>
    <th> 5th SB</th>
  </tr>
  <tr>
    <td>1.1</td>
    <td>1.1a Gerir entradas e saídas</td>
    <td>  FN, A1, A2 </td>
    <td> 2d</td>
    <td> </td>
  </tr>
  <tr>
    <td>2.1</td>
    <td>2.1a Fazer Pedidos de Estadia</td>
    <td>  FN, B1, B2 </td>
    <td> 4d</td>
    <td> </td>
  </tr>
  </table>

  ## Interface Mockups

  ### Mockup para UC1.01
  Gere entradas e saídas (pedidos de check-in/check-out)
![site check in](https://github.com/Bruno2119/repo_M09/assets/122217482/b3c0c87b-3b6c-473e-b88f-df8c41698396)


  ### Mockup para UC2.05
  Faz Pedidos de Estadia
 ![site pedido estadia](https://github.com/Bruno2119/repo_M09/assets/122217482/eb0a9c01-69cc-40e7-b5af-f750d47562fb)




  ## Diagrama de Estados para Pedido Estadia

O pedido de alojamento pode apresentar diversos estados, conforme evidenciado no diagrama seguinte. Após a abertura de um pedido, é possível cancelá-lo até 3 dias antes da data prevista para a estadia, em conformidade com a RN01. Após a abertura, o pedido passa por uma verificação e, se estiver tudo correto, é aprovado. Caso contrário, o estudante precisa editar o pedido, de acordo com o motivo da não aprovação, e, em seguida, o pedido é novamente verificado.

![diagrama de estados](https://github.com/Bruno2119/repo_M09/assets/122217482/87e7176e-2d17-45f2-806d-cc2d93f93e8e)

