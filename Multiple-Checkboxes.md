### Syntax

    Form->addField ( name , MULTICHECKBOX [ , required [ , array:default ] ] )
    Field->addOption ( value [ , label ] )

Syntax before 2013-09-11:

    Form->addField ( name , MULTIPLE_CHECKBOX [ , required [ , array:default ] ] )
    Field->addOption ( value [ , label ] )

### Description

Creates a multiple checkbox. This is a child class of Field.

Use addOption to add a checkbox to the field.

### Optional Parameters

* **required** - One of (REQUIRED | OPTIONAL). Default is OPTIONAL.
* **default** - the preselected options. An array with the corresponding values must be given. Default is NO_DEFAULT (NULL).

### Parameters for Checkboxes ###

* **value** (required) - the value of that checkbox.
* **label** (optional) - the label of your checkbox. If no label is given, the value will be displayed by default. Submit NO_LABEL if you want nothing to be displayed.

### Examples

    ->addField ('favnum',MULTICHECKBOX)
      ->setLabel ('My favourite numbers are')
        ->addOption (1)
        ->addOption (2)
        ->addOption (3);

http://flotilla.elitepiraten.de/test_multiple.php
