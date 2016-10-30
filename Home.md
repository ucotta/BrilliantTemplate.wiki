Data dictionary example:
======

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

HTML Example
===

```HTML
<html lang="erns">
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


