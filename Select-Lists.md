### Syntax

    Form->addField ( name , SELECT [ , required [ , default ] ] )
    Field->addOption ( value [ , label ] )

### Description

Creates a select list. This is a child class of Field.

Use addOption to create a select list option. You need to specify a value; labels are optional. If no label is given, the value will be displayed by default. Submit NO_LABEL if you want nothing to be displayed.

### Optional Parameters for Select Lists

* **required** - One of (REQUIRED | OPTIONAL). Default is OPTIONAL.
* **default** - the preselected list option, identified by its value. Default is NO_DEFAULT (NULL).

### Parameters for List Options

* **value** (required) - the option value.
* **label** (optional) - the label of your radio button. Default is `value`.

### Example

    ->addField ('bit',SELECT)
     ->setLabel ('My favourite bit is')
     ->addOption (NO_VALUE,'please choose')
     ->addOption (1)
     ->addOption (0);

http://flotilla.elitepiraten.de/test_select.php
