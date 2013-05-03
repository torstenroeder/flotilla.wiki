### Syntax

    Form->addField ( name, type [ , parameter1 [ , parameter2 … ] ] )

### Description

This is the most important class for composing a form. A field is created by calling the `addField()` method and specifying its name and type. There are additional parameters that can vary from type to type, as there are individual methods for every field type. Some fields, like select lists and radio buttons, can also contain further elements.

All field methods should be called from a `Form` object.

### Example

Create a text field with 30 characters named “yourname”.

    $myform->addField ('yourname', TEXT, 30);

You can add further fields without having to refer to the form object again:

    $myform
      ->addField ('yourname', TEXT, 30)
      ->addField ('yourmail', TEXT, 50);

You can even call field methods in between:

    $myform
      ->addField ('yourname', TEXT, 30)
        ->addLabel ('Your Name')
      ->addField ('yourmail', TEXT, 50)
        ->addLabel ('Your Email');

Thus, you can minimize your code.
