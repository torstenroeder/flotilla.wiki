Modifying displayed text and titles
Methods
setLabel ( $label ) – Sets the label of a form/field.
setTitle ( $title ) – Sets the title (= quickinfo or tooltip) of a form/field.
setDescription ( $description ) – Sets the description of a form/field.
Labels, Names, Titles, Descriptions, IDs
A Form, as well as a Field, has three properties that seem very similar: name, id, title and label.
The label is displayed before a field and describes its content. Labels are optional: if no label is given, the name will be displayed instead. If you want no label to be displayed, you can explicitly assign the label NO_LABEL.
The name is used within Flotilla to identify a field object. The name is also used in its HTML representation. It will be displayed instead of a label when a label is not defined.
The description is displayed below a field by default. Descriptions are optional only.
The title, if provided, will be displayed as a quickinfo. Titles are optional only.
The id is defined only by Flotilla and is invisible. A form's ID will always be equal to it's name, while all field IDs consist of the form name and the field name, separated by a hyphen. This might be useful when working with stylesheets.
