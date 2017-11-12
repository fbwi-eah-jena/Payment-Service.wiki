# Initial Analysis
At the start of the project we analyzed which services our _Payment-Service_ needs to rely on. After checking the existing source code (especially the parts where MQTT was used) we figured out dependencies between our service, the _Ordermanager_ and the _Orderservice_.
## Sub Systems
### Orderservice
The _Orderservice_ is the web-frontend for "fancy drink"-customers. The customer is able the arrange his own individual drink by choosing different ingredients (e.g. orange juice, currant puree & banana pieces).
![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/orderservice.png?raw=true)
The _Payment-Service_ does rely on the _Orderservice_ because..
* our service must know which price to invoice and this depends on chosen ingredients
* our service must get the customers e-mail adress in order to send the link to the payment-service

For more information about the _Orderservice_ please visit the _Orderservice_ documentation.
### Ordermanager
The _Ordermanager_ receives the customer orders from the _Orderservice_, writes the order data into its own database and sends back a order-id.
The paymentservice does rely on the _Ordermanager_ because..
* our service uses the order-id which is created by the _Ordermanager_ to fill its own database

For more information about the _Ordermanager_ please visit the [_Ordermanager_ documentation](https://github.com/fbwi-eah-jena/i4.0-demo/wiki).
## Overall System
![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/overview.jpg?raw=true)

This picture shows all services that are communicating with eachother via MQTT. To learn more about MQTT please [check the documentation](https://github.com/fbwi-eah-jena/Payment-Service/wiki/Environment-Setup#mqtt).
### Orderservice
* The _Orderservice_ publishes an MQTT message with the topic "order/new" everytime a order is triggered

`mqttClient.publish("order/new", ...);`
* The _Orderservice_ subscribes to MQTT messages with the topic "order/accept/#" which are published by the _Ordermanager_

`mqttClient.subscribe('order/accept/#');`

*The _Orderservice_ has no database
### Ordermanager
* The _Ordermanager_ publishes a MQTT messages with the topic "order/accept/#" once it wrote down the order data into the database that contains the order-id

`mqttClient.publish("order/accept", ...);`
* The _Ordermanager_ subscribes to MQTT messages with the topic "order/new" which are published by the _Orderservice_

`mqttClient.subscribe('order/#');`

* The _Ordermanager_ has its own database (i40_orders)
### Payment-Service
* The _Payment-Service_ publishes MQTT messages with the topic "payment/done" once the payment for a specific order-id was successfull

`mqttClient.publish("payment/done", invoiceNumber);`
* The _Payment-Service_ subcribes to MQTT messages with the topic "order/accept#" which are published by the _Ordermanager_

`mqttClient.subscribe('order/accept');`
 
* The _Payment-Service_ has its own database (paymentdb)

Please see [Project Implementation](https://github.com/fbwi-eah-jena/Payment-Service/wiki/Project-Implementation) if you need further information
# Project Goals

## Customer related goals
* **Goal C1:** The customer must be capable of paying for his drink(s)
* **Goal C2:** The customer must receive a link after he ordered a drink that gets him to the _Payment-Service_
* **Goal C3:** The customer must know if his payment was successfull or unsuccessfull
* **Goal C3:** The customer wants a suitable design of the Payment-Service

## Service related goals
* **Goal S1:** The _Payment-Service_ needs to know when a new order has been accepted
* **Goal S2:** Other services need to know when an order has been paid

## General goals
* **Goal G1:** The _Payment-Service_ must track which orders have been paid or not paid
* **Goal G2:** the _Payment-Service_ must store customer data for the checkout process 
* **Goal G3:** The _Payment-Service_ must store customer data for legal reasons
