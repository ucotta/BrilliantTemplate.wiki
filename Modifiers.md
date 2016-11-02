# Modifiers
Change the presentation of the information or take actions like condiciontals.
It can be used in TID and AID, but not in JSID.

The estructure is:

tid="var:modifier1:modifier2:morifier3..."
aid="var:modifier1:modifier2:modifier3...:

## String modifiers
Change the string result:

* **upper**: to upper case
* **lower**: to lower case
* **cap**: capitalize first word, lower the rest of the text.
* **fullcap**: capitalize all words after lower it.
* **fullcapES**: capitalize all words after lower it with spaniard grammar rules. 
Example: never capitalize some words like "de", "las murallas de ávila" will be trasformed in "Las Murallas de Ávila")

## Date modifiers
The date are show in en_US format with this format:  mm/dd/yyyy hh:mm:ss.

* **date**: return only DATE part of a date, for example 10/22/2016
* **date/es_ES**: return only date part in spanish, for example 22/10/2016
* **time**: return time, example: 12:33:44
* **date/es_ES/format=**: return date for locale es_ES using the format following the equal sign. Example: "date/es_ES/format=EEEE, d ‘de’ MMMM, yyyy" will return "Viernes, 28 de octubre, 2016". Check NSDateFormatter for format information.

## String escape
Strings exect in JSID are HTML escaped, the JSID are not escaped.

* **raw**: doesn't escape the string.
* **urlescape**: escape the string using URL encoding format.
* **htmlescape**: escape the string using HTML encoding, default for non JSID data.

## Number/Currency format

* **currency**: Format an amount with locale format using symbol.
* **currency/locale**: Format an amount with locale format using symbol (ex: currency/es_ES).
* **decimal**: Format a number with .decimal NumberFormatter format using current locale.
* **decimal/locale**: Format a number with .decimal NumberFormatter format using custom locale.
* **decimal/locale/fractions**: Format a number with .decimal NumberFormatter format using custom locale and with a fixed number or fractions numbers.

Example filters:
```
Default locale with en_US and value = 1020.30

value/currency = $1,020.30
value/currency/es_ES = 1.020,30 €
value/decimal = 1,020.30
value/decimal/es_ES = 1.020,30
value/decimal/es_ES/4 = 1.020,3000
value/decimal/en_US/0 - 1,020
```

Full example:
```
dictionary:   ["total": 12345.4]
template:     <span class"amount" tid="total:currency/es_ES"></span>
result:       <span class"amount">12.345,40 €</span>
```


## Conditionals
There are not classic condicional in Brilliant, but you can select witch text will be rendered using the next modifiers.


* **empty**: Include the tag if the variable is empty (for list).
* **!empty**: Include the tag if the variable is not empty (for list).
* **!nil**: Include the tag if the variable is not nil.
* **nil**: Include the tag if the variable is nil.


* **true**: Include the tag if the variable is true or has something.
* **false**: Include the tag if the variable is false or has nothing.

Example: 

```
dictionary:   ["items": []]
template:
	<h2 tid="items:!empty">There are items</h2>
	<h2 tid="items:empty">There are not items.</h2>
	<div tid="items">
		<span tid="id></span>: <span tid="title"></span>
	</div>

result:
       <h2>There are not items.</h2>
```


