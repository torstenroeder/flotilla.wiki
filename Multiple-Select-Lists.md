### Syntax

    Form->addField ( name , MULTISELECT [, size [, required [, array:default ]] )
    Field->addOption ( value [ , label ] )

### Description

Creates a multiple select list. This is a child class of Field. (Note: You can also enter MULTIPLE_SELECT as type.)

Use `addOption` to create an option for the list. You need to specify a `value` for the option; `label` is optional. If no label is given, the value will be displayed by default. Enter `NO_LABEL` if you want nothing to be displayed.

### Optional Parameters for Select Lists

* **size** - The size of the select list, or: how many options are visible without scrolling. Default is _AUTOSIZE_ (= equal to the number of options, maximum of _AUTOSIZE_LIMIT_, which is set to 10 by default).
* **required** - One of (REQUIRED | OPTIONAL). Default is OPTIONAL.
* **default** - The preselected list option, identified by its value. Default is NO_DEFAULT (NULL).

### Parameters for List Options

* **value** (required) - The option value.
* **label** (optional) - the label of your radio button. Default is `value`.

### Example

    ->addField ('favnum',MULTISELECT)
      ->setLabel ('My favourite numbers are')
        ->addOption (1)
        ->addOption (2)
        ->addOption (3);

http://flotilla.elitepiraten.de/test_multiple.php