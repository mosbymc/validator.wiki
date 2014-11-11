**Call before validation function**

The form can have a function that is called before validation.  This is done in much the same way that the data-formaction works. Add an attribute called “data-beforevalidate” and set the value to the string name of the function you want to be called without the open/close parens. 

    <fieldset class="formValidate" data-beforevalidate="functionName">

Or, if the function is namespaced inside of an object, you would set the value as:

    <fieldset class="formValidate" data-beforevalidate="objectNamespace.functionName">

Note that the validator will be able to execute any namespaced function as long as it is **not** inside of another function, but just a vanilla object.

If there is any work that needs to be done before the validator is run, it can be done in this function. When the before validate function is done running, callback with a value of true to continue validation or false and validation will not be run on the form.  This can be used as another way to dynamically turn off validation, but unlike removing the “validate” class, this can be non-deterministic as it can done at runtime after the action button has been clicked.

The call before validation functionality works just like the custom rule functionality. Like the custom rules, the call before validation function will take in three parameters. The first is the form element currently being validated wrapped in a JQuery object. This parameter is for your use should you need the form object inside the function. The second parameter is the options that have been set on your form for validation and need to be left untouched and returned to the validator in the callback function. The last parameter is the callback function and should be used to return to the validator.

The callback function takes three parameters when you’re ready to return to the validator. The first is a boolean used to indicate if the validation should proceed. The second and third parameters are the form element and options that were passed to your call before function.


    function callBeforeExample(form, options, callback) {
       alert("Call before validating");
       callback(true, form, options);
    }

Continue to: **[Validation completed event](https://github.com/mosbymc/validator/wiki/Validation-completed-event)**