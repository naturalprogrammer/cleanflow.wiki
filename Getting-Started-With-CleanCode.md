Welcome to Getting Started With CleanCode! Let's say we want to code _order creation_:

* A customer orders a product
* We validate the given data, e.g whether the given product-id is valid
* We check if the product is shippable to customer's address, and reject order if not
* We check if the customer has an active credit card, and reject order if not
* We process payment
* If payment processing succeeds, we create order!
* Otherwise, we check if customer is eligible for Cash on Delivery
* If yes, we create order!
* Otherwise, we reject the order

## Diagram the flow

The first step will be to create a BPMN diagram for the requirement above. So, draw a diagram as below using [some BPMN tool](https://camunda.com/download/modeler/):

![https://raw.githubusercontent.com/naturalprogrammer/cleanflow/master/src/test/resources/clean-flows/create-order.png](https://raw.githubusercontent.com/naturalprogrammer/cleanflow/master/src/test/resources/clean-flows/create-order.png)