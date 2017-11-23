The second view was much more difficult to implement. The intention was to build an overview with all order details, display them in a table, and design a radio selection with the two possible payment methods PayPal and Credit Card.

![](https://github.com/Zyzz53/Payment-Service/blob/master/public/images/overviewpage.png)

# Creating a Table including the Order Details
Constructing the table did not actually constitute a problem for our advanced programming skills. We created a table with two rows, one labelled ‘Zutat’ and the other one ‘Preis’. In the different columns we included the variables from the database for the different ingredients and the related prices. In a last step we injected the price in total and styled the table appropriately.
```
.container
  form(method='get', action='/paymentstart')
    .row
      h1 <u>I4.0 Paymentservice Demo</u>
      div
        h2 Deine Bestellübersicht für Order-ID #{id} :
        h3
          table
            tr
              th #
              th Zutat
              th Preis
            tr
              td 1
              td
                span #{juice}
              td
                span #{pricejuice}
```
# Selection of Payment Methods 
The main difficulty now was to realize the radio selection of the payment methods. If the payment method ‘PayPal’ is selected, the customer should be directly navigated to PayPal by clicking the button just positioned below. Otherwise, if he chooses to square up the account with his credit card, there must appear an input form for the credit card details and by clicking on the mentioned button the user should be redirected to the payment service of his credit card provider.

To begin with, we inserted two radio input fields representing the various kinds of payment.  The decision for radio inputs is based on the fact, that the customer must decide which of the methods he would like to choose but he can only choose either one. We assigned numerous values to the fields. Aside the type ‘radio’, we determined values of the respective method, preselected the PayPal payment with ‘checked=true’ and attached the execution of a JavaScript function I will explain later on. 
```
div
  h2 Zahlungsart
  .cc-selector
    input#PayPal(type='radio', name='payment-method', value='card',
    checked='true', onclick='show2()')
    label.drinkcard-cc.PayPal(for='PayPal')
    input#visa(type='radio', name='payment-method', value='card',
    onclick='show1();mark(this)')
    label.drinkcard-cc.visa(for='visa')
```
Thereafter we built two labels to include clickable icons with the possibility to change its color once the customer picked his preferred payment method. For this purpose, we wrapped the individual elements in specific classes. Responsible for greying out the non-selected icon is mainly the function ‘input: active {opacity: 0.9}’ and ‘input: checked’. Also, we filled within the class ‘drinkcard-cc’ the values for the attribute ‘filter’ with ‘brightness(1) grayscale(1) opacity(0.5)’. With the attribute ‘display: inline-block’ we achieved to bring both labels in one line remaining them clickable.
```
.cc-selector input:active +.drinkcard-cc{opacity: .9;}
.cc-selector input:checked +.drinkcard-cc{
    -webkit-filter: none;
       -moz-filter: none;
            filter: none;
}

.cc-selector input:focus +.drinkcard-cc,
.cc-selector input:checked +.drinkcard-cc {
  border: 20px solid #e5e5e5;
}

.drinkcard-cc{
    cursor:pointer;
    background-size:contain;
    background-repeat:no-repeat;
    display:inline-block;
    width:100px;height:70px;
    -webkit-transition: all 100ms ease-in;
       -moz-transition: all 100ms ease-in;
            transition: all 100ms ease-in;
    -webkit-filter: brightness(1) grayscale(1) opacity(.5);
       -moz-filter: brightness(1) grayscale(1) opacity(.5);
            filter: brightness(1) grayscale(1) opacity(.5);
}
```
# Additional Input-Form for Credit Card Details
Now, it was time to head for the major difficulty, to show a separate input form once the customer selects the Visa payment option. The additional input form should be supposed to collect the credit card details for further processing of the payment. Our first task was to create a function via JavaScript that allows us to show a ‘div’ as soon as the user triggers an event. In this case the event was clicking the button of either payment method. We gave the container the ID ‘show-me’. So, the whole process works as follows. When the customers clicks on the payment option ‘PayPal’ the function ‘document.getElementByID(‘show-me’).style.display=’none ’ will be executed which results in making the div ‘show-me’ with the credit card form practically invisible hence we changed the attribute ‘display’  from default to none.   In contrast, selecting the option ‘Visa’ the function ‘document.getElementByID(‘show-me’).style.display=’block’ will be executed resulting in displaying the div normally.
```
function show1(){
  document.getElementById('show-me').style.display ='block';
  document.getElementById('show-button').style.display ='none';
}
function show2(){
  document.getElementById('show-me').style.display = 'none';
  document.getElementById('show-button').style.display ='block';
}
```
We also included in this solution an additional button to process the payment inside the ‘show-me’ div that is displayed together with the input form and at the same time disabling the button for the PayPal payment. Of course, we implemented the relative function analogously to the ones mentioned above.
The input field’s itselfs were realized in a similar manner like on the first view, although we were facing some problems with locating three input fields in one single column without losing its functionality and simultaneously making the fields look pretty.
The issue was mainly, that always at least one of the fields was displayed either too many in the column or slid in the next line. One attribute, that was very helpful in solving this problem was the ‘clear: both’ attribute. The ‘clear’ attribute is often used in combination with the ‘float’ attribute. In general elements are floated, when the programmer needs two block elements aside each other. So, floating elements creates an empty space on the opposite allowing other elements to claim the remaining space. Normally if you float element A and B, the following element C is very likely to float in the remaining space in the line above as well. Even though you did not attach the float attribute to the element C.

![](https://github.com/Zyzz53/Payment-Service/blob/master/public/images/floatWrong.PNG)

Now, with the attribute ‘clear: both’ you indicate that both sides of the element simply cannot be adjacent to earlier floated elements. The result will be, that the cleared element is pushed below the floated elements. In this way we designed the whole section for the credit card details and adjusted the individual input fields.

![](https://github.com/Zyzz53/Payment-Service/blob/master/public/images/floatRight.PNG)

Furthermore, we added some select-elements for the expiry date of the credit card. The implementation was quite easy.  We added them to the formatting-classes ‘input-group’ and ‘columnOneThird’ for the general adjustment mentioned above, and after that, included all appropriate options. In addition, we integrated a placeholder by means of another option with the label ‘Monat’ and ‘Jahr’, and assigned different attributes you can see below to let them act as a placeholder. In fact, the placeholder option has no value that could be passed to the backend, the selection is disabled and finally, to fulfill the function as a label as well, the option is preselected.
```
.columnOneThird2.input-group
    select
      option(value='', disabled='', selected='') Monat
      option(value='01') Januar
      option(value='02') Februar
      option(value='03') März
      option(value='04') April
      option(value='05') Mai
      option(value='06') Juni
      option(value='07') Juli
      option(value='08') August
      option(value='09') September
      option(value='10') Oktober
      option(value='11') November
      option(value='12') Dezember
```
In order to finish the design of this view we had to solve one last issue. The selection of two different payment methods implies two different links for the further processing of the payment, too. One solution could have been to write a JavaScript, to change the link for further processing with an ‘if-then logic’. But we chose another solution.  Due to the fact, that we implemented two completely separate buttons, we could customize each of them freely. We simply appended the attribute ‘formaction’ to the button of the ‘show-me’ div (for the payment via credit card) and set the value to ‘/jakobsURL’. As soon as the user clicks on the button, he gets redirected to the URL for the credit card payment instead of the URL linked with PayPal.
The result of the form for the credit card details you can see below.

![](https://github.com/fbwi-eah-jena/Payment-Service/blob/master/images/Credit.PNG)
