# Planeamento inicial do projeto

## Arquitetura técnica

![diagrama](https://github.com/Bruno2119/repo_M09/assets/122217482/7db68454-4e5d-418f-8b9e-31eb40c7fe00)

Os componentes funcionais têm diferentes requisitos técnicos. Os componentes "tickets acquisition" e "tickets reporting" precisam ser acessíveis de qualquer lugar, portanto serão utilizado como um aplicativo web usando as ferramentas mais utilizadas/basicas/fáceis para construí-lo.

O principal requisito para o componente "Canteen POS" é ser fácil, rápido e ter 100% de disponibilidade durante as horas das refeições.

# COLOCAR IMG

## Product Backlog preparação

<table border="1">
 <tr> 
    <th>UC Código</th>
    <th>UC Nome</th>
    <th>Prioridade</th>
  </tr>
  <tr>
    <td>C1.01 </td>
    <td>Gere entradas e saídas de quartos</td>
    <td>Must</td>
  </tr>
  <tr> 
    <td>C1.02 </td>
    <td>Verifica a disponibilidade dos quartos</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C1.03 </td>
    <td>Gere serviço de quartos</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C2.01</td>
    <td>Consulta candidatura</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C2.02 </td>
    <td>Gere pedidos de estadia</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C2.03</td>
    <td>Gere pagamentos</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C2.04 </td>
    <td>Faz candidatura</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C2.05 </td>
    <td>Faz pedido de estadia</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C2.06</td>
    <td>Executa pagamento</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C3.03 </td>
    <td>Executa manutenção</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C3.04 </td>
    <td>Faz reservas</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C3.02 </td>
    <td>Disponibiliza horários e planos de treino</td>
    <td>Must</td>
 </tr>
 <tr> 
    <td>C3.01 </td>
    <td>Consulta reservas</td>
    <td>Should</td>
 <tr> 
    <td>C3.05</td>
    <td>Consulta horários e planos de treino</td>
    <td>Could</td>
 </tr>
</table>

## Roteiro do projeto

<table border="1">
 <tr> 
    <th>Data</th>
    <th>Release</th>
     <th>Features
     </th>
    <th>Número Sprint</th>
    
  </tr>
  <tr>
    <td>01/06 </td>
    <td>Versão 1</td>
    <td>Sistema de candidaturas e estadias, Processos de Pagamento</td>
    <td>9</td>
  </tr>
  <tr> 
    <td>01/08</td>
    <td>Versão 2</td>
    <td>Sistema de reservas, gestão de horários</td>
    <td>12</td>
 </tr>
 <tr> 
    <td>01/12</td>
    <td>Versão 3</td>
    <td>Processo de pagamentos secundário</td>
    <td>15</td>
 </tr>
 
</table>

## Modelo de Classe

Com base no modelo de domínio, precisamos desenvolver um diagrama de classes detalhado. O diagrama não precisa ser completo, mas deve incluir a maioria das classes envolvidas nos casos de uso de alta prioridade. O diagrama de classes também inclui as "Boundary Class" e "Control Class" para esses casos de uso.

# COLOCAR DIAGRAMA

Quando o utilizador carregar o dinheiro no sistema, o saldo da sua conta naquele instante é calculado e armazenado juntamente com os dados da carga de dinheiro.
Assumimos que o saldo da conta é calculado com base na última carga de dinheiro, a partir da qual os ingressos comprados após aquele momento são subtraídos.