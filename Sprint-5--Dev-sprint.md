# Dev Sprint


# Planeamento da sprint e desenvolvimento

## Use case: Gere check-in e check-out (UC1.04)

### Narrativa de C1.04
<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos: </th>
  </tr>
  <tr>
    <td>
      1. O aluno realiza o check-in ao chegar à residência, indicando a sua presença.<br>
      2. O sistema regista o check-in, atualizando o status do aluno para presente na residência.<br>
      3. Durante a estadia, o aluno pode consultar o seu status de check-in a qualquer momento.<br>
      4. Ao sair da residência, o aluno realiza o check-out, indicando a sua partida.<br>
      5. O sistema regista o check-out, atualizando o status do aluno para ausente na residência.</td>
    <td>
      A1. Se o aluno não realizar o check-in no prazo estipulado, o sistema notifica sobre a ausência de registo.<br>
      A2. Em caso de erro no processo de check-in ou check-out, o sistema exibe uma mensagem de erro e oferece opções de correção.</td>
  </tr>
</table>

### Users Stories para UC1.04

**US1.1a** Como aluna residente na universidade, desejo realizar o check-in e check-out de forma rápida e eficiente para informar a minha presença ou saída da residência.


### Testes de Aceitação para US1.1a

 **1. Teste de Check-In Bem-Sucedido:**
   * Acedo à plataforma.
   * Escolho realizar o check-in.
   * O sistema regista o meu check-in com sucesso.
   * O status é atualizado para "presente".
  
 **2. Teste de Consulta de Status:**
   * Durante a minha estadia, verifico o status de check-in.
   * O sistema exibe corretamente que estou "presente" na residência.

 **3. Teste de Check-Out Bem-Sucedido:**
   * Como aluna, realizo o check-out ao sair da residência.
   * O sistema regista o meu check-out com sucesso.
   * O status é atualizado para "ausente".

 **4. Teste de Notificação de Ausência de Check-In:**
   * Não realizo o check-in no prazo estipulado.
   * Recebo uma notificação informando sobre a ausência de registo.

 **5. Teste de Tratamento de Erro durante Check-In ou Check-Out:**
   * Ao tentar realizar o check-in ou check-out com dados inválidos, o sistema mostra uma mensagem de erro.
   * Oferece opções para corrigir os dados e concluir a operação com sucesso.


## Use case: Faz Pedidos de Estadia (UC1.07)

### Narrativa: Faz pedidos de estadias C1.07

<table border="1">
  <tr>
    <th>Fluxo Normal:</th>
    <th>Fluxos Alternativos: </th>
  </tr>
  <tr>
    <td>
      1. O aluno acede à funcionalidade de fazer pedidos de estadia na plataforma.<br>
      2. O sistema guia o aluno na criação do pedido, selecionando o período e tipo de estadia.<br>
      3. O aluno confirma o pedido e recebe uma notificação automática de sucesso.</td>
    <td>
      B1. Se o aluno tentar fazer um pedido sem login, o sistema redireciona-o para a autenticação.<br>
      B2. Em caso de falha no processamento do pedido, o sistema notifica o aluno sobre o problema.</td>
  </tr>
</table>

### Users Stories para UC1.07

**US2.1a** Como aluna, eu quero poder fazer pedidos de estadia de forma fácil e rápida, recebendo notificações sobre o status do meu pedido.

### Testes de Aceitação para US2.1a

**1. Teste de Submissão de Pedido de Estadia Bem-Sucedido:**
   * Como aluna, acedo à secção de pedidos de estadia na plataforma.
   * Escolho fazer um novo pedido de estadia.
   * Preencho as informações necessárias, como datas e preferências do quarto.
   * O sistema aceita o pedido e mostra uma confirmação.
   * Verifico que o pedido é registado no sistema.

  * **Teste de Consulta de Pedidos de Estadia:**
      * Após submeter o pedido, verifico a secção de consultas.
      * O sistema mostra corretamente o pedido de estadia recentemente realizado.
   
**2. Teste de Modificação de Pedido de Estadia:**
   * Como aluna, decido fazer alterações no pedido de estadia já submetido.
   * Acedo à secção de pedidos e escolho a opção de modificar o pedido.
   * Faço as alterações necessárias e confirmo as mudanças.
   * O sistema atualiza o pedido de estadia com as novas informações.

   * **Teste de Consulta de Estadia Atualizada:**
      * Após a modificação do pedido, verifico se as alterações estão refletidas na secção de consultas.
      * O sistema mostra as informações atualizadas do pedido de estadia.

**3. Teste de Cancelamento de Pedido de Estadia:**
   * Como aluna, decido cancelar um pedido de estadia já submetido.
   * Acedo à secção de pedidos e escolho a opção de cancelar o pedido.
   * Confirmação é solicitada antes do cancelamento definitivo.
   * O sistema cancela o pedido de estadia e mostra uma confirmação.

   * **Teste de Notificação de Cancelamento:**
     * Após o cancelamento, verifico se recebo uma notificação confirmando o cancelamento do pedido de estadia.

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
    <td>1.1a Realizar o Check-in e Check-out</td>
    <td>  FN, A1, A2 </td>
    <td> 4d</td>
    <td> </td>
  </tr>
  <tr>
    <td>2.1</td>
    <td>2.1a Fazer Pedidos de Estadia</td>
    <td>  FN, B1, B2 </td>
    <td> 3d</td>
    <td> X </td>
  </tr>
  </table>

  ## Interface Mockups

  ### Mockup para UC1.04
  Gere check-in e check-out(pedidos de check-in/check-out)
![Alt text](image-29.png)

  ### Mockup para UC1.07
  Faz Pedidos de Estadia

  ![Alt text](image-28.png)




  ## Diagrama de Estados para Pedido Estadia

O pedido de estadia pode ter diferentes estados como podemos ver no diagrama a seguir.
Depois de um Pedido ser aberto, ele pode ser cancelado até 3 dias antes do dia da suposta estadia, de acordo com a RN01.
Depois de aberta ela também vai ser verificada e se estiver tudo correto passa a aprovada, senão o estudante terá de editar o pedido, consoante o motivo de nao ter passado a aprovado, depois volta a ser verficada.

![Alt text](image.png)