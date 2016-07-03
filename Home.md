# Welcome to the Hyperbliss

Hyperbliss is a class library that contains methods to access HTTP resources in RESTful API's with the minimum amount of work possible.

## How to use it
Hyperbliss in Visual Studio is available as a download through Nuget for .Net Framework 4.0 and 4.5. Run the following in the Nuget Package Manager console.

```
Install-Package Hyperbliss
```

##How it works

Hyperbliss contains a class called ApiClient that contains methods for most of the well known HTTP operations but instead of returning the string originated by the server it will parse the Json response, interprete it and allow you to use the result as a dynamic or strongly typed object with a minimum amount of work.

Consider the following URL

[http://jsonplaceholder.typicode.com/posts](http://jsonplaceholder.typicode.com/posts)
```
[
  {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
  },
  {
    "userId": 1,
    "id": 2,
    "title": "qui est esse",
    "body": "est rerum tempore vitae\nsequi sint nihil reprehenderit dolor beatae ea dolores neque\nfugiat blanditiis voluptate porro vel nihil molestiae ut reiciendis\nqui aperiam non debitis possimus qui neque nisi nulla"
  },
  {
    "userId": 1,
    "id": 3,
    "title": "ea molestias quasi exercitationem repellat qui ipsa sit aut",
    "body": "et iusto sed quo iure\nvoluptatem occaecati omnis eligendi aut ad\nvoluptatem doloribus vel accusantium quis pariatur\nmolestiae porro eius odio et labore et velit aut"
  },
  ...
]

```

Instead of instantiating a new WebClient, downloading the string an parsing it from Json to an object, Hyperbliss will do all that for you and expose the results through a very convenient strongly-typed syntax.

Here's a few examples.

## Dynamic One-Line syntax to get multiple elements in the response

```
/*
This uses the dynamic keyword available in C# and the Get method available in the ApiClient 
class to dynamically interpret the resource as an object.
*/
foreach (var comment in (dynamic) new ApiClient("http://jsonplaceholder.typicode.com/").Get("posts"))
     Debug.WriteLine((string)comment.body);
```

## Dynamic/Async-Await One-Line syntax to get multiple elements in the response
```
/*
This uses the dynamic keyword available in C# and the GetAsync method in the ApiClient 
class to await and dynamically interpret the resource as an object.

The GetAsync is an entirely async method that returns the control to the caller before it attempts to go to the 
server for data and resumes the execution of the Task once the data is received from the server.
*/
foreach (var comment in (dynamic) await new ApiClient("http://jsonplaceholder.typicode.com/").GetAsync("posts"))
     Debug.WriteLine((string)comment.body);
```

## Mapping results to an anonymous object
```
/* This creates an instance of the ApiClient that could be used across multiple requests. */
ApiClient client = new ApiClient("http://jsonplaceholder.typicode.com/");

/* This sends a GET request to "/comments" and maps the results to an anonymous object. */
var comments = client.GetArray(
    "/comments",
	/* The following is a lambda expression that allows the return of an anonymous object. */
	(j) => new {
		Name = j.Map("name"),
		Body = j.Map("body")
	}
);

/* Loops through the comments. */
foreach (var comment in comments)
{
     Debug.WriteLine(comment.Name); /* <- Intellisense will help here. */
}
```

## Mapping results to a strongly typed object
```
public class Comment
{
     public string Body { get; set; }
}


/* This creates an instance of the ApiClient that could be used across multiple requests. */
ApiClient client = new ApiClient("http://jsonplaceholder.typicode.com/");

/* This creates sends a GET request to "/comments" and maps the results to a strongly-typed object. */
var comments = client.GetArray(
    "/comments",
	/* The following is a lambda expression that allows the return of a new "Comment" object. */
	(j) => new Comment {
		Body = j.Map("body")
	}
);

/* Loops through the comments. */
foreach (var comment in comments)
{
     Debug.WriteLine(comment.Name); /* <- Intellisense will help here. */
}
```

##Sending data to the server through POST
```
ApiClient client = new ApiClient("http://jsonplaceholder.typicode.com/");

/* 
   The following creates a POST request against the server and serializes an anonymous object into 
   a Json that will be sent to the server.
 */
client.Post("posts", new { Content = "Created using Hyperbliss" });
```

##Support for PUT, PATCH and DELETE
```
ApiClient client = new ApiClient("http://jsonplaceholder.typicode.com/");

/* 
   The following methods are also supported by Hyperbliss, each one of them also have their own corresponding
   async and value returning versions.
 */
client.Put("posts", new { Content = "Created using Hyperbliss" });
client.Delete("posts", new { Id = 1 });
client.Patch("posts", new { Id = 1, Content = "Created using Hyperbliss" });
```