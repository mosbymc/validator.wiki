##**Display Options:**

By default, all error messages will be displayed all the time next to the inputs that failed validation. There are a few options available to change the way the error message are displayed.

**Hover**

To make the error message only display when hovering over a specific input, add a class to the parent element  for form validation or the individual input for input validation called “hover”. This will hide the error message div when not hovering over an input that failed validation.

    <fieldset id="form1" class="formValidate hover" data-formaction="submitThisForm">
 
 
**Group by input**

You can also group all the errors in a statically placed div next to each input rather than have fixed positioned divs that “stack” out from the input in whatever direction is specified. To group errors by input, add a class to the parent container for form validation or the input for single input validation called “groupByInput”.

    <fieldset id="form1" class="formValidate groupByInput" data-formaction="submitThisForm">
 
 

**Group by form**

If you would like to group all the errors in a div rather than display them next to each input, you need to make a container element for the error messages. You can place the container anywhere on the page and style it however you like. The parent form needs an added class called “data-grouperrors” with the value set to the id of the error container.  By default, only the error messages are moved into the group container, so to indicate which error belongs to which input, each input should have an attribute called “data-errorprefix”, the value of which will the prepended to the error message and can be used to tie each error message to the input it’s referring to.

    <fieldset id="fieldValidate3" class="formValidate highlightErrors" data-formaction="submitThisForm" data-grouperrors="showErrors">
       <legend>Group Validation</legend>
       <div id="showErrors" class="hideGroupedErrors">
          <h3 class='errorMsg'>There was a problem with your request.</h3>
       </div>


Continue to: **[Error Message Placement](https://github.com/mosbymc/validator/wiki/Error-message-placement)**