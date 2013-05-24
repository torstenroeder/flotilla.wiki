A Form is the basic object which you will always need to begin with a Flotilla form. Flotilla always starts with Form().

### Syntax

    new Form ( name [ , action [ , method ] ] )

### Description
Creates a form object. You need to define a name for it, which will be used for the HTML form name and id. By default, Flotilla will configure all scripts to return all submitted forms to themselves for further data evaluation, but you can also define a target address if you need to submit the form data to another address.

### Parameters

* **name (required)** - the name of your form. Will be inserted as @id in the form element and appear as form title by default.
* **action** - the target URL. Default is `$_SERVER['SCRIPT_NAME']`. Will be inserted as @action of the form element.
* **method** - one of [POST, GET].

### Hints
If you use POST method, any GET parameter that corresponds to a field name will be used to pre-fill the fields.

### Methods
The following methods belong to the Form class and can be used for input/output actions.

* **evaluate()** - Evaluates the user input, if any data was posted.
* **HTMLOutput()** - Returns a HTML output.
* **run ()** - Evaluates the user input and returns a HTML output.

### Example

http://flotilla.elitepiraten.de/test_common.php
