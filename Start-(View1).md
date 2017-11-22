The first view during the paying process is generally a form, which collects the personal information from the customer. This website is required for the further payment process and is the very beginning of the payment process.

![](https://github.com/Zyzz53/Payment-Service/blob/master/public/images/homepage.png)

# Toggling the Background
On top is a button to toggle the background connected with a piece a JavaScript. The intention of the button is to switch the background once the user clicks on it from a fancy light-hearted layout to a more discreet layout with the logo of the Ernst-Abbe-Hochschule Jena. …
We gave the button a unique style with CSS including a ‘:hover’-function to dynamically change the color and the opacity of it as you can see in the code snippet below.
```
#btnback {
  position: absolute;
  left: 80%;
  width: 5em;
  background-color: rgba(200,200,200, 0.5);
}

#btnback:hover{                
  background-color: rgba(200, 200, 200, 0.9);
  border: 1px solid #66b40a;
}
```
# Background Container with Input-Fields
The next step was to create a ‘container’ consisting of a form, where the customer needs to fill in his personal information like first- and last, name, address, city code and the obtained order-ID. So, we built numerous input fields each for one information. Also, we added various effects to these input fields. At first, we imported several suiting icons and appended them to the beginning of the input line. If you click on a field, the icon changes its color. Then, we built a specific logic for the input fields. As a result, the customer can only type letters in the ‘name’-field and only five digits in the ‘city code’-field, for example. If the customer tries to make a wrong input like ‘Arnold 666’ or a non-existing city code like ‘8008135’ he gets an error message and the icon turns red like it does, when he forgets to fill in some required information. A code snippet from the input fields and how we realized the color changes in CSS, you’ll find enclosed.
```
.container
  form(method='get', action='/payment')
    .row
      h1 <u> I4.0 Paymentservice Demo </u>
      h3 Persönliche Daten
      .input-group.input-group-icon
        input(type='text', placeholder='Vorname', name='firstname', autocomplete='on',
         pattern="([a-zA-Z]{3,30}\s*)+", autofocus='', required='')
        .input-icon
          i.fa.fa-user
```
```
input:focus, select:focus, button:focus {outline: none;}
input:invalid {color: red;}
input:valid {color: green;}
select {color: gray; }

input:focus + .input-icon i {
  color: #66b40a;
}
```
The next challenge was to adjust the size of the fields, with the result that there 	can be several input fields displayed on the same line, while they need to remain clickable und properly working. So, we divided each line with various ‘Divs’. To each of them we attached a different width. For example, for the first one, we specified two divisions, one with a width of 67% and the next one with 31%. Additionally, we the set the attribute ‘float’ of the smaller field to ‘right’ and displayed it ‘inline-block’. The last element of this view is a button processing the entered data and navigating the customer to the overview of the order. Finally, we applied a suiting style to the button and added a charming hover effect. You can see the settings attached.
```
button {                      /*default format for buttons*/
  width: 40%;
  padding: 1em;
  line-height: 1.4;
  background-color: white;
  border: 2px solid #e5e5e5;
  border-radius: 15px;
  box-sizing: border-box;
  transition-duration: 0.4s;
  box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2),
              0 6px 20px 0 rgba(0, 0, 0, 0.19);
}
```