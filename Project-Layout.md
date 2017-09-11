When you use `channels init`, it will scaffold your project with files and folders based on the answers you provide.  The goal is to give you a starting point that is already working.

## Component Definition

This HTML file in the root folder will have a filename based on the name of your card type, such as "my-card-sample".  It contains two web component declarations -- one for the composer and one for the viewer.  The names of these web components and the classes that define them are based on that same name -- one with a "composer" suffix, the other with a "viewer" suffix.

This is the file where you will spend most of your time while developing your card. 

## channels-component.json

This is a JSON file that is used by Channels to learn more about your card, including the tag names for your composer and viewer components.  This is initialized properly by `channels init`.  But if you change the tag name of either of your components you will need to update this file.  This file also has other properties that tell Channels more about your card, such as pricing and payment information.

## bower.json

This is a standard Bower package file that describes this project.  This is initialized properly for you by `channels init`.  The `main` property in this file tells Channels what HTML import to use when injecting your component.  This file also lists all dependencies that you may have.  Typically you will not edit this file directly.  Instead, you use `bower install --save ...` to install new dependencies.  For example, if you want to use Polymer's iron-flex-layout components, you would use the command `bower install --save iron-flex-layout` and then add the appropriate `<link type="import">` directive to the top of your component definition file.

Remember that when you add a dependency using `bower` be sure to include the `--save` option so that your bower.json file will reflect that new dependency.

## polymer.json

This file is used by Polymer.  You will not need to modify it.

## LICENSE

This tells anyone looking at your project the licensing terms for using your code.  

## README.md

This is a markdown file where you describe your card for documentation purposes.

## index.html

This HTML file exists for testing purposes only.  `polymer serve` is used to initiate testing of your card locally and depends on having this file in place.  You do not need to modify it.

## .gitignore

This file tells Git which files and folders to omit when committing to this project.  It is initialized appropriately and you should not need to modify it unless you add files or folders that should not be placed under version control.  

## bower_components

This folder contains all of the Bower dependencies that you have added to your project using `bower install`.

## demo

This folder contains files needed to support local testing of your project.  You do not need to modify any of its contents.