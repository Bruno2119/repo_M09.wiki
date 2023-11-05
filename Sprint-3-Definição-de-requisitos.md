[Requirements-Definition](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#requirements-definition)
[Use case (UC) model](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#use-case-uc-model)
Next sections include the the use case diagrams and brief descritption of each system component. It is not complete.

[Tickets acquisition Use cases (UC1.#)](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#tickets-acquisition-use-cases-uc1)
The following use case diagram shows the use cases of component "Tickets acquisition".

UseCase01

The login use case will provide the user authentication and is expected to be implemented by an external federated authentication server. Next, a brief description of the use cases to be implemented:

UC1.01 — Purchase ticket — The user get new ticket for a meal in a specific canteen, date, meal type, and dish type.

UC1.02 — Cancel ticket — ...

UC1.03 — List ticket purchases — ...

UC1.04 — List money loads — .. Etc.

[Canteen POS Use cases (UC2.#)](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#canteen-pos-use-cases-uc2)
The following use case diagram shows the use cases of component "Canteen POS".

UseCase01

Next, a brief description of each use case:

UC2.01 — Validate ticket — The cashier will get the ticket for the identified user to validade his/her access to the meal.

UC2.02 — Issue ticket — ..

UC2.03 — Load money — ..

UC2.04 — Reprint bill — ..

UC2.05 — Print bill — ..

[Tickets reporting Use cases (UC3.#)](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#tickets-reporting-use-cases-uc3)
[Not developed]

[Technical requirements](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#technical-requirements)
In this section are grouped the business rules, non-functional requirements, and other constraints. It also includes the assumptions that the team will embody in the project.

[Business rules](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#business-rules)
The Business Rules (BR) are the source of many business decisions. The can change over time and can have impact on more than on use case. Therefore, it is important to identify and track them.

BR01 — Ticket cost — The cost of the meals will increase 50% for lunch tickets purchased in the same day and for dinner tickets purchased after 12am of the same day.

BR02 — Dish selection — After 0.00am, the user just can select the available dish for that day's lunch; after 12.00am, the user just can select the available dish for that day's dinner.

BR03 — Maximum meals per user/day — By day, Each user can buy two tickets to each meal, lunch or dinner.

BR04 — Ticket cancel time — A ticket for lunch can be cancelled till 00.00am of meal date; a ticket for dinner can be cancelled till the 12.00am.

BR05 — other rules to be validated by the system — ... Etc.

[Non-functional requirements](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#non-functional-requirements)
Most of the Non-Functional Requirements (NFR) are implicit in the condition:

NFR01 — Web platform — The "tickets acquisition" component should run in a Web platform;

NFR02 — User account — The users should use the IPCA's email account to login;

NFR03 — Web browser — the system should be compatible with the current version or higher of the Safari, Chrome, and Firefox browsers. Etc.

[Assumptions and constraints](https://github.com/jgpsilva/canteen/wiki/SP03.Requirements#assumptions-and-constraints)
All constraints and decisions that have a relevant impact on the project, should be explicitly mentioned and documented:

AC01 — Deadlines — The project should be ready for deployment in the beginning of the 2nd semester;

AC02 — Open Source — The team will use open source technology, as much as possible.

AC03 — Languages — The "tickets acquisition" component will support Portuguese and English languages Etc.

[Back Home](https://github.com/jgpsilva/canteen/wiki/Home)