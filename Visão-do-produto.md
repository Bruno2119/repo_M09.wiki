# Visão do produto
This wiki aims to help the students to better understand what should be included in each section of the project documentation. This page works as the project vision and includes the project context and the project scope.

The project context helps to understand the project goal. A well defined scope is crucial for the project success, as well as the clear definition of the business processes to be supported. The inception should also include, such as in this case, the domain model of the system.


----

## Descrição do problema

É necessária a criação de um sistema 
The canteen's chef need to know with some hours of advance how many meals need to be prepared. So, the students, staff and teachers have to buy the ticket in the previous workday, using machines that are installed in the Campus.

This causes to big problems:

* In the time periods between classes, there are long queues in the machines

* If you don't go to the Campus in the previous day, you are not able to buy a ticket.

The system to be developed will allow to buy the ticket using a Web platform from anywhere.


## Objetivos de negócio
There will result several benefits:

* No time wasted in queues

* No need to come to Campus just to buy tickets

* Easy access to the tickets sales


## Stakeholders
To develop a new ticket system, we need to engage:

* The Campus administration agents (IPCA president, SAS, school directors, etc.)

* The cooking company (manager, chef, font-end staff, etc.)

* The customers (students, teachers, campus staff, etc.)

---

## Diagrama de contexto

O diagrama de contexto representado na figura mostra quem usará o sistema e os seus componentes funcionais.

![Diagrama de Contexto](https://github.com/Bruno2119/repo_M09/assets/122217482/289a6dd5-3e90-4144-9b63-cea64025e57b)



## Atores
O sistema terá 3 atores:

* **Estudante** — representa o cliente da residência. É um estudante do IPCA que precisa de alojamento.

* **Administração da residência** — representa o grupo de funcionários responsável pelo bom funcionamento da residência.

* **Administração do ginásio** — é o grupo de funcionários responsáveis apenas pelo serviço de ginásio inserido na residência IPCA.

## Componentes funcionais e features.
O sistema vai ter 5 componentes funcionais

* **Candidaturas** — a administração da residência irá avaliar a candidatura submetida pelo estudante utilizando este componente.

* **Gestão de pedidos de manutenção** — a administração da residência irá executar pedidos de manutenção com este componente.

* **Registo de admissão e saída** — a administração da residência irá registar as entradas e saídas da residência utilizando este componente.

* **Gestão de quartos** —  a administração da residência irá efetuar a gestão e atribuição de quartos ao estudante.

* **Reservas/Marcações do ginásio** — a administração do ginásio irá registar as reservas efetuadas pelo estudante através deste componente. 

Devem ser considerados os seguintes aspetos na implementação deste software:

* O processo de candidatura poderá ser efetuado online;

* A exploração de software não deve implicar o pagamento de licenças comerciais de software;

* O software deve estar terminado 3 meses após a aprovação do mesmo.

[Back Home](Home)