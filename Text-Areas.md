Text Areas
### Syntax

    Form->addField ( name, TEXTAREA [ , rows [ , required [ , default ] ] ] )

### Description

Creates a textarea. This is a child class of Field.

### Optional Parameters

* **rows** - The displayed number of rows. Default is 5.
* **required** - One of (REQUIRED | OPTIONAL). Default is OPTIONAL.
* **default** - The default text of the textarea. Default is NO_DEFAULT (NULL).

### Example

    $myform->addField ('comment', TEXTAREA, 5);

http://flotilla.elitepiraten.de/test_textarea.php
