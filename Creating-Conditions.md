Conditions determine how your fields interacts with user inputs. In most cases they validate the content submitted by a user. In other words: They restrict the number of possible inputs to the number of reasonable inputs.

### Syntax

    Field->addCondition ( type, parameter )

### Description

Creates a condition for the specified field.

### Parameters

* **type** (required) - the condition type (see below).
* **parameter** (required) - parameters required by the condition type (see below).

### Example

    ->addField ('mail',TEXT)
      ->setLabel ('Your E-Mail Address')
        ->addCondition (FORMAT,EMAIL);

more examples: http://flotilla.elitepiraten.de/test_conditions.php
