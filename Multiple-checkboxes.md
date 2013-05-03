### Syntax

    Form->addField ( name , MULTIPLE_CHECKBOX [ , required [ , array:default ] ] )
    Field->addOption ( value [ , label ] )

### Description

Creates a multiple checkbox. This is a child class of Field.

Use addOption to add a checkbox to the field. You need to specify a value; labels are optional. If no label is given, the value will be displayed. Submit NO_LABEL if you want nothing to be displayed.

### Optional Parameters

* **required** - One of (REQUIRED | OPTIONAL). Default is OPTIONAL.
* **default** - the preselected options. An array with the corresponding values must be given. Default is NO_DEFAULT (NULL).

### Example

http://flotilla.elitepiraten.de/test_multiple.php
