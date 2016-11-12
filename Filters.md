The filters change the presentation of the information or take actions like condiciontals.
It can be used in TID and AID, but not in JSID.

The estructure is:

tid="var:filter1:filter2:filter3..."
aid="var:filter1:filter2:filter3...:

## Internationalization
The filters that support Internationalization are found on this other page.
[Internationalization](Internationalization)

## String filters
Change the string result:

* **upper**: to upper case
* **lower**: to lower case
* **cap**: capitalize first word, lower the rest of the text.
* **fullcap**: capitalize all words after lower it.

## Date filters
The date are show in en_US format with this format:  mm/dd/yyyy hh:mm:ss.

* **date**: return only DATE part of a date, for example 10/22/2016
* **time**: return time, example: 12:33:44
* **datetime**: return date and time (default)
* **full, long, medium, short** for use Date and Time specified by DateFormatter
* **ISO8601**: Use the ISO8601 format, example: **2015-01-01T10:20:30.000Z**
* **RFC2616**: Use the RFC2616 format, example: **Thu, 20-Oct-2016 04:32:47 GMT**
* **xx_XX**: Use custom locale, example: fr_FR
* **format/XXXX**: Use custom format, example: "format/mm/dd/yyyy hh\:mm\:ss". The character ":" must be escaped with "\". The character "/" is not necessary to escape in this case.


## String escape
Strings exect in JSID are HTML escaped, the JSID are not escaped.

* **raw**: doesn't escape the string.
* **urlencode**: escape the string using URL encoding format.
* **htmlencode**: escape the string using HTML encoding, default for non JSID data.

## Number/Currency format

* **currency**: Format an amount with locale format using symbol.
* **decimal**: Format a number with .decimal NumberFormatter format using current locale.

Example filters:
```
Default locale with en_US and value = 1020.30

value/currency = $1,020.30
value/decimal = 1,020.30
```

Full example:
```
dictionary:   ["total": 12345.4]
template:     <span class"amount" tid="total:currency"></span>
result:       <span class"amount">$12,345.40</span>
```


## Conditionals
There are not classic condicional in Brilliant, but you can select witch text will be rendered using the next filters.


* **empty**: Include the tag if the variable is empty (for list).
* **noempty**: Include the tag if the variable is not empty (for list).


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