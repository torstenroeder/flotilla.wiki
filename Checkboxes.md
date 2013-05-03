### Syntax

    Form->addField ( name , CHECKBOX [ , value [ , required [ , default ] ] ] )

### Description

Creates a checkbox field. This is a child class of Field.

### Optional Parameters

* **value** - The value of your checkbox field. Default is NULL.
* **required** - One of (OPTIONAL | REQUIRED). Default is OPTIONAL.
* **default** - One of (NOT_CHECKED | CHECKED). Default is NOT_CHECKED.

### Example

    ->addField ('happy',CHECKBOX)
     ->setLabel ('Are you happy?');

http://flotilla.elitepiraten.de/test_checkboxes.php
