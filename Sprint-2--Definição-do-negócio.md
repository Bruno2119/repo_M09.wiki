# Processos de modelação do negócio
The canteen's chef needs to know how many meals of each dish he has to prepare, so the meals have to be acquired some hours before they are served: the day before for the lunch; until 12am for the dinner. After that time, the user just can select the alternative dish and has to pay more 50% more for the ticket. In the canteen, the cashier (POS employee) validates the tickets. The user will be able to by a ticket, when he didn't have done it before.


![BPMN](images/CanteenBPMN.png)

----

# Domain model
A very initial UML class diagram is used for capturing the business entities of the project. This model will help the stakeholder to have a common understanding of the system domain.

## Diagram
This diagram is an example.
Other entities could be considered such as the menu.

![DModel](images/CanteenDModel.png)


## Definitions (incomplete)

**User** — Students, teacher or other IPCA employees that are customer of the IPCA's canteens

**Ticket** — An electronic transaction that debits the user canteen account and allows him/her to get a meal in the canteen

**Meal** — A meal served in a specific date, for a specific meal type, referring to a specific dish type, in one specific canteen

etc.

[Back Home](Home)