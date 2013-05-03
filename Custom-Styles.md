Modifying style attributes and classes
Methods
setClass ( $class ) – Assigns a CSS class to a form/field.
setStyle ( $style ) – Assigns style attributes to a form/field.
Predefined Classes and IDs
A Flotilla Form will always have the CSS class “flotilla” assigned, so that it will be easy to influence all subordinate elements by working with a CSS stylesheet:
.flotilla { background-color:silver; }
.flotilla input { border:1px solid gray; }
You can also identify the form by its ID, which is identical to the name you have given to the form:
#testform textarea { background-color:silver; border:1px dotted black; }
