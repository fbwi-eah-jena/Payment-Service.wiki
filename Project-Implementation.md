# Backend Implementation
## Step 1: Receiving MQTT messages with data
The payment service gets data everytime a order has been accepted by the ordermanager.

The payment service subscribes to MQTT messages the ordermanager publishes:

`mqttClient.subscribe('order/accept');`

As the payment service may subscribe to more than one topic it uses a if branch to define the behaviour depending on the MQTT messages topic:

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

Now when the payment service receives a MQTT message with the above mentioned topic it..

.. parses the data that came with the above mentioned MQTT message

    var jsondata = JSON.parse(message.toString());
    
    var token jsondata.token; 
    var id = jsondata.orderId;

    // this needs to be implemented by Prof. Brehm within the orderservice
    var id = jsondata.email;

.. creates a SQL query to insert the data into our database

    var orderdata = {"id":null, "json":message.toString(), "status":0, "token":token, "orderid":id};

.. queries our database to insert the data while creating a new row for every order

    var db = msysql.createConnection({
     ...
    });

    db.query('INSERT INTO orders SET?', orderdata, function(err, result){
     if (err){...}
     else {...}
    });

.. and sends out an email to the customer asking him to pay for the drink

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
Now the basic order data is written into our database, but the payment service needs addtional information from the customer that are required for checkout and invoicing:

* Order-ID (to match the additional information with the existing order id in the database)
* Forename
* Surname
* Mail (this can be removed once Prof. Brehm implemented this in the orderservice)
* Street
* City
* Citycode

The start page is rendered once the router receives a GET request with one of the following URLs:

http://localhost:3001/

    router.get('/', function(req, res, next) {
     res.render('start', ...)
    }

http://localhost:3001/start

    router.get('/start', function(req, res, next) {
     res.render('start', ...)
    }

http://localhost:3001/loremipsum

    router.get('*', function(req, res, next) {
     res.render('start', ...)
    }

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/homepage.png?raw=true)

This HTML form submits the customer data via GET request to our HTTP server.

First the payment service checks if the order id that has been submitted has been paid already by..

..writing the query that contains the payment status using mysql.escape to prevent SQL injections

    var sqlquery = "SELECT price, status, json FROM orders WHERE orderid = " + mysql.escape(sqlorderid);

.. executing the query on our database

      var query = db.query({sql: sqlquery})

I used a simple if branch to define the behaviour of the payment service once the query has been executed:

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



If the order **has been paid already** the payment service will render the start page and inform the customer about the already paid order.

![](https://raw.githubusercontent.com/fbwi-eah-jena/Payment-Service/master/images/paid.png)



If the order **has not been paid** the data is

.. parsed

    var orderid = url.parse(req.url, true).query.orderid;
    var name = url.parse(req.url, true).query.name;
    var mail = url.parse(req.url, true).query.mail;
    var firstname = url.parse(req.url, true).query.firstname;
    var lastname = url.parse(req.url, true).query.lastname;
    var street = url.parse(req.url, true).query.street;
    var city = url.parse(req.url, true).query.city;
    var citycode = url.parse(req.url, true).query.citycode;

.. written into a SQL query

    var sqlquerydata = "UPDATE orders SET " +
     "firstname = " + mysql.escape(firstname) + ", "+
     "lastname = " + mysql.escape(lastname) + ", "+
     "street = " + mysql.escape(street) + ", "+
     "city = " + mysql.escape(city) + ", "+
     "citycode = " + mysql.escape(citycode) +
     " WHERE orderid = " + mysql.escape(sqlorderid);

.. and pushed to the database

    db.query(sqlquerydata, function(err, result){
     if(err) {...}
     elese {...}   
    };

## Step 4: Providing data for the overview page

Now that all data has been collected the overview page will give the customer an overview about his order. To provide the overview page the backend needs to push the data into the view engine by..

.. writing the data into variables

    // this variables have been defined above
    var orderid = url.parse(req.url, true).query.orderid;
    var name = url.parse(req.url, true).query.name; 

    // this is hard coded as the mqtt message does not provide this information yet
    // Prof. Brehm needs to add this to the orderservice
    var juice = {name: 'Banenensaft', price: '2 EUR'};
    var puree = {name: 'Erdbeepüree', price: '2 EUR'};
    var pieces= {name: 'Banenenstücke', price: '1 EUR'};

.. pass the variables into the render function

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

First the payment service must initialize the PayPal Express Checkout:

    var paypal = Paypal.init(
     conf.account.paypal.user,
     conf.account.paypal.pass,
     conf.account.paypal.signature,
     conf.account.paypal.returnurl,
     conf.account.paypal.cancelurl,
     true);

Please check [this part of the documentation](https://github.com/fbwi-eah-jena/Payment-Service/wiki/Starting-the-Payment-Service#paypal-api-configuration) for more information about the initialization.

The payment service is using the paypal.pay function for the payment process. The function needs 5 parameters:

 * invoice number (we use the order id as invoice number)
 * price (hard-coded to 5 EUR as the orderservice does not provide a price yet)
 * description
 * currency (is always EUR)
 * requireAddress ("requireAdress": true / false)

We get the first four parameters querying our database by

.. writing a sql query that uses mysql.escape to prevent SQL injections

    var sqlquery = "SELECT price, currency, description FROM orders WHERE orderid = " + mysql.escape(sqlorderid);

.. executing the query on our database

    db.query(sqlquery, function (err, result){
    if(err){...}
    else{...}

.. and writing them into variables

    // this variable has been defined before
    var invoice = orderid.id;

    var price = result[0].price;
    var description = result[0].description;
    var currency = result[0].currency;

Now the payment service can start the payment process:

    paypal.pay(invoice, price, description, currency, true, function(err, url){
     if(err){...}
     else{
      // this will redirect to either "returnurl" or "cancelurl" (see Paypal.init)
      res.redirect(url)
     }
    });

Finally the payment service checks if the payment was successful or unsuccessful by..

.. parsing the URL that was provided by PayPal

    var token = url.parse(req.url, true).query.token;
    var payerid = url.parse(req.url, true).query.PayerID;

.. using the paypal.detail function with the both variables above as parameters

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

When the **payment was successful** the payment service..

.. writes a query that sets the status of corresponding order id to "1"

    sqlquery = 'UPDATE orders SET status = 1 WHERE orderid = ' + mysql.escape(invoiceNumber);

.. executes the query on the database

    db.query(sqlquery, function(err, result){
     if(err){...}
     else{...}
    });
    
.. publishes a MQTT message with the topic "payment/done" and the orderid as data

    const mqttClient = mqtt.connect(conf.mqttbroker);
    mqttClient.publish("payment/done", invoiceNumber);

.. renders the success page

    res.render('paymentsuccess');

When the **payment was not successful** the payment service..

.. renders the error page

    res.render('paymentfail');

## Implementation Braintree Payments
# Frontend Implementation
## Styleguide
## Views
## Responsive Web Design with Media Queries
