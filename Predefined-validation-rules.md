validator.js has an internal library of predefined validation rules. These are all fairly generic rules that can be used to test fields that are commonly found on web forms. With the exception of applying a required rule to a field, which is done by adding data-required to the input, all predefined validation rules are added in a comma delimited list under the data-type attribute. Listed below are each of the rules and what they test against.

    <input type="text" id="website" data-requiredfield data-validationrules="url"/>


**data-required:** Returns true if the field is a non-empty string.

**email:** Returns true if the string entered has the general structure of an email.

**name:** Returns true if the field contains only letters and at least four characters.

**phone:** Returns true if the field contains ten digits with each section of the phone number separated by "()", "-
", or " ".

**numeric:** Returns true if all characters in the input are numeric only.

**zip:** Returns true if there are five digits in the input.

**date:** Returns true if value is a date comprised only of digits - American or European formats both accepted.

**url:** Returns true if the value has the same structure as a basic url.

**password:** Returns true if value has at least one uppercase letter, one lower case letter, and one digit, and is a minimum of eight characters.

Continue to: **[Custom validation rules](https://github.com/mosbymc/validator/wiki/Custom-validation-rules)**