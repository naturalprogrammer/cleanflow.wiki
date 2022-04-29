Welcome to Getting Started With CleanFlow!

CleanFlow can be used in projects using Java 8 or higher. In this guide we've used Java 17.

If you're in a hurry, complete source code for this guide is available at https://github.com/naturalprogrammer/cleanflow-demo.

## Requirements
Let's say we want to code an _order creation_ service, with the following functionality:

* A customer orders a product
* We validate the given data, e.g. whether the given product_id is valid
* We check if the product is shippable to customer's address, and reject the order if not
* We check if the customer has an active credit card, and reject the order if not
* We process payment
* If payment processing succeeds, we create the order!
* Otherwise, we check if customer is eligible for Cash on Delivery
* If yes, we create the order!
* Otherwise, we reject the order

## Diagram the flow

So, draw a BPMN diagram as below, using [some BPMN tool](https://camunda.com/download/modeler/). If you're new to drawing BPMN diagrams, it's really intuitive — e.g. you just need to drag and connect on the canvas a **Start Event**, a few **Task**s, **XoR Gateway**s and **End Event**s.

![https://raw.githubusercontent.com/naturalprogrammer/cleanflow/1.3.0/src/test/resources/clean-flows/create-order.png](https://raw.githubusercontent.com/naturalprogrammer/cleanflow/1.3.0/src/test/resources/clean-flows/create-order.png)

> You may be wondering if CleanFlow is a BPMN tool. It's not. CleanFlow is just a _short-lived_ control-flow executor, as opposed to BPMN tools that support features like long lived flows and user tasks.

## Create a Java project

Next, let's create a Java project -- say a simple maven project. Name that as `cleanflow-demo`. You can set any _group_ and _artifact_ names — `com.naturalprogrammer.cleanflow` and `cleanflow-demo` lets' say.

Then, create a package, say `com.naturalprogrammer.cleanflow.demo`, and create an `OrderCreationService` class in that. We'll be coding the order logic in this service. But instead of coding the control-flow manually, we'll just execute our diagram, hooking some straightforward methods into its nodes.

So, save the diagram as `create-order.bpmn` into the `resources` folder.

## Add cleanflow maven dependency

Add the following to pom.xml

``` xml

    <dependencies>
        <dependency>
            <groupId>com.naturalprogrammer.cleanflow</groupId>
            <artifactId>cleanflow</artifactId>
            <version>1.5.4</version>
        </dependency>
    </dependencies>
```
To be able to do some logging, let's as well add logback to the `dependencies`:
``` xml
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-core</artifactId>
    <version>1.2.11</version>
</dependency>
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.2.11</version>
</dependency>
```

So, pom.xml now would look like this:
``` xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.naturalprogrammer.cleanflow</groupId>
    <artifactId>cleanflow-demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <dependencies>
        
        <dependency>
            <groupId>com.naturalprogrammer.cleanflow</groupId>
            <artifactId>cleanflow</artifactId>
            <version>1.5.4</version> <!-- See https://github.com/naturalprogrammer/cleanflow/releases for latest release -->
        </dependency>

        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-core</artifactId>
            <version>1.2.11</version>
        </dependency>
        
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.2.11</version>
        </dependency>
        
    </dependencies>

</project>
```

If you're using Gradle, add the equivalent Gradle dependencies.

## Code order creation service

Next step would be to create a sevice that'd have

1. a method to start execution of the BPMN diagram
1. methods corresponding to the nodes of the diagram (will be called when the execution reaches a node)

Such a service can be coded either as a

1. Stateful service (e.g. a prototype Spring bean), or
1. Stateless service (e.g. a singleton Spring bean).

Stateful services keep the interim variables as instance variables. So, you must create a new instance of such service for each execution. [StatefulOrderCreator](https://github.com/naturalprogrammer/cleanflow-demo/blob/master/src/main/java/com/naturalprogrammer/cleanflow/demo/StatefulOrderCreator.java) is an example of such a service.

Stateless services keep the interim variables in a map per execution. So, stateless services can be singleton, shared among executions. [StatelessOrderCreator](https://github.com/naturalprogrammer/cleanflow-demo/blob/master/src/main/java/com/naturalprogrammer/cleanflow/demo/StatelessOrderCreator.java) is an example of such a service.

Stateful services are easy and clean to code. So, _we'd recommend using stateful services_. However, in this guide, we'd code a stateless service, so that, how to maintain and pass the state in nstateless services is clear to you.  

So, create a `StatelessOrderCreator`, add SLF4J logger, and then create a public method that'll execute our diagram:
``` java
package com.naturalprogrammer.cleanflow.demo;

import com.naturalprogrammer.cleanflow.CleanFlow;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.Map;

public class StatelessOrderCreator {

    private static final Logger log = LoggerFactory.getLogger(StatelessOrderCreator.class);

    public OrderResource createOrder(OrderCreationForm orderCreationForm) {

        log.info("Creating order {}", orderCreationForm);
        OrderResource resource = (OrderResource) CleanFlow
                .execute("create-order.bpmn", this,
                        Map.of("orderCreationForm", orderCreationForm))
                .get("orderResource");

        log.info("Created order {}", resource);
        return resource;
    }
}
```
Above `createOrder` receives some parameters, executes our flow, and then returns the created order. Points to note:

1. `OrderCreationForm` and `OrderResource` are our business POJOs, which we'll define soon.
1. `CleanFlow.execute` receives the following parameters:
  * classpath of the diagram
  * a reference to `this` service
  * a map of input variables
1. It then parses the diagram if not already parsed, and executes it
1. After executing, it returns a map that contains all the input and any processed variables
1. In our case, we'd have processed an `orderResource` variable, which we return from the method

Of course you'd have many questions -- please hold on and everything will be clear as we progress.

_Note_: Instead of `CleanFlow.execute("create-order.bpmn", this ...`, you could also first parse the flow and then execute it:
```java
    CleanFlow flow = CleanFlowParser.parse("create-order.bpmn", StatelessOrderCreator.class);
    OrderResource resource = (OrderResource) flow.execute(this, Map.of("orderCreationForm", orderCreationForm)) ...;
```
So, you could do the parsing once, when the application satrts, into an instance variable. That will ensure early failure if there's be any parsing errors as described [here](https://github.com/naturalprogrammer/cleanflow/releases/tag/1.5.4). 

## Creating Business POJOs

Define these business POJOs:

``` java
class OrderCreationForm {
    
    public Integer productId;

    @Override
    public String toString() {
        return "OrderCreationForm{" +
                "productId=" + productId +
                '}';
    }
}

class OrderResource {
    
    public Integer customerId;
    public Integer productId;

    @Override
    public String toString() {
        return "OrderResource{" +
                "customerId=" + customerId +
                ", productId=" + productId +
                '}';
    }
}

class Product {
    
    public Integer id;

    @Override
    public String toString() {
        return "Product{" +
                "id=" + id +
                '}';
    }
}

class Customer {
    
    public Integer id;
    
    @Override
    public String toString() {
        return "Customer{" +
                "id=" + id +
                '}';
    }
}
```

## Associate methods with nodes

Nodes of the diagram can be associated with methods in the service that'll be executed when the flow reaches the node.

Let's begin with the first task, "Validate form." Select the node in your drawing tool, and set its Id as `validateForm`:

![Setting Id of Validate Form task](https://github.com/naturalprogrammer/cleanflow/raw/master/src/test/resources/clean-flows/validate-form.png)

> Note: The Id could contain dashes, and when mapping to a java method, anything from the dash is stripped. E.g., you could also have set the Id as  `validateForm-foo`. This feature helps you _mapping multiple nodes to the same java method_.

Then, code a `validateForm` method in OrderCreationService, as below:

``` java
    @Returns({"customer", "product"})
    private List<?> validateForm(OrderCreationForm orderCreationForm) {

        log.info("Validating {}", orderCreationForm);

        if (orderCreationForm.productId == null) {
            log.info("No product chosen");
            throw new IllegalArgumentException("No product chosen");
        }

        Customer customer = getCurrentlyLoggedInCustomer();
        Product product = getProductById(orderCreationForm.productId);

        return List.of(customer, product);
    }

    private Customer getCurrentlyLoggedInCustomer() {

        Customer customer = new Customer();
        customer.id = 34;
        log.info("Logged in customer: {} ", customer);

        return customer;
    }

    private Product getProductById(Integer productId) {

        Product product = new Product();
        product.id = productId;
        return product;
    }
```

Notice that `validateForm` takes an `orderCreationForm` parameter. ClearFlow picks such parameters from the map (actually a copy of the map) that you supplied originally. Also notice that `validateForm` not only validates the input data, but also returns the `customer` and `product` objects, so that they could be used later in the flow. The `@Returns({"customer", "product"})` annotation tells ClearFlow to store those for later use, in the same map.

If there's a single value to return, you don't need to wrap that in a list.

For ClearFlow to be able to read parameter names, add the following to the pom.xml:

``` xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <compilerArgument>-parameters</compilerArgument>
                </configuration>
            </plugin>
        </plugins>
    </build>
```

Next, let's move to the "Product shippable to customer's address?" gateway. Set its Id as `productShippableToCustomerAddress`, and code the corresponding method in OrderCreationService, as below:

``` java
    private Random random = new Random();

    private String productShippableToCustomerAddress(Customer customer, Product product) {
        String shippable = random.nextBoolean() ? "YES" : "NO";
        log.info("Shippable: {}", shippable);
        return shippable;
    }
```

Note that the method
1. Takes two parameters, namely `customer` and `product`. ClearFlows supplies those from a previously stored value.
1. Returns a String. ClearFlow matches that with the `name` property of the outgoing connectors from the gateway, and thus determines the path to follow. (Note: From 1.2.0 onward, you can return a boolean/Boolean as well. `true` will match `YES` and `TRUE`, whereas `false` will match `NO` and `FALSE`. `null` won't match anything)

Associating methods to other nodes is quite similar; those would look as below:

``` java
    // Note: From 1.2.0 onward, you can return a boolean as well. See above for how it's matched
    private String customerHasAnActiveCreditCard(Customer customer) {
        String hasCreditCard = random.nextBoolean() ? "YES" : "NO";
        log.info("Customer has active credit card: {}", hasCreditCard);
        return hasCreditCard;
    }

    private void rejectProductNotShippable(Product product) {
        reject("product " + product.id + " is not shippable to your address");
    }

    private void rejectNoActiveCard(Product product) {
        reject("Please add an active card");
    }

    @Returns("paymentSucceeded")
    private boolean processPayment(Customer customer, Product product) {
        boolean succeeded = random.nextBoolean();
        log.info("Payment succeeded: {}", succeeded);
        return succeeded;
    }

    private String isPaymentSucceeded(boolean paymentSucceeded) {
        String succeeded = paymentSucceeded ? "YES" : "NO";
        log.info("Payment succeeded: {}", succeeded);
        return succeeded;
    }

    private String isCustomerEligibleForCoD(Customer customer) {
        String eligible = random.nextBoolean() ? "YES" : "NO";
        log.info("Eligible for CoD: {}", eligible);
        return eligible;
    }

    @Returns("orderResource")
    private OrderResource createOrderSuccessfully(Customer customer, Product product) {

        OrderResource resource = new OrderResource();
        resource.customerId = customer.id;
        resource.productId = product.id;
        log.info(resource.toString());

        return resource;
    }

    private void rejectPaymentProcessingFailed() {
        reject("Payment processing failed");
    }

    private void reject(String message) {
        log.error("Error: {}", message);
    }
```

## Code the main method

Finally, to be able to test the flow, add a `main` method, say to OrderCreationService:

``` java
    public static void main(String[] args) {

        OrderCreationForm form = new OrderCreationForm();
        form.productId = 56;

        new OrderCreationService().createOrder(form);
    }
```

Run it now, and see how CleanFlow works!

## Note

As we mentioned earlier, here we had a taste of CleanFlow features using a stateless service. However, coding a stateful service is usually simpler and recommended. See [StatelessOrderCreator](https://github.com/naturalprogrammer/cleanflow-demo/blob/master/src/main/java/com/naturalprogrammer/cleanflow/demo/StatelessOrderCreator.java) and [StatefulOrderCreator](https://github.com/naturalprogrammer/cleanflow-demo/blob/master/src/main/java/com/naturalprogrammer/cleanflow/demo/StatefulOrderCreator.java) as examples of both patterns.
