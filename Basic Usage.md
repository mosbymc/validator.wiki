##**Basic usage:**
validator.js  runs off of data attributes and classes, so no programming is required unless you want to have a custom validation rule. Validating both the form and input level require many of the same attributes and classes, but there are a few distinctions.

***

###**Form validation:**
To use the basic form validation, you do not actually need a form surrounding the input elements; any common parent element like a div or fieldset will work just as well. The parent element needs only one class to be validated: “formValidate”. Although there are additional options that can be supplied (which will be covered later), this is the only class necessary for basic usage. Putting the validate class on the parent element allows the user to remove the class from one or all forms on the page and effectively turn off validation dynamically since the validator won’t work on any form that doesn’t have this class.

    <fieldset id="fieldValidate1" class="formValidate" data-formaction="submitThisForm">
 
The action button on the form will need a data-attribute called “data-form”. The value should be set to the id of the parent div that has the “formValidate” class. This tells the validator which parent element contains all the inputs to be validated, and allows multiple forms on one view to be validated independently.

    <input type="submit" id="groupSubmit" value="Submit" data-form="groupValidate1"/>
 
Any inputs inside the parent element that should be validated against the validator’s [internal library of validation rules](https://github.com/mosbymc/validator/wiki/Predefined-validation-rules) needs a “data-type” attribute. This value should be a comma delimited list of the validation rules to test against that input. The data-type attribute uses a library of validation rules to test the value of the input. As an example, if you have an email input, then the attribute should be set as “data-validationrules= email’”.  If the email input is also a required field, add an attribute called “data-required” and the validator will check for input too.

    <input type="text" id="zip" data-required data-validationrules='zip' />

The above will work for text inputs, drop-down inputs as long as the default value equals zero, and radio button groups. In the case of radio buttons, it will validate that a value has been selected.
 
When validating an input, if it is a required field, and it fails the required validation, no other rules will be tested against that particular input. Only if the field passes the required validation or if it isn’t a required field will the remaining rules be tested.

If you don’t want to use the library of validation rules or have a need to write your own rule, you can do that with the “data-customrules” attribute which is covered in its own [wiki page.](https://github.com/mosbymc/validator/wiki/Custom-validation-rules)

Finally, for the form to take action when validated, an attribute called “data-formaction” is used on the parent element. The value should be set to a string name of your success function. For instance, if you want to make an AJAX call to the controller with the contents of the form on successful validation, and you named that AJAX function “formSubmit()”, then the data-formaction attribute should be set to “formSubmit” – no open/close parentheses. After validation occurs, if all input elements passed validation, then the formSubmit() function is called.

    <fieldset id="fieldValidate1" class="formValidate" data-formaction="formSubmit">
 
***

###**Input Validation:**
Validating a single input is similar to validating a form, except all attributes and classes are put on the input itself and it is tested against the input event by default unless you pass in another event for the validator to listen for. In this case, the input requires a class called “inputValidate”. As in form validation, if you want to turn validation off for an input, simply remove the inputValidate class and it will not be tested.

    <input type="text" id="name" data-validationrules="name" class="inputValidate"/>

The input also requires the same data-type attribute as a form input requires and it is used in the same way. Supply a comma delimited list of the validation rules to test against, and on each input event for that element, it will be tested against whichever rules were specified. If multiple validation rules are specified, beyond required, and the input fails several of them, the error messages for each failed rule will be displayed.


Continue to: **[Error Message Display Options](https://github.com/mosbymc/validator/wiki/Error-message-display-options)**