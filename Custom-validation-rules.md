**Custom validation rules**

To add custom validation rules to an input, use the “data-customrules” attribute. The value should be a comma delimited list of functions for the validator to call when validating the specific input. 

    <input type='text' data-customrules="customRuleExample1,customRuleExample2"/>

Or, if the function is namespaced inside of an object, you would set the value as:

    <input type='text' data-customrules="objectNamespace.customRuleExample"/>

This works the same way as the data-type attribute; it take a comma delimited list of custom validation function names, without the open/close parentheses, and tests the input against them. Note that the validator will be able to find and execute any namespaced function only as long as it is "publicly" accessible.

When calling the custom rules, the validator will pass the context as the input element that is currently being validated. That means that the keyword "this" will refer to the input element. The validator will also pass a single parameter, a callback into the validator to be used once your custom function has completed.

After your custom rule tests the input, use the callback function to return to the validator. The callback should be passed on object specifying if the input is valid for that function, and custom message to display if its not valid, and an optional width value for the width of the error span/div to change it from the default width.

    function customRuleExample(callback) {
       try {
          if ($(this).val().length < 1) {  //fails validation, passing back all parameters including the width param
             callback({ valid: false, message: "Failed custom rule.", width: 150 });
          }
          else {
             callback({ valid: true });  //passed validation, only need to pass back "valid" param inside object
          }
       }
       catch {
          callback({valid: false, message: "Failed validation"});
    }

Note the logic is wrapped in a try catch for the custom validation rule. I highly recommend doing this for all custom validation rules where there's a chance for exceptions. Although the validator can catch an exception thrown in a synchronous custom rule, an asynchronous rule is another matter. Since it's impossible for the validatior to know whether a custom function is synchronous or asynchronous beforehand, and you may want a exceptions in a different manner than the validator, make sure to wrap all code that can potentially fail in a try/catch.

Continue to: **[Restricting character input](https://github.com/mosbymc/validator/wiki/Restricting-input-characters)**