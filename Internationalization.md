#Internationalization

BrilliantTemplate support Internationalization for dates, numbers and some attributes in Strings.

## String filters
Change the string result:
* **fullcapES**: Capitalize all words according to Spanish grammar ("de" word will never capitalized).

## Date filters
The date are show in en_US format with this format:  mm/dd/yyyy hh:mm:ss.

* **date**: return only DATE part of a date, for example 10/22/2016
* **date/es_ES**: return only date part in spanish, for example 22/10/2016
* **time**: return time, example: 12:33:44
* **date/es_ES/format=**: return date for locale es_ES using the format following the equal sign. Example: "date/es_ES/format=EEEE, d ‘de’ MMMM, yyyy" will return "Viernes, 28 de octubre, 2016". Check NSDateFormatter for format information.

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


