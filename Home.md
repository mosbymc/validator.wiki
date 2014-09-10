# **validator.js**
validator.js is a JQuery-dependent validation tool that can be used to validate input elements, both as part of a form, or as a single input. Because the validator runs on data attributes and classes, no programming is required for basic usage. validator.js  also supports custom validation rules and successful validation function via callbacks, as well as many other options and features.

When an input fails validation, an error message is displayed to alert the user to the problem. Standard error message divs are displayed as a fixed position element so it will not affect the layout of the dom when placed. 

*** 

##**CSS classes:**

The validator applies classes to the various elements it uses so you can apply custom styling to these objects. All inputs that have failed one or more validation rules are given a class of “invalid”. Use this to style the input with a red border or any other visual indicator of failed validation. The error message divs are given a class called “errorMessage”, and when grouped, the error message container is given a class called “groupedErrors”.


