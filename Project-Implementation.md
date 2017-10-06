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
# General Information
We needed to set up a database in order to handle the data that is used during the payment process. As we already had experiences with MySQL databases we decided to use one. To simplify the installation of the MySQL database we used XAMPP. XAMPP has MySQL database already installed and provides an easy to use user interface that is called phpMyAdmin.
# Installation
1. Download the latest XAMPP installer for your operation system from https://www.apachefriends.org/de/index.html
2. Install XAMPP using the previously downloaded installer by following the installation instructions
# Starting the MySQL Database
1. Start the XAMPP Control Panel which is located in the installation directory

[[images/wiki_002.PNG]]

2. Start the MySQL database by clicking on the corresponding start button

[[images/wiki_003.PNG]]

3. Start the Apache Webserver that provides the MySQL database user interface by clicking on the corresponding start button

[[images/wiki_004.PNG]]

# Starting phpMyAdmin
To start the user interface you need the ip address of the server the mysql database and the apache webserver are installed on. The user interface is used to configure your future databases. Implying the MySQL database is installed on your local machine you simply need to follow this url: http://localhost/phpmyadmin/index.php

If everything works fine you should see the phpMyAdmin user interface

[[wiki/images/wiki_005.png]]
[[images/wiki_005.png]]
[[images/wiki_005.PNG]]

Congratulations! You have successfully installed your MySQL database for later use.
## MQTT
## Editor
# Backend Implementation
## Implementation PayPal Express Checkout
## Implementation Braintree Payments
# Frontend Implementation
## Styleguide
## Views
## Responsive Web Design with Media Queries
