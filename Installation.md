### Download

Download the current version directly from the GitHub repository: [flotilla-master.zip](../archive/master.zip)

Unpack the contained folder “flotilla” to a folder on your web directory. You must have PHP5 installed to make Flotilla work.

### Initialisation

Then, create a PHP script in the same folder and include “flotilla/ini.php”, like this:

    require_once 'flotilla/ini.php';

Within this script, you can now use all Flotilla classes to create and evaluate forms.

### Quickstart

Assume you want a basic form where a user can submit a comment.

All you have to do is to create a Flotilla instance, add the desired form elements, and run it:

    $testform = new Form ('hello_world');
    $testform
      ->addField ('name', TEXT, 50, REQUIRED)
      ->addButton (SUBMIT);
    echo $testform->run ();

These few lines create a form named “hello_world” with a text field “comment”. The field is 50 characters long, and entering a value is required. Additionally, a submit button is created. Finally, the run() method returns a HTML output of the complete form. On submitting the form, Flotilla will evaluate the user input and tell the user whether his input was valid or not.
You can instruct Flotilla to save user inputs to a database, to a textfile, or to the user session, or to send it to an e-mail address.
