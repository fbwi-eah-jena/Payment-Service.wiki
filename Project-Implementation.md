# Backend Implementation
## Step 1: Receiving MQTT messages with data
The _Payment-Service_ gets data everytime a order has been accepted by subscribing to the _Ordermanagers_ topic:

`mqttClient.subscribe('order/accept');`

As the _Payment-Service_ may subscribe to more than one topic it uses a if branch to define the behaviour depending on the MQTT messages topic:

    mqttClient.on('message', (topic, message) => {
     ...
     if(topic == "order/accept"){
      // Step 2
     };
     if(topic == "othertopic/#"{
     // do something else
     };
    };

## Step 2: Processing the data & sending email

Now when the _Payment-Service_ receives a MQTT message with the above mentioned topic it..

.. parses the data that came with the above mentioned MQTT message:

    var jsondata = JSON.parse(message.toString());
    
    var token jsondata.token; 
    var id = jsondata.orderId;

    // this needs to be implemented by Prof. Brehm within the Orderservice
    var id = jsondata.email;

.. creates a SQL query to insert the data into our database:

    var orderdata = {"id":null, "json":message.toString(), "status":0, "token":token, "orderid":id};

.. queries the database to insert the data while creating a new row for every order:

    var db = msysql.createConnection({
     ...
    });

    db.query('INSERT INTO orders SET?', orderdata, function(err, result){
     if (err){...}
     else {...}
    });

.. and sends out an email to the customer asking him to pay for the drink:

    var transporter = nodemailer.createTransport({
     ...
    });

    var mailoptions = {
     ...
    };

    transporter.sendMail(mailoptions, function(err, info){
     if (err){...}
     else {...}
    }

## Step 3: Completing the data for checkout
Now the basic order data is written into our database, but the _Payment-Service_ needs addtional information from the customer that are required for checkout and invoicing:

* Order-ID (to match the additional information with the existing order id in the database)
* Forename
* Surname
* Mail (this can be removed once Prof. Brehm implemented this in the _Orderservice_)
* Street
* City
* Citycode

The start page is rendered once the router receives one of the following GET requests:

http://localhost:3001/

    router.get('/', function(req, res, next) {
     res.render('start', ...)
    }

http://localhost:3001/start

    router.get('/start', function(req, res, next) {
     res.render('start', ...)
    }

http://localhost:3001/anyurl

    router.get('*', function(req, res, next) {
     res.render('start', ...)
    }

The start page provides a form that lets the customer submit his data:

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/homepage.png?raw=true)

First the _Payment-Service_ checks if the order id that has been submitted has been paid already by..

..writing the query that contains the payment status using mysql.escape to prevent SQL injections:

    var sqlquery = "SELECT price, status, json FROM orders WHERE orderid = " + mysql.escape(sqlorderid);

.. executing the query on our database:

      var query = db.query({sql: sqlquery})

It uses a simple if branch to define the behaviour of the _Payment-Service_ once the query has been executed:

    if(rows.status == 1){
     // order has been paid already
     ...
    }
    if(rows.status == 0){
     // order is ready to be paid
     ...
    }
    else{
     // order has not been found
     ...
     }



If the order **has been paid already** the _Payment-Service_ will render the start page and inform the customer about the already paid order.

![](https://raw.githubusercontent.com/fbwi-eah-jena/Payment-Service/master/images/paid.png)



If the order **has not been paid** the data is

.. parsed:

    var orderid = url.parse(req.url, true).query.orderid;
    var name = url.parse(req.url, true).query.name;
    var mail = url.parse(req.url, true).query.mail;
    var firstname = url.parse(req.url, true).query.firstname;
    var lastname = url.parse(req.url, true).query.lastname;
    var street = url.parse(req.url, true).query.street;
    var city = url.parse(req.url, true).query.city;
    var citycode = url.parse(req.url, true).query.citycode;

.. written into a SQL query:

    var sqlquerydata = "UPDATE orders SET " +
     "firstname = " + mysql.escape(firstname) + ", "+
     "lastname = " + mysql.escape(lastname) + ", "+
     "street = " + mysql.escape(street) + ", "+
     "city = " + mysql.escape(city) + ", "+
     "citycode = " + mysql.escape(citycode) +
     " WHERE orderid = " + mysql.escape(sqlorderid);

.. and pushed to the database:

    db.query(sqlquerydata, function(err, result){
     if(err) {...}
     elese {...}   
    };

## Step 4: Providing data for the overview page

Now that all data has been collected the overview page will give the customer an overview about his order. To provide the overview page the backend needs to push the data into the view engine by..

.. writing the data into variables:

    // this variables have been defined above
    var orderid = url.parse(req.url, true).query.orderid;
    var name = url.parse(req.url, true).query.name; 

    // this is hard coded as the MQTT message does not provide this information yet
    // Prof. Brehm needs to add this to the _Orderservice_
    var juice = {name: 'Banenensaft', price: '2 EUR'};
    var puree = {name: 'Erdbeepüree', price: '2 EUR'};
    var pieces= {name: 'Banenenstücke', price: '1 EUR'};

.. pass the variables into the render function:

    res.render('payment', {
     id: orderid,
     firstname: firstname,
     pricetotal: rows.price,
     pricejuice: juice.price,
     pricepuree: puree.price,
     pricepieces: pieces.price,
     juice: juice.name,
     puree: puree.name,
     pieces: pieces.name
    });

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/overviewpage.png?raw=true)

## Implementing PayPal Express Checkout

First the _Payment-Service_ must initialize the PayPal Express Checkout:

    var paypal = Paypal.init(
     conf.account.paypal.user,
     conf.account.paypal.pass,
     conf.account.paypal.signature,
     conf.account.paypal.returnurl,
     conf.account.paypal.cancelurl,
     true);

Please check [this part of the documentation](https://github.com/fbwi-eah-jena/Payment-Service/wiki/Starting-the-Payment-Service#paypal-api-configuration) for more information about the initialization.

The _Payment-Service_ is using the paypal.pay function for the payment process. The function needs 5 parameters:

 * invoice number (the _Payment-Service_ uses the order id as invoice number)
 * price (hard-coded to 5 EUR as the _Orderservice_ does not provide a price yet)
 * description
 * currency (is always EUR)
 * requireAddress ("requireAdress": true / false)

The _Payment-Service_ gets the first four parameters querying our database by

.. writing a sql query that uses mysql.escape to prevent SQL injections:

    var sqlquery = "SELECT price, currency, description FROM orders WHERE orderid = " + mysql.escape(sqlorderid);

.. executing the query on our database:

    db.query(sqlquery, function (err, result){
     if(err){...}
     else{...}

.. and writing them into variables:

    // this variable has been defined before
    var invoice = orderid.id;

    var price = result[0].price;
    var description = result[0].description;
    var currency = result[0].currency;

Now the _Payment-Service_ can start the payment process:

    paypal.pay(invoice, price, description, currency, true, function(err, url){
     if(err){...}
     else{
      // this will redirect to either "returnurl" or "cancelurl" (see Paypal.init)
      res.redirect(url)
     }
    });

Finally the _Payment-Service_ checks if the payment was successful or unsuccessful by..

.. parsing the URL that was provided by PayPal:

    var token = url.parse(req.url, true).query.token;
    var payerid = url.parse(req.url, true).query.PayerID;

.. using the paypal.detail function with the both variables above as parameters:

    paypal.detail(token, payerid, function(err, data, invoiceNumber, price){
     if(err){...}
     else{
      // do something with the data object
      if(data.success){
       // payment successful
       // do something
      }
      else{
       // payment unsuccessful
       // do something
      }
     }
    };

When the **payment was successful** the _Payment-Service_..

.. writes a query that sets the status of corresponding order id to "1":

    sqlquery = 'UPDATE orders SET status = 1 WHERE orderid = ' + mysql.escape(invoiceNumber);

.. executes the query on the database:

    db.query(sqlquery, function(err, result){
     if(err){...}
     else{...}
    });
    
.. publishes a MQTT message with the topic "payment/done" and the orderid as data:

    const mqttClient = mqtt.connect(conf.mqttbroker);
    mqttClient.publish("payment/done", invoiceNumber);

.. renders the success page:

    res.render('paymentsuccess');

When the **payment was not successful** the _Payment-Service_..

.. renders the error page:

    res.render('paymentfail');

## Step 6: Implementing Braintree Credit Card Checkout
**How it Works**

The Braintree API supports VISA, MasterCard, MAESTRO and Discover. The following part of the documentation should show how the communication works and how it should be implemented. 

![How it Works](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/Braintree_Howitworks.png?raw=true)
 
1.	The Web front end requests a client token from your server to initialize the client SDK (Software Development Kit)
2.	Then the Server generates a client token and send it back to the client
3.	If the Client SDK is initialized and all payment information are known, then the Braintree Server sends the information and returns a payment method nonce
4.	Then you can send the payment method nonce to our server
5.	Finally the server SDK create a transaction

**Generate a client token**

The following lines of code should generate a client token what do we need to initialize the client SDK.
 
    app.get("/client_token", function (req, res) {
      gateway.clientToken.generate({}, function (err, response) {
      res.send(response.clientToken);
      });
    });

Returns a string which contains all authorization and configuration information your client needs to initialize the client SDK to communicate with Braintree.

**Receive a payment method nonce from your client**

First, I will explain to you what Payment method nonce means. Payment method nonce is a secure, one-time-use reference to payment information. It's the key element that allows your server to communicate sensitive payment information to Braintree without ever touching the raw data. For paying by credit card it is very important to take care of the credit card data of the customer. This method does not save date. It represents the costumer payment authorization and sends this authorization to our server.
 
`var nonceFromTheClient = req.body.payment_method_nonce;`

With this line of code, you can set the payment method to Payment Method nonce. 

Create a transaction
The next step is to create a transaction. The following code create a transaction with the payment methode nonce. 
gateway.transaction.sale({
  amount: "10.00",
  paymentMethodNonce: nonceFromTheClient,
  options: {
    submitForSettlement: true
  }
}, function (err, result) {
});

In this example we set a fix price of 10 euros. The payment method is selected in the next line. The option subitForSettlement determines whether an authorized transaction is submitted for settlement. 

After this few lines of code you can start a transaction without any credit card information. The Braintree sandbox registers the transaction and displays it in the dashboard. The next step should be to create all information that are needed to create a transaction which works with real account information. 

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/transactions_braintree.PNG?raw=true)

In this picture you can see that there were transactions in the amount of 70 euros.
When you want to pay by Credit Card you have to enter some data. The following data are important to pay with your credit card:

*  Cardholder
*  Cardnumber
*  Expiry Date
*  CVV

All this information need to be given. It should be possible that the customer set this information in die web frontend. After that, all information should be summarized into one object. 
At this Point, paying with the credit card does not work anymore. I do not find a way to create this object successfully. So, the Braintree sandbox do not get any Costumer Information. In the next section, I will briefly show some variants that I have tried.

**Troubleshooting**

The following section shows a variant how I tried to pass the required information. I will explain what is being done here.
The source code will be executed if you click on the button with the VISA logo.
 
    router.get('/braintree_payment_start', function(req, res, next) {
      // CREATE DATABASE CONNECTION
      var db = mysql.createConnection({
          host: conf.paymentdb.host,
          user: conf.paymentdb.user,
          password: conf.paymentdb.password,
          database: conf.paymentdb.db
      });
      var nonceFromTheClient = req.body.payment_method_nonce;

      // PARSE URL
      var cardNo = url.parse(req.url, true).query.cardNo;
      var code = url.parse(req.url, true).query.code;
      var urldata = url.parse(req.url, true).query.orderid;
      var orderid = JSON.parse(urldata);

The first part is self-explanatory. Here the variables are set. I get the information for the credit card number and the CVV also from the URL.

    let creditCardParams = {
        number: cardNo,
        expirationDate: '06/2022',
        cvv: code
    };

In this part I tried to set the credit card parameters. In this example I have set a fix expiration Date but the card number and the CVV are variable. 
 
    function sqlquery(callback){
        var sqlorderid = orderid.id;
        var sqlquery = "SELECT price, currency, description FROM orders WHERE orderid = " +    mysql.escape(sqlorderid);

        db.query(sqlquery, function (err, result){
          if(err){
            res.render('error', { error: err });
          };

        callback(result);
        var invoice = orderid.id;
        var price = result[0].price;
        var description = result[0].description;
        var currency = result[0].currency;

In this part I get the information from the mySQL-Database and write this information in Variables. 

    gateway.customer.create({
        customerId: "131866"
        firstName: firstname
        lastName: lastname,
        streetAddress: street,
        locality: city,
        postalCode: citycode,
        countryCodeAlpha2: "DE"
     }, function (err, result) {
        });

In this part I set the Information for the customer and saved it in a new customer object. I have set the customer id with a fixed value and all the other values are variable. Before you start the Payment service you can change the customer id also to a variable value. You can use for example the first column (Id column) from the mySQL database as a costumer id.  

    gateway.creditCard.create(creditCardParams, function (err, response) {
    });
      gateway.paymentMethod.create({
        paymentMethodNonce: nonceFromTheClient,
        options: {
            verifyCard: true,
            verificationMerchantAccountId: "useYourMerchantId",
          }
        }, function (err, result) {
          if (result.success) {
            console.log('---varification complete---');
          }
          else {
            console.log('---verification failed---');
            console.log(err);
          }
      });

Now I create a new credit card and set all information in this object. Here I also hand over the credit card parameters, which I have defined in the function before. The option verify card should verify all the information I hand over. Braintree evaluates the correctness of the credit card number and checks whether the expiration date has been exceeded. If the verification was successful you get an information on your console that the Verfification was successful. You also get informend, when the Verification was failed. You have the choice to enable CVV rules on the Braintree Control Panel.
Many banks approve transactions even if the address information or Card Verification Value (CVV) included with the transaction doesn’t match what they have on file. Braintree offer customizable Address Verification System (AVS) and CVV rules as part of the Basic Fraud Tools, so you can help ensure that only authorized users of a credit card are able to make purchases. We use only CVV.
Where you can enable CVV rules:
1. In your Braintree sandbox account you navigate to settings then to Processing and then to Fraud Tools
2. Under AVS or CVV, click options
3. Here you can select the AVS or CVV criteria
4. At the end click save

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/CVV_AVS.PNG?raw=true)
 
Here you can see all criteria you can chooce:

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/CVV_Options.PNG?raw=true)
 
When you submit a transaction or verification request for a new payment method, Braintree pass the address and CVV information that we have provided to the issuing bank. If the bank approves, their approval response will also include AVS and CVV response codes. These codes indicate whether the numeric values in the address and CVV match their records.

    gateway.transaction.sale({
        amount: price,
        paymentMethodNonce: nonceFromTheClient,
        options: {
          submitForSettlement: true
        }
    }, function (err, result) {
        if (result.success) {
          console.log('---Payment complete---');
        } else {
          console.log('---Payment failed---');
        }
       });
    });
    }
  sqlquery(function(){
  });
});

In the last step I start a transaction. If I now complete the order there are no error messages on the console, but it loads without stopping. So, I have only one option. End the process in the console. Because of this, there are no error messages I think he is still waiting for values needed to hand over.
 
    gateway.customer.create({
       customerId: "131866"
       firstName: firstname
       lastName: lastname,
       streetAddress: street,
       locality: city,
       postalCode: citycode,
       countryCodeAlpha2: "DE"
    }, function (err, result) {
       })

There are many ways to set the values for customer, credit cards and payment methods. I tried different ways. One variant was to create a customer with a special payment method. 

    gateway.customer.create({
       firstName: firstname,
       lastName: lastname,
       paymentMethodNonce: nonceFromTheClient
    }, function (err, result) {
      result.success;
      result.customer.id;
      result.customer.paymentMethods[0].token;
      });

This function sets the payment method specifically for the customer. Two functions are summarized. 

**Go live**

If you will use the system live you need to create a production account. You must consider that the production account is not linked to the sandbox account. So, before you go live with the service make sure that the production account settings mirror the ones in your tested sandbox configuration. 
In next step, update your server configuration.

    var gateway = braintree.connect({
      environment: braintree.Environment.Production,
      merchantId: "YOUR_PRODUCTION_MERCHANT_ID",
      publicKey: "YOUR_PRODUCTION_PUBLIC_KEY",
      privateKey: "YOUR_PRODUCTION_PRIVATE_KEY"
    });

You can find the merchantId, publicKey and the privateKey in the same place as in the sandbox account. 

**Summary:**

Implement a credit card payment service is very complex. You have to make sure that all information can provided to the Braintree sandbox account or the Braintree Production Account. I think I made a mistake while sending the data to the Braintree server. Maybe you can start at this point later in the project again


