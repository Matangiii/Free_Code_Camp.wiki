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








