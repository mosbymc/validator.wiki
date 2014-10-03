# **validator.js**
validator.js is a JQuery 1.7+ dependent validation tool that can be used to validate input elements, both as part of a form, or as a single input. While it certainly allows a developer to write their own validation rules, it also has a library of predefined rules you can use to check against, like email, phone number, zip codes, URLs, etc.

When initialized, the validator listens at the window level for specific events to start off the validation process. This means that even if you switch partial views or dynamically insert DOM elements, you'll never need to re-initialize the validator and any "new" form that is a part of the page is already being monitored by the validator.

Depending on your usage, after the initialization, you wouldn't need to write or call any functions at all. This is because the validator runs off of CSS classes and HTML data-attributes. In fact, everything beyond custom validation rules and your successful validation function is handled within the HTML, so very little coding is required.

Because validator.js uses callbacks for user defined validation rules, it is able to support asynchronous input testing. A common usage of this would be checking to see if a user name is already taken. Rather than having to submit the whole form only to find out that the username is taken, the validator will allow you to write your own asynchronous function to check the availability, and wait for the response before either submitting the form or displaying the error message.

When an input fails validation, an error message is displayed to alert the user to the problem. Standard error message divs are displayed as a fixed position element so it will not affect the layout of the dom when placed. However, there are several options available for how and where to display the error messages, so if the default display doesn't work well on your website, you can try one of the other display methods.

To get started, you'll need the validator.js and validator.css files included in your project. The validator.css file contains all the classes required by the validator either for functionality, or for you to style the elements placed on the page.


**Continue to: [Validator Initilization](https://github.com/mosbymc/validator/wiki/Validator-Initilization)**

