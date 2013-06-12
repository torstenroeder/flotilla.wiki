### Syntax

    Form->addField ( name, SUBTABLE, subtable_key_column, subtable_value_column [, required] )
    Field->addRelation ( nm_table_name )

### Description

Creates a one-line text input field that can be connected to a subtable. This is a child class of Field.

The field *subtable_key_column* must correspond exactly to the subtable name.

### Optional Parameters

* **subtable_key_column** - the key column of the target table (usually an ID).
* **subtable_value_column** - the value column of the target table. Can also contain an array with one or more column names.
* **required** - one of (OPTIONAL | REQUIRED). Default is OPTIONAL.

### addRelation Parameters

* **nm_table_name**: use this method for n:m relations.


### Example

    $testform->addField ('flotilla_authors',SUBTABLE,'author_id',array('surname','forename'))
      ->setLabel ('Author')
      ->addRelation ('flotilla_titles_authors');

http://flotilla.elitepiraten.de/test_database.php
