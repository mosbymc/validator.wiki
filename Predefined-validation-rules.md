validator.js has an internal library of predefined validation rules. These are all fairly generic rules that can be used to test fields that are commonly found on web forms. With the exception of applying a required rule to a field, which is done by adding data-required to the input, all predefined validation rules are added in a comma delimited list under the data-type attribute. Listed below are each of the rules and what they test against.

    <input type="text" data-requiredfield/>
    <input type="text" data-validationrules="url"/>
    <input type="text" data-min="200"/>
    <input type="text" data-max="100000"/>
    <input type="text" data-maxchecked="3"/>
    <input type="text" data-minchecked="4"/>
    <input type="text" data-matchfield="password"/>


**data-required:** For inputs and drop-down, returns true if the field is a non-empty string or not a string of just whitespaces. For radio buttons, returns true if an option has been selected.

**data-min:** Returns true if the minimum value specified by the attribute is met.

**data-max:** Returns true if the maximum value specified by the attribute is not exceeded.

**data-minchecked:** Returns true if at least n number of options are selected, as specified in the attribute.

**data-maxchecked:** Returns true if no more than n number of options are selected as specified in the attribute. Each checkbox in the group requires an attribute called "data-checkboxgroup" with the shared value.

**data-matchfield:** Returns true if the input has the same value as another input. The other input's id should be the value of the attribute. Each checkbox in the group requires an attribute called "data-checkboxgroup" with the shared value.

**email:** Returns true if the string entered has the general structure of an email.

**name:** Returns true if the field contains only letters and at least four characters.

**ssn:** Returns true if the field contains only numbers and hyphens and has the same format as a nine digit social security number.

**uscurrency:** Returns true if the field contains only digits, decimals, commas, or the '$' symbol. While the '$' symbol, decimals, and commas are optional, they must be in the appropriate places.

**phone:** Returns true if the field contains ten digits with each section of the phone number separated by "()", "-
", or " ".

**numeric:** Returns true if all characters in the input are numeric only.

**zip:** Returns true if there are five digits in the input.

**date:** Returns true if value is a date comprised only of digits - MM/DD/YYYY or DD/MM/YYYY formats both accepted.

**url:** Returns true if the value has the same structure as a basic url.

**password:** Returns true if value has at least one uppercase letter, one lower case letter, and one digit, and is a minimum of eight characters.

Continue to: **[Custom validation rules](https://github.com/mosbymc/validator/wiki/Custom-validation-rules)**