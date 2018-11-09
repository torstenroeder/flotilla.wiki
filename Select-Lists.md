### Syntax

    Form->addField ( name, SELECT [, required [, default ] ] )
    Field->addOption ( value [, label ] )
    Field->addOptionsFromTable ( table, value_column, title_column [, where_statement [, db_connection]] )

### Description

Creates a select list. This is a child class of Field.

Use addOption to create a select list option. You need to specify a value; labels are optional. If no label is given, the value will be displayed by default. Submit NO_LABEL if you want nothing to be displayed.

### Optional Parameters for Select Lists

* **required** - One of (REQUIRED | OPTIONAL). Default is OPTIONAL.
* **default** - the preselected list option, identified by its value. Default is NO_DEFAULT (NULL).

### addOption parameters

* **value** (required) - the option value.
* **label** (optional) - the label of your radio button. Default is `value`.

### addOptionsFromTable parameters

* **table**: a table from which to import options.
* **value_column**: the column to be inserted as field value (usually an ID).
* **title_column**: the column to displayed in the title. Can also be a compound value, like "concat(firstname,' ',lastname)". Important: Column names with whitespace need to be written in \`...\`.
* **where_statement**: a SQL WHERE statement for filtering a table column.
* **db_connection**: a database handler.

example:

    addOption ('contacts','contact_id','contact_name','`contact_name` LIKE 'A*', $db_connection);

remark: if you use the 5th parameter, a database connection must be declared before.

    $db_connection = mysql_connect('example.com', 'mysql_user', 'mysql_password');

### Example

    ->addField ('bit',SELECT)
     ->setLabel ('My favourite bit is')
     ->addOption (NO_VALUE,'please choose')
     ->addOption (1)
     ->addOption (0);

http://flotilla.elitepiraten.de/test_select.php
