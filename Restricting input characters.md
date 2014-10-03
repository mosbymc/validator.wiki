### Input Character Filters

If you would like to restrict the type of characters a user can type into an input, add a class called "restrictInput" and a data-attribute called "data-inputtype" to the input element. The possible values are: numeric, nonNumeric, alphaNumeric, printable, and printableNonNumeric. Multiple restriction types can be use in conjunction if delimited by comma. 


The validator will listen for the keypress event on that input and restrict or allow each character as it is typed by the user. When multiple values are used, the input character must pass all the restrictions or it will not be printed to the input.


    <input type="text" id="zip" data-type="zip" class="restrictInput" data-inputType="alphaNumeric"/>

### Input types

**numeric**

**nonNumeric**

**alphaNumeric**

**nonAlphaNumeric**

**printable**

**printableNonNumeric**