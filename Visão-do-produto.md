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

The context diagram, next figure, shows who will use system and its main components.

![DC](images/CanteenContextD.png)


## Atores
The system will have four actors:

* **User** — represents the customer of the canteen. Can be a student, a teacher or any other IPCA's employee that will buy a ticket  to have a meal in the canteen. He wants to choose the dish and buy/cancel a ticket easily.

* **Cashier** — represents the canteen employee that validates the tickets and credits the payments into the user account. He needs to have a fast way to do his job.

* **Chef** — is the responsible to prepare the menus and to manage the ingredients. So, he will need to have access to several reports about the ticket sales and other statistics.

* **LDAP** — *external system* used by IPCA as a central repository for user information and as an authentication service.


## Componentes funcionais e features.
O sistema vai ter 5 componentes funcionais

* **Candidaturas* — a administração da residência irá avaliar a candidatura submetida pelo estudante utilizando este componente.

* **Gestão de pedidos de manutenção** — a administração da residência irá executar pedidos de manutenção com este componente.

* **Registo de admissão e saída** — a administração da residência irá registar as entradas e saídas da residência utilizando este componente.

* **Gestão de quartos** —  a administração da residência irá efetuar a gestão e atribuição de quartos ao estudante.

* **Reservas/Marcações do ginásio** — a administração do ginásio irá registar as reservas efetuadas pelo estudante através deste componente. 

Devem ser considerados os seguintes aspetos na implementação deste software:

* O processo de candidatura poderá ser efetuado online;

* A exploração de software não deve implicar o pagamento de licenças comerciais de software;

* O software deve estar terminado 3 meses após a aprovação do mesmo.

[Back Home](Home)