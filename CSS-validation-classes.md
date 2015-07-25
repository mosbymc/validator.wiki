Because validator.js runs off classes and attributes, there are several CSS class definitions that need to be added to the website for the validator to properly display certain DOM elements. The file validator.css defines all the classes that are used by the validator, whether for functionality or just decoration.

However, all class definitions are the barest possible so anyone using the validator can define their own style. For instance, using the validator.css file, even though an invalid input will be marked as such, no styling is applied by the class definition. Feel free to add styles to any of the class definitions in validator.css, but do not remove any of the existing ones. Any classes that do not have any styles applied to them are used solely for decorative purposes.

If you would prefer to start with some styling applied to the classes and then change it later, use the file "forms.css" as it has style applied to all the class definitions.

Below are the list of the classes contained in the validator.css file.

***
**.alignInput** - Used by the validator when the "groupByInput" class has been used to grouping the error messages at the input level.
 
**.errorMessage** - Used by the validator on the basic fixed postioned error message divs.

**.hideMessage** - Used for hiding all fixed error containers - help text and basic error message divs.

**.showMessage** - Reverse of the .hideMessage class.

**.hideGroupedErrors** - This style is used by the validator when when the "data-grouperrors" attribute has been used to group the error messages at the form level. It should initially be added by the developer on the div container where the error messages will be added.

**.showGroupedErrors** - Reverse of the .hideGroupedErrors class.

**.groupHighlight** - Used to highlight error messages that are associated with whichever input the mouse is currently hovering over when they are grouped at the form level.

**.hInputGroup** - Used to style the error message div when the "groupByInput" class has been used to group error messages at the input level for left/right locations.

**.vInputGroup** - Used to style the error message div when the "groupByInput" class has been used to group error messages at the input level for top/bottom locations.

**.errorSpan** - Used to wrap individual error messages when grouped by form.

**.inputGrpErrorSpan** - Used to wrap individual error messages when grouped by input.

**.invalid** - Put on the inputs that failed validation.

**.helpText** - Used to denote/style help text containers. Should be place by the developer.



Continue to: **[API and quick reference](https://github.com/mosbymc/validator/wiki/API-and-quick-reference)**