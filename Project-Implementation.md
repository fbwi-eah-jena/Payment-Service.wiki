# Environment Setup
This part of the documentation describes what software needs to be installed in order to successfully run the service(s).
## Node.js
### What is Node.js?
Node.js is an asynchronous event driven JavaScript runtime, that is designed to build scalable network applications. Node.js is built on Chrome’s V8 JavaScript engine and allows us to run JavaScript code server-sided.
### Why Node.js?
As the other services like the Orderservice or the Ordermanager were already written in JavaScript using Node.js as runtime environment, we decided to use Node.js as well. Also Node.js’s capability of executing JavaScript server-sided fulfilled our requirements perfectly.
### Installing Node.js
1. Download the latest Node.js installer for your operating system from https://nodejs.org/en/
2. Install Node.js using the previously downloaded installer by following the installation instructions
You can test if Node.js was installed by typing this into your console:

`$ node`

If Node.js is installed successfully it should look like this:

[[images/wiki_001.PNG]]

***

## MySQL Database
### General Information
We needed to set up a database in order to handle the data that is used during the payment process. As we already had experiences with MySQL databases we decided to use one. To simplify the installation of the MySQL database we used XAMPP. XAMPP has MySQL database already installed and provides an easy to use user interface that is called phpMyAdmin.

### Install the MySQL npm module
Navigate into the payment service root folder and type this into your console:

`$ npm install mysql`

The node package manager should now install express.

If you need further information regarding the mqtt npm module please visit the [corresponding npm page](https://www.npmjs.com/package/mysql).

### XAMPP & MySQL Database Installation
1. Download the latest XAMPP installer for your operation system from https://www.apachefriends.org/de/index.html
2. Install XAMPP using the previously downloaded installer by following the installation instructions
# Starting the MySQL Database
1. Start the XAMPP Control Panel which is located in the installation directory

[[images/wiki_002.PNG]]

2. Start the MySQL database by clicking on the corresponding start button

[[images/wiki_003.PNG]]

3. Start the Apache Webserver that provides the MySQL database user interface by clicking on the corresponding start button

[[images/wiki_004.PNG]]

### Starting phpMyAdmin
To start the user interface you need the ip address of the server the mysql database and the apache webserver are installed on. The user interface is used to configure your future databases. Implying the MySQL database is installed on your local machine you simply need to follow this url: http://localhost/phpmyadmin/index.php

If everything works fine you should see the phpMyAdmin user interface

[[images/wiki_005.png]]

Congratulations! You have successfully installed your MySQL database for later use.

***

## MQTT
### What is MQTT?
MQTT is a connectivity protocol for machine-to-machine or IoT communication that was designed to be extremely lightweight. MQTT clients subscribe to specific topics they are interested in. Once another client publishes a message with the mentioned topic, the client that subscribed to this topic will receive the MQTT message that was published. This communication is handled by the so called MQTT broker. The MQTT broker needs to be installed first in order to handle MQTT subscriptions respectively MQTT publishes.

[[images/wiki_006.png]]
### Installing the MQTT npm module
Navigate into the payment service root folder and type this into your console:

`$ npm install mqtt`

The node package manager should now install express.

If you need further information regarding the mqtt npm module please visit the [corresponding npm page](https://www.npmjs.com/package/mqtt).

### Installing the MQTT-Broker (Mosquitto)
There are several [online hosted MQTT-Broker](https://www.hivemq.com/try-out/) but we decided to host our own. To do so wie decided to use Mosquitto as MQTT Broker.

1. Download the latest Mosquitto Installer for your operation system from the [Mosquitto homepage](https://mosquitto.org/)
2. Install MQTT using the previously downloaded installer by following the installation instructions. **Notice that you need additional files to run the MQTT broker which can be downloaded following the links that are provided during the installation**

Congratulations! You have successfully installed the MQTT broker for later use.

### Starting the MQTT Broker
For Windows: You can start the MQTT broker by starting the mosquito.exe which is located in the installation folder.

If you need further information regarding MQTT please visit the [MQTT homepage](http://mqtt.org/)

***

## Express
### What is Express?
Express is a light-weight web application framework using the MCV architecture server-sided. Express is necessary to run the payment service.
### Installing Express

Navigate into the payment service root folder and type this into your console:
 
`$ npm install express`

The node package manager should now install express.

If you need further information regarding express please visit the [Express Homepage](http://expressjs.com/de/) or the [GitHub documentation](https://github.com/expressjs/express/)

***

## Other dependencies
There are some npm modules that need to be installed in order to run the payment service. Please install all all modules listed here: 

### Installing nodemailer
The nodemailer module is responsible for sending out emails within the payment service.

To install nodemailer, navigate into the payment service root folder and type this into your console:
 
`$ npm install nodemailer`

The node package manager should now install express.

If you need further information regarding nodemailer please visit the [Nodemailer Homepage](https://nodemailer.com/about/).

### Installing the url module
The url module is responsible for parsing urls within the payment service.

To install the url module, navigate into the payment service root folder and type this into your console:

`$ npm install url`

The node package manager should now install the url module.

If you need further information regarding the url module please visit the [corresponding npm page](https://www.npmjs.com/package/url).

### Installing the paypal-express-checkout module
The paypal-express-checkout module is responsible for the paypal payment process.

To install the url module, navigate into the payment service root folder and type this into your console:

`$ npm install paypal-express-checkout`

The node package manager should now install the paypal-express-checkout module

If you need further information regarding the url module please visit the [GitHub documentation](https://github.com/totaljs/node-paypal-express-checkout).

***

## Editor
# Backend Implementation
## Step 1: Receiving MQTT messages with data
The payment service gets data everytime a order has been accepted by the ordermanager.

First the application subscribes to MQTT messages the ordermanager publishes:

`mqttClient.subscribe('order/accept');`

As the payment service may subscribe to more than one topic i used a if branch to define the behaviour depending on the MQTT messages topic:

    mqttClient.on('message', (topic, message) => {
     ...
     if(topic == "order/accept"){
      // Step 2
     };
    };

## Step 2: Processing the data & sending email

Now when we receive a MQTT message with the above mentioned topic we..

.. parse the data that came with the above mentioned MQTT message

    var jsondata = JSON.parse(message.toString());
    
    var token jsondata.token; 
    var id = jsondata.orderId;

    // this needs to be implemented by Prof. Brehm within the orderservice
    var id = jsondata.email;

.. create a SQL query to insert the data into our database

    var orderdata = {"id":null, "json":message.toString(), "status":0, "token":token, "orderid":id};

.. query our database to insert the data while creating a new row for every order

    var db = msysql.createConnection({
     ...
    });

    db.query('INSERT INTO orders SET?', orderdata, function(err, result){
     if (err){...}
     else {...}
    });

.. and send out an email to the customer asking him to pay for the drink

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

Now that all data has been collected the overview page will give the customer an overview about his order. To provide the overview the backend needs to push the data into the view engine by..

.. writing the data into variables (this is hard-coded as the MQTT message from the orderservice does not provide this information yet)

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

## Implementation PayPal Express Checkout
## Implementation Braintree Payments
# Frontend Implementation
## Styleguide
## Views
## Responsive Web Design with Media Queries
