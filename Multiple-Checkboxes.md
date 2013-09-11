### Syntax

    Form->addField ( name , MULTICHECKBOX [ , required [ , array:default ] ] )
    Field->addOption ( value [ , label ] )

### Description

Creates a multiple checkbox. This is a child class of Field. (Note: You can also enter MULTIPLE_CHECKBOX as type.)

Use addOption to add a checkbox to the field. You need to specify a value; labels are optional. If no label is given, the value will be displayed. Submit NO_LABEL if you want nothing to be displayed.

### Optional Parameters

* **required** - One of (REQUIRED | OPTIONAL). Default is OPTIONAL.
* **default** - the preselected options. An array with the corresponding values must be given. Default is NO_DEFAULT (NULL).

### Parameters for Checkboxes ###

* **value** (required) - the value of that checkbox.
* **label** (optional) - the label of your checkbox. Default is `value`.

### Examples

    ->addField ('favnum',MULTIPLE_CHECKBOX)
      ->setLabel ('My favourite numbers are')
        ->addOption (1)
        ->addOption (2)
        ->addOption (3);

http://flotilla.elitepiraten.de/test_multiple.php
