# Definição de requisitos
----

## Modelos Caso de Uso
----

### Gestão de Quartos
![Gestão de quartos](https://github.com/Bruno2119/repo_M09/assets/122217482/e9095226-2dd0-492d-8716-bd8df696ede9)


Breve descrição dos casos de uso a ser implementados:

* **Gere Entradas e saídas dos quartos**: Gere as entradas e saidas dos estudantes nos seus respetivos quartos, registando a hora e data.
* **Verifica disponibilidade dos quartos**: Verifica quais quartos se encontram disponíveis.

### Gestão de estadias
![Gestão de estadias](https://github.com/Bruno2119/repo_M09/assets/122217482/2f70d9f1-473a-405c-9e85-ae83f5a7709e)

 
* **Consulta candidatura**: Consulta os detalhes disponibilizados pelo estudante na sua candidatura.
* **Gere pedidos de estadia**: Aprova ou rejeita pedidos de estadia. 
* **Gere pagamentos**: Emite recibos referentes aos pagamentos efetuados pelos estudantes.
* **Faz candidatura**: Submite uma candidatura detalhada (dados pessoais e de estudante).
* **Faz pedido de estadia**: Faz pedido com os detalhes da estadia(data de check-in, data de check-out,...)
* **Executa pagamento**: Paga um valor proporcional à duração da estadia e a quantidade de serviços disponiblizados(quarto, ginásio...)



### Gestão do ginásio
![Gestão do ginásio](https://github.com/Bruno2119/repo_M09/assets/122217482/8484fe40-cdeb-47c9-981b-28783f09fb3a)

* **Consulta reservas**: Consulta as reservas efetuadas pelos estudantes e os seus detalhes.
* **Disponibiliza horários e planos de treino**: Disponibiliza horários de funcionamento do ginásio e de aulas de grupo, e submite planos de treino auxiliares aos estudantes.
* **Executa manutenção**: Executa manutenção para qe o ginásio se encontre sempre funcional.
* **Faz reservas**: Reserva o ginásio durante um determinado período de tempo.
* **Consulta horários e planos de treino**: Consulta os horários e planos de treino disponibilizados pela administração do ginásio.


## Regras de negócio
As Regras de Negócio (RN) são a fonte de muitas decisões empresariais. Elas podem mudar ao longo do tempo e podem ter impacto em mais de um caso de uso. Portanto, é importante identificá-las e acompanhá-las.

* **RN01**: Os pedidos de estadia devem ser realizados no mínimo 2 dias antes da data pretendida.
* **RN02**:O sistema deve permitir a modificação de pedidos de estadia até 24 horas antes da data pretendida, desde que haja disponibilidade de quartos.
* **RN03**: Os pedidos de estadia podem ser cancelados com um aviso prévio de pelo menos 48 horas antes da data pretendida para receber um reembolso total. Cancelamentos com menos de 48 horas de antecedência não são elegíveis para reembolso.
* **RN04**: O sistema deve enviar automaticamente um e-mail de confirmação para o cliente após a reserva bem-sucedida, contendo detalhes da estadia e informações de contato.
* **RN05**: O pagamento pelas estadias deve ser realizado no momento da reserva e pode ser feito via cartão de crédito. O sistema deve ser integrado a um gateway de pagamento seguro para processar as transações.

## Requisitos não funcionais

* **RNF01**: O sistema deve ter uma alta disponibilidade, com uma garantia de tempo de atividade de 100%, para garantir que os estudantes possam fazer reservas a qualquer momento, sem interrupções significativas.
* **RNF02**: O estudante precisa de fazer login com a sua conta de estudante IPCA para fazer a sa candidatura.
* **RNF03**: O sistema deve operar em todos os browsers e plataformas.

## Pressupostos e Restrições

* **PR01**: O sistema só suporta português e inglês.
* **PR02**: O sistema exigirá uma conexão à internet para funcionar corretamente, tanto para os estudantes que fazem reservas quanto para os funcionários que gerem as estadias.

[Back Home](Home)