# HTML5 and CSS

# Responsive Design with Bootstrap 

## Create a Bootstrap Headline

Code for the top: <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/css/bootstrap.min.css"/>


## Use the Bootstrap Grid to Put Elements Side By Side
![](https://i.imgur.com/FaYuui8.png)

Note that in this illustration, the `col-md-*` class is being used. Here, `md `means medium, and * is a number specifying how many columns wide the element should be. md is for a medium sized screen such as a laptop.

In an app, you would want to use `col-xs-*`, where xs means extra small.

Putting buttons next to eachother:
`<div class="row">`
    `<div class="col-xs-4"><button class="btn btn-block btn-primary">Like</button></div>`
    `<div class="col-xs-4"><button class="btn btn-block btn-info">Info</button></div>`
    `<div class="col-xs-4"><button class="btn btn-block btn-danger">Delete</button></div>`
  `</div>`

Basic Button Code:
`<button> </button>`

## Use Spans for Inline Elements

![](https://i.imgur.com/O32cDWE.png)

Spans are another way to change formatting.

`<p>Top 3 things cats <span class = "text-danger">hate:</span></p>`

## Create a Custom Heading

Use different sized columns to put two elements next to each other in a small screen.

`<div class="container-fluid">`
  `<div class="row"> <div class="col-xs-8"> `
      `<h2 class="text-primary text-center">CatPhotoApp</h2></div> `

  `<div class="col-xs-4">`
    `<a href="#"><img class="img-responsive thick-green-border" src="https://bit.ly/fcc-relaxing-cat"></a></div> `
  `</div>`

## Add Font Awesome Icons to Our Buttons

Font Awesome is a convenient library of vector icons (*.svg).

Go here for the library: [http://fontawesome.io/cheatsheet/](http://fontawesome.io/cheatsheet/)

To add FA to any app, include this code at the top:

`<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css"/>`

Add FA to the i element in order to indicate FA: 

`<i class="fa fa-info-circle"></i>`

## Responsively Style Radio Buttons

You can use the Bootstrap col-xs-* classes to style form elements. Here we used them to evenly spread out radio buttons.

## Create a Bootstrap Headline

We created a jQuery playground and set the h3 class to text-primary and text-center. Quotations go around the two classes not between.

`<h3 class="text-center text-primary">jQuery Playground</h3>`

## Misc. Bootstrap Notes

* Sometimes classes are created not for styling purposes, but in order to more easily identify and target an object or group of objects
* Can also add in ID to identify an object. Here's some example code:  `<div class="well" id="center-well">`

# jQuery

## Learn How Script Tags and Document Ready Work

Before using jQuery you must add a script element to the top of your page. 

We used the following to add a document ready function to the script: `<script> $(document).ready(function(){  }); </script>`

The code that is put inside this function will run as soon as the page loads. This is important because without your document ready function, your code may run before your HTML is rendered, which would cause bugs.

## Target HTML Elements with Selectors Using jQuery

jQuery functions start with $ ("bling").

jQuery often selects an HTML element with a selector, then does something to that element.

To use jQuery to apply the Animate.css bounce class to your button elements, your code would look like this:

`$("button").addClass("animated bounce");`

(There is a jQuery and animate.CSS library that would also need to be added in order to make this work.) 
(Could also be said "Use the jQuery addClass() function to give the classes animated and bounce to your button elements.")

The `$("button")` uses jQuery to select the button elements.  

## Target Elements by Class Using jQuery

Include the period `$(".well")` if the element you are referring to is a CSS class.

The `.addClass("animated bounce");` is a function that adds a Class to the selected elements.

## Target Elements by ID Using jQuery

Include the hash tag `$("#well")` if the element you are referring to is an ID.

## Remove Classes from an element with jQuery

Just use `.removeClass`

## Change the CSS of an Element Using jQuery

Change the CSS of an HTML element using jQuery: `$("#target1").css("color", "blue");`

_(Under what circumstances would I want to use this method rather than others to make changes?)_

## Disable an Element Using jQuery

.prop function allows you to adjust the properties of an element--including to disable it.

`$("#target1").prop("disabled", true);`

## Change Text Inside an Element Using jQuery

jQuery has a function called `.html()` that lets you add HTML tags and text within an element. Any content previously within the element will be completely replaced with the content you provide using this function. You can change the text or the HTML properties already assigned.

jQuery also has a similar function called `.text()` that only alters text without adding tags

` $("#target4").html("<em>#target4</em>")`

## Remove an Element Using jQuery

jQuery has a function called .remove() that will remove an HTML element entirely.

`$("#target4").remove();`

## Use appendTo to Move Elements with jQuery

if we wanted to move target4 from our right well to our left well, we would use:

`$("#target4").appendTo("#left-well");`

## Clone an Element Using jQuery (& Function Chaining)

If we wanted to copy target2 from our left-well to our right-well, we would use:

`$("#target2").clone().appendTo("#right-well");`

## Target the Parent of an Element Using jQuery

Parent Element: The element above the given element from which the given element inherits properties.

Use the `parent()` function to address the parent of any given element then chain together with additional functions.

`$("#left-well").parent().css("background-color", "blue")`

## Target the Children of an Element Using jQuery

Same thing as above, but use children and go in the opposite direction.

(Here, the children of my #right-well were the buttons and the parent of my #right-well was the background.)

## Target a Specific Child of an Element Using jQuery

jQuery uses CSS Selectors to target elements. target:nth-child(n) css selector allows you to select all the nth elements with the target class or element type.

Here's how you would give the third element in each well the bounce class:

`$(".target:nth-child(3)").addClass("animated bounce");` 

## Target Even Numbered Elements Using jQuery

Here's how you would target all the odd-numbered elements with class target and give them classes:

`$(".target:odd").addClass("animated shake");`

**Note that jQuery is zero-indexed, meaning that, counter-intuitively, :odd selects the second element, fourth element, and so on.**

## Use jQuery to Modify the Entire Page

Make the entire body fade out:  `$("body").addClass("animated fadeOut");`

# Projects

Use the read-search-ask methodology if you get stuck! Each project typically takes most campers a few days to do.

## Build a Tribute Page

* Build a tribute page that is functionally similar to this: https://codepen.io/FreeCodeCamp/full/NNvBQW/
* For anchor tags use `target="blank"` in order to force the browser to open the link in a new tab
* Completely use HTML and Bootstrap
* Only CSS should be setting the top margin to 60 px
* A User Story is a description of functionality from an end-user perspective. (i.e. "I can view a tribute story with a picture and text," means that the page should have both text and images.)

My notes:
* `<img>` is an in-line element, this means that it behaves differently than block elements. To center an image, nest the image between `<center> </center>` tags.
* Link to Tribute Page: https://codepen.io/Matangiii/pen/oLdRWQ

## Build a Portfolio

*

