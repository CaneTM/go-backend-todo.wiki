This is a high-level overview on how the project is structured and how it will work.

## `main.go`

This is the entry point of the application. This file contains the ```main``` function that your program will execute. This is very similar to Java where you would have a ```Main.java``` class with a ```main``` method.

## `go.mod` and `go.sum`

```go.mod``` acts similarly to the ```package.json``` file in ```npm``` projects. It lists and keeps track of the dependencies you install and use for your project, along with some metadata about the project itself. The ``go.sum``` file contains checksums, or cryptographic hashes, of the dependencies. It works similarly to the ```package-lock.json``` file in that it helps ensure that other people are using the same dependencies as you.

## `common`

This package contains anything that might be commonly used throughout the project. This includes constants, custom types, etc. 

## `db`

This folder is where all the SQL scripts will live.

## `handlers`

This package will contain all your handlers. In Go, a handler is usually a function responsible for carrying out the appropriate functionality  for a particular endpoint. For this project, we will be expanding on this idea and making custom handlers for different endpoints, where a handler will call the appropriate service function based on the endpoint and type of request being received.

## `services`

This package will contain the service functions needed to perform database operations for a particular endpoint. These operations will primarily be CRUD operations (create, read, update, delete). 

## `reps`

This package will contain struct type definitions which will be used to represent something. This is similar to the idea of classes in Java where a class represents some real-world thing.
