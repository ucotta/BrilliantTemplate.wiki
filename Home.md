# Requirements
This package uses HTML Entities parser by IBM-Swift.
https://github.com/IBM-Swift/swift-html-entities
For safe scape HTML entities.
 
# This wiki is very poor documented, I wrote this wiki on the fly in a brain storm/
I will reorganice and redocument it the next week.



# The replacements

## Attribute replace "aid"

AID replaces an attribute with a variable content, the replacement has two parts, first is variable name and second the attribute to be replaced.

<tag aid="VAR:ATTRIBUTE">

Example: 

```
dictionary:   ["description": "text description < 160 characters"]
template:     
	<meta type="description" aid="description:content">
result:
	<meta type="description" content="text description &lt; 160 characters">
```
Note: If the attribute exists, it will be replaced by the new one. Al replacements except in JSID are escaped for HTML.

## TID with LIST
Replace the tag content of the tag with a copy for every item in the list, this is a **for bucle**. In every iteration will replace the data in the item.

<tag tid="VAR">...</tag>

Example: 

```
dictionary:   ["numbers": [1, 2, 3]
template:     <div tid="numbers"><span tid="value"></span></div>
result:  <div><span>1</span><span>2</span><span>3</span></div>
```




## TID with DICTIONARY
This replaces the variables in the content of the tag with the data of the dictionary. Any item of the dictionary can be another dictionary, vars or lists.

## TID with variable
Replace the content of the tag with the value of the variable.


## JSID
Replace the content of the tag script with the content of the variable without escape it.

<script jsid="VAR"></script>

Example: 

```
dictionary:   ["js": "var id=10;"]
template:     <script jsid="js"></script>
result:       <script>var id=10;</script>
```
# Basic
* **templateLanguage**: Define the default language, currency and number format. Use a Locale value like "es_ES".
* **templatePath**: The path where the templates are.
* **data**: The data to merge with the template.

Example:

```Swift
var templateData = (
	templateLanguage: "es_ES",
	templatePath: "/var/www/templates",
	data: ["js": "var id=10;"]
)
```

# Filters
It changes the variable content or action over the tag. 
More information in the section: **[filter](Filters)**.

## Data dictionary example

```Swift
var data: [String: Any?] = [
	"lang": "en",
	"title": "web title",	
	"keywords": "one, two, three",
	"description": "meta description",
	"links": [
		(link: "http...", title: "title link 1"),
		(link: "http...", title: "title link 2"),
	],
	"user": [
		"name": "username",
		"id": 10
	],
	"errorLogin": [],
	"vars": "var id=10;"
]
```

## HTML Example

```HTML
<html aid="lang:lang">
<head>
     <title tid="title"></title>
     <meta name="keywords" aid="keywords:content:lower">
     <meta name="description" aid="description:content">


     <script jsid="vars">
          // this javascript will be replaced by the vars data
          var ids = [1,2,3,4];
     </script>
</head>
<body>
     <include file="nav.html"></include>

     <h1 tid="title:cap">Title example</h1>  

     <p tid="errorLogin:empty">
          The user <span tid="user.name">coco</span> has never logued with errors.
     </p> 

     <p tid="errorLogin:!empty">
          The user <span tid="user.name">coco</span> has the next error login:
     </p>
     <div tid="errorLogin">
          <div class="niceBox">
               <span tig="date:date/es_ES"></span>
               <span tig="ip"></span>
          </div>
     </div>

     <hr>

     <h2 tid="links:!empty">Documents written by this user</h2>

     <div tid="links">
          <p><a aid="link:href" tid="title">some document...</a></p>
     </div>

     <h2 tid="links:empty">No documents for this user...</h2>

</body>
</html>



```

Syntax
