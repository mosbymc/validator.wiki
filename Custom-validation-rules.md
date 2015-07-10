**Custom validation rules**

To add custom validation rules to an input, use the “data-customrules” attribute. The value should be a comma delimited list of functions for the validator to call when validating the specific input. 

    <input type='text' data-customrules="customRuleExample"/>

Or, if the function is namespaced inside of an object, you would set the value as:

    <input type='text' data-customrules="objectNamespace.customRuleExample"/>

This works the same way as the data-type attribute; it take a comma delimited list of custom validation function names, without the open/close parentheses, and tests the input against them. Note that the validator will be able to find and execute any namespaced function only as long as it is "publicly" accessible.

When calling the custom rule functions, three parameters will be passed to the function. The first parameter is the input currently being tested wrapped in a JQuery object. It does not need to be used or returned, but if your custom function is generic enough to be used on multiple inputs, then you can use the object without having to make a custom rule for each input. The second parameter is an object that represents the current state of validation for that input. Nothing needs or should be done with this parameter save returning it through the callback function. The last parameter is the callback function. 

After your custom rule tests the input, use the callback function to return to the validator. The callback function takes two parameters. The first parameter should be an object specifying if the input passed the validation rule, and if not what the error message to be displayed is. It can optionally take in a width parameter if you want to change it from its default value. If the input passed the custom validation rule, no message or width is required. The second parameter is a validation state for the input that was passed into your custom rule.

    function customRuleExample(obj, vState, callback) {
       try {
          if (obj.val().length < 1) {
             callback({ valid: false, message: "Failed custom rule.", width: 150 }, vState);
          }
          else {
             callback({ valid: true }, vState);
          }
       }
       catch {
          callback({valid: false, message: "Failed validation"}, vState);)
    }

Note the logic is wrapped in a try catch for the custom validation rule. I highly recommend doing this for all custom validation rules where there's a chance for exceptions due to the "submit" button being disabled while the validator is validating a form. Although the validator itself has many try/catch statements, it cannot make assumptions on how you want to handle validation when an exception is thrown; maybe you want to go ahead and allow the input to pass, or maybe you default to a failed validation whenever an exception occurs. Regardless of how you wish to handle the exception, if it is not caught, the "submit" button will not be re-enabled, and thus the form will not be able to be submitted again without a page refresh.

Continue to: **[Restricting character input](https://github.com/mosbymc/validator/wiki/Restricting-input-characters)**