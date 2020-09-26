# Embed jQuery

jQuery is used on 99.99% of all WordPress websites, themes and plugins use it all the time, and it is loaded everywhere. But, it also posses a big issue for the page loading. It has to be loaded first, and run first, before any other JavaScript code that uses it can run, and because of that, it is a render-blocking resource. There are no reliable ways to defer it's loading without breaking every other script on the page.

And while the embedding of JavaScript inside the main HTML content is not really recommended, embedding jQuery is one of the solutions to the render-blocking issue.

## Pros to the embedding of jQuery in HTML

* jQuery is no longer render-blocking
* Faster execution of the page

## Cons to the embedding of jQuery in HTML

* jQuery can't be cached by the browser
* It will increase the size of the main HTML by 95KB

## How this script works

