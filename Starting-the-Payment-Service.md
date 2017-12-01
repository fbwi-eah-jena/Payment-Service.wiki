# Database Setup
## Creating the Database and required Columns
You can create the database by using the following code:

`CREATE DATABASE paymentdb;`
    
To create the required columns you can use this code:

    CREATE TABLE paymentdb.orders (  
    id int(10) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    token varchar(255),
    json varchar(255),
    orderid varchar(255),
    price int(10),
    currency varchar(255) DEFAULT 'EUR',
    description varchar(255),
    status int(10) NOT NULL,
    firstname varchar(255),
    lastname varchar(255),
    street varchar(255),
    citycode int(10),
    city varchar(255)
    );

## Preparing the Payment Service

The _Payment-Service_ uses a .JSON config file to store the database name, the host adress, password and username. The config file (configdb.json) is located in root folder of the _Payment-Service_. Please alter this values depending on your database configuration:

    "paymentdb" : 
       {
          "host" : "YOUR HOST ADRESS"
          "user" : "YOUR USERNAME"
          "password" : "YOUR PASSWORD"
          "db" : "YOUR DATABASE"
       }

# PayPal API Configuration

The _Payment-Service_ uses a .JSON config file to store the PayPal API Credentials. The config file (configdb.json) is located in root folder of the Payment Service. Please alter this values before starting the _Payment-Service_:
     
    "paypal" :
       {
          "user" : "YOUR USERNAME" 
          "pass" : "YOUR PASSWORD"
          "signature" : "YOUR API KEY"
          "returnurl" : "YOUR RETURN URL"
          "cancelurl" : "YOUR CANCEL URL"
       }

You can find additional information about creating a PayPal business account for use with the _Payment-Service_ [here](https://github.com/totaljs/node-paypal-express-checkout/blob/master/readme.md#paypal-account).

# Braintree API Configuration

First of all, you need to create a Braintree sandbox account. To create this account, you can use the following link. [Create Braintree sandbox account](https://sandbox.braintreegateway.com/login) 

Use the index.js file to store the Braintree API Credentials. The index file is located in the routes folder of the Payment Service. Please alter this values before starting the _Payment-Service_:
 
    var braintree = require("braintree");

    var gateway = braintree.connect({
       environment: braintree.Environment.Sandbox,
       merchantId: "useYourMerchantId",
       publicKey: "useYourPublicKey",
       privateKey: "useYourPrivateKey"
    });

MerchantID:

You can find your merchantId, if you navigate to Account and then click on Merchant Account Info.

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/MerchantID.PNG?raw=true)

Public Key:

To find your Public Key navigate to Settings and then to API Keys. On the top of the page you can find your Public Key. If no API keys appear, click Generate New API Key.


Private Key: 

To find your Private Key navigate to Settings and then to API Keys. In the API Keys Section, click View under the Private Key Column

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/Public_Private.PNG?raw=true)


# Nodemailer Configuration

The _Payment-Service_ uses a .JSON config file to store the credentials of your SMTP server. The config file (configdb.json) is located in root folder of the Payment Service. Please alter this values before starting the _Payment-Service_:

    "email" :
       {
          "host" : "YOUR HOST",
          "port" : "YOUR PORT",
          "secure" : true / false,
          "auth" :
          {
             "user": "YOUR USERNAME",
             "pass": "YOUR PASSWORD"
          }
       }

You can find additional information about the nodemailer configuration for use with the _Payment-Service_ [here](https://nodemailer.com/about/).

**Keep in mind that Nodemailer only works with SMTP. POP3 or IMAP are NOT supported.**

# Starting the Application
To start the Payment Service simply navigate into the root folder of the _Payment-Service_ and type this into your console:

`$ npm start`

Please note that the database and the MQTT need to be started to successfully run the Payment Service. Check the console for MQTT and Database connection status. If everything is connected it should look like this:

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/service.PNG?raw=true)

# Use Payment Service without the MQTT Broker

The MQTT Broker controls the communication between the machines. So, if you want to use the Payment-Service without this communication you have to make sure that all data transferred from MQTT will be transferred on another way. 
An example is the orderID. The OrderID is transmitted with MQTT message to the Payment-Service. Without the MQTT message you need to wright the OrderID manually in the database.

In the following picture you can see all columns of the table you should have already added:

![Table](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/DB.PNG?raw=true)

If you have to use the Payment-Service without MQTT you have to fill in the following colums yourself:
* token
* json
* orderId

The values ​​come from the order service and must be entered manually in the database.

Another example is the MQTT message, which was send when the payment is done or not done. If you want to make sure that it does not come to an error, you must handle with these messages. 
