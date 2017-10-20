# Welcome to the Firebase-Basics wiki!

This code is needed for connection with firebase which is available for Google user at [Firebase](https://console.firebase.google.com/)

**ALL THE CODE WHICH I AM WRITING IS FOR THIS HTML **
THIS IS CORE FILE ,
ACTUAL FILE IS FORMATTED USING _LABEL TAG &PARAGRAPH TAG _

**HTML**

`<form id="contactform">`

`<input type="text" name="name" id="name" required>`

`<input type="text" name="company" id="company">`

`<input type="text" name="email" id="email" required>`

`<input type="text" name="phone" id="phone">`

`<textarea name="message" id="message" rows="5" required></textarea>`

`<button type="submit">Submit</button>`

`</form>`


As you get HTML Code of this project JavaScript  

**Step 1 :** We will perform user defined event on submit button clicked . To do that we need to implement the submit button and for that we will use JavaScript .

**JS**

`document.getElementById('contactform').addEventListener('submit',submitForm);`


Here we call element having id `contactform` and added a listener _on submit_ and a callback to function submitForm .
Simply this means that when we click on submit button submitForm methid will will called. 

**Step 2 :** As submitForm method will called on submit button click. So we will click create that method.

**JS**

`function submitForm(e) {`

	`e.preventDefault();`

`}` 


e.preventDefault() is method which is used to prevent the form to be submitted .

**Step 3 :** As we had disabled form submission and wrote our own function But we hadn't wrote anything in our function. Now we will write our own function.
On form submit we get the values from text field same will will do here also .We will retrieve all the values from all the text field using JavaScript.

**JS**

`function submitForm(e) {`

	`e.preventDefault();`

	`var name = getVal("name");`

	`var company = getVal("company");`

	`var email = getVal("email");`

	`var phone = getVal("phone");`

	`var message = getVal("message");`

`}`

`function getVal(id){`

	`var x = document.getElementById(id).value;`

	`return x;`

`}`


Here I wrote a function _(getVal)_ to retrieve value from input box .

will continue . . . . 

