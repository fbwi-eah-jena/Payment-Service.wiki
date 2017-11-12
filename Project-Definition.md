# Initial Analysis
At the start of the project we analyzed which services our payment service needs to rely on. After checking the existing source code we figured out the dependencies between our service, the ordermanager and the orderservice.
## Sub Systems
### Orderservice
The Orderservice is the web-frontend for "fancy drink"-customers. The customer is able the arrange his own individual drink by choosing different ingredients (e.g. orange juice, currant puree & banana pieces)
![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/orderservice.png?raw=true)
The payment service does rely on the orderservice because..
* our service needs to know which price to invoice and this depends on chosen ingredients
* our service needs to get the customers e-mail adress in order to send the link to the payment-service
### Ordermanager
## Overall System
![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/overview.jpg?raw=true)
# Project Goals