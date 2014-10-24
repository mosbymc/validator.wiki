##**Initialization:**
To initialize the validator all that is required is to call the init function:

    validator().init()

Ideally this is done in your parent view after the document first loads. Because the validator listens to the input and click events at the document level, it does not need to be initialized again until the user switches web pages. Switching partial views or dynamically inserting DOM elements does not require re-initialization.

When initialized, the validator listens for the click events on buttons for form validation, and the input, focus, and blur events for individual input validation and help text. It will also listen for keypress events if you want to restrict the type of characters allowed in an input box. 

If you would like to have the validator listen for a different event for input validation, simply pass in an array of the events to the init function. For instance, to make the validator listen for the change event, the initialize function would be called as:

    validator().init([“change”]);


You can read more about wiring up the validator to listen to other event types on the [Adding new event listeners](https://github.com/mosbymc/validator/wiki/Adding-new-event-listeners) page.



**Continue to: [Basic Usage](https://github.com/mosbymc/validator/wiki/Basic-Usage)**