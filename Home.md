# **validator.js**
validator.js is a JQuery-dependent validation tool that can be used to validate input elements, both as part of a form, or as a single input. Because the validator runs on data attributes and classes, no programming is required for basic usage. validator.js  also supports custom validation rules and successful validation function via callbacks, as well as many other options and features.

When an input fails validation, an error message is displayed to alert the user to the problem. Standard error message divs are displayed as a fixed position element so it will not affect the layout of the dom when placed. 

***

##**Custom validation rules and callback functions:** 

**Call before validation function**

The form can have a function that is called before validation.  This is done in much the same way that the data-formaction works. Add an attribute called “data-beforevalidate” and set the value to the string name of the function you want to be called without the open/close parens. If there is any work that needs to be done before the validator is run, it can be done in this function. When the before validate function is done running, callback with a value of true to continue validation or false and validation will not be run on the form.  This can be used as another way to dynamically turn off validation, but unlike removing the “validate” class, this can be non-deterministic as it can done at runtime after the action button has been clicked.
The call before validation functionality works just like the custom rule functionality. Like the custom rules, the call before validation function will take in three parameters. The first is the form element currently being validated wrapped in a JQuery object. This parameter is for your use should you need the form object inside the function. The second parameter is the options that have been set on your form for validation and need to be left untouched and returned to the validator in the callback function. The last parameter is the callback function and should be used to return to the validator.
The callback function takes three parameters when you’re ready to return to the validator. The first is a boolean used to indicate if the validation should proceed. The second and third parameters are the form element and options that were passed to your call before function.
 
 

##**CSS classes:**

The validator applies classes to the various elements it uses so you can apply custom styling to these objects. All inputs that have failed one or more validation rules are given a class of “invalid”. Use this to style the input with a red border or any other visual indicator of failed validation. The error message divs are given a class called “errorMessage”, and when grouped, the error message container is given a class called “groupedErrors”.


