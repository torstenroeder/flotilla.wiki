### Syntax

    Form->addField ( name , RADIO [ , required [ , default ] ] )
    Field->addRadioButton ( value [ , label ] )

### Description

Creates a radio button container. This is a child class of Field.

Use addRadioButton to create a radio button option. You need to specify a value; labels are optional. If no label is given, the value will be displayed by default. Submit NO_LABEL if you want nothing to be displayed.

### Optional Parameters

* **required** - One of (OPTIONAL | REQUIRED). Default is OPTIONAL.
* **default** - the preselected button, identified by its value. Default is NO_DEFAULT (NULL).

### Parameters for Buttons

* **value** - the value of the button (can be numeric or string).
* **label** - the label of your radio button. Default is the radio button value.

### Example

    ->addField ('preference',RADIO)
      ->setLabel ('I prefer ...')
        ->addRadioButton ('apple','Apple')
        ->addRadioButton ('linux','Linux')
        ->addRadioButton ('windows','Windows');

http://flotilla.elitepiraten.de/test_radios.php
