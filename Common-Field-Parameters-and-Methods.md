### Common Parameters

* **name** (required) - the name of the field. Appears in HTML @id and HTML @name.
* **type** (optional) - one of (TEXT | TEXTAREA | CHECKBOX | MULTIPLE_CHECKBOX | RADIO | SELECT | MULTIPLE_SELECT ). Default is TEXT.
* **required** (optional) - One of (REQUIRED | OPTIONAL). Determines whether the field will be accepted without any value. Default is OPTIONAL.

### Common Methods

* **setLabel** - sets a label for the field. Default is NULL.
* **getLabel** - Returns the label of the field.
* **setClass** - sets a CSS class for the form. Equivalent to HTML @class.
* **setStyle** - sets a CSS style information for the form. Equivalent to HTML @style.
