**INTRODUCTION TO FORM INPUT** 

--> JS core functions:
1. User interactivity 
   -> ability of a user to perform an action when using an application
   -> e.g. click, scroll, submit forms, hover, copy, cut , paste, zoom
   -> all these actions performed by a user are called *events*
2. Reactivity
   -> ability to automatically load data without a manual refresh
   -> social media

   *workflow*
1. Provide a user with a form to fill basic salary and benefits 
2. User will submit the form
3. JS waits for an event to occur (the event is form submission) and is triggered to extract basic salary and benefits values from the form
4. JS is triggered to do all tax computations e.g gross salary , nhif, nssf, nhdf, taxable income, payee and net pay 
5. JS gives back the output to html to display in a table 

*form* -> takes in user input 
*table* -> displays intended output 

*id* -> an attribute used by JS to uniquely identify and target a HTML element 
*document.getElementByID()* -> a function used to target a HTML element by its unique id attribute 
document.getElementByID('test') 

*addEventListener()* -> a function that enables JS to listen for events

*document.getElementByID().value*  -> used to extract / pass values coming to / from form inputs or form elements
    -> used only with forms
*document.getElementByID().innerHTML* -> used to extract / pass values to / from any other HTML element apart from a form 


document.getElementByID('basic_salary') -> JS has access to an element with the id basic_salary
document.getElementByID('basic_salary').value -> JS has access to an element with the id basic_salary and can extract whatever value is filled from that form input

| 100000 |

*event.preventDefault()* -> a function meant to prevent the default behaviour of the browser after 
an event occurs
-> The default behaviour of the browser after an event occurs is to refresh
-> so event.preventDefault() prevents the page from refreshing after form submission 


**Project completion task**
1. Complete the output of the remaining tax values in the table -> nssf ,nhdf , taxable income,
    payee, netpay
2. Style your application accoordingly to reflect a modern tax calculator outlook -> getting a
navbar , footer -> also style and resize your form and table

*Navbar* -> name of the application , at least 2 links e.g link to kra itax or any other tax info related website
*footer* -> copyright message 
-> Feel free to go beyond the above requirements 
-> Look for tax calculators online and try to borrow design approaches
-> Also have context of tax info e.g. how nhif ,nhdf, payee e.t.c is calculated 
-> additionally you can add latest tax changes as reflected by the Finance bills 
look at the link below to see designs:
 https://wagemaster.co.ke/paye-calculator-kenya-2/ 


