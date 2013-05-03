    Field->addCondition ( type, parameter )

### type EXCLUDED_CHARS
* **parameter**: a string that contains the excluded characters.

### type ALLOWED_CHARS
* **parameter**: a string that contains allowed characters, or one of the following:
ALPHABETIC, ALPHANUMERIC, CIPHERS, NUMERIC, PHONE, DOMAIN, EMAIL, URL
* example: http://flotilla.elitepiraten.de/test_conditions.php

### type FORMAT
* **parameter**: DOMAIN, EMAIL, WEBSITE

### type REGEX
* **parameter**: a regular expression

### type REPLACE
* **two parameters**: a regular expression and a replacement string.
* example: http://flotilla.elitepiraten.de/test_replace.php

### type TYPE
* **parameter**: one of INTEGER, REAL

### type DATE
* **parameter**: a regular expression or one of the following:
* ENGLISH: corresponds to m/d/yy or mm/dd/yyyy
* GERMAN: corresponds to d.m.yy or dd.mm.yyyy

### type VALUE
* **one parameter**: one of POSITIVE, NEGATIVE, NOTPOSITIVE, NOTNEGATIVE, NOTZERO
* **two parameters**: GREATER_THAN + float number, LESS_THAN + float number, MIN + float number, MAX + float number, EQUALS + float number
* example: http://flotilla.elitepiraten.de/test_type.php

### type LENGTH
* **two parameters**: MIN + float_number, MAX + float number, EQUALS + float number
