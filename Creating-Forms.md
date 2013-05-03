A Form is the basic object which you will always need to begin with a Flotilla form. Flotilla always starts with Form().

## Syntax

    new Form ( name [ , action [ , method ] ] )

## Description
Creates a form object. You need to define a name for it, which will be used for the HTML form name and id. By default, Flotilla will configure all scripts to return all submitted forms to themselves for further data evaluation, but you can also define a target address if you need to submit the form data to another address.

The HTTP method is set to POST by default. The GET method is not really implemented and will probably produce funny results.

## Parameters

| $name     | the name of your form | required | no default              |
| $action   | the target URL        | optional | $_SERVER['SCRIPT_NAME'] |
| $method   | POST,GET              | optional | POST                    |

## Methods
The following methods belong to the Form class and can be used for input/output actions.

evaluate () - Evaluates the user input, if any data was posted.

HTMLOutput () - Returns a HTML output.

run () - Evaluates the user input and returns a HTML output.