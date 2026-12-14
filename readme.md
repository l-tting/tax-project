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
3. JS waits for an event to occur (the event is form submission) and picks basic and benefits from the form
4. JS is triggered to do all tax computations e.g gross salary , nhif, nssf, nhdf, taxable income, payee and net pay 
5. JS gives back the output to html to display in a table 

*form* -> takes in user input 
*table* -> displays intended output 

*id* -> an attribute used by JS to uniquely identify and target a HTML element 
*document.getElementByID()* -> a function used to target a HTML element by its unique id attribute 
document.getElementByID('test') 

*addEventListener()* -> a function that enables JS to listen for events