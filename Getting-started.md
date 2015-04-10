## Introduction

This guide is not intended to be the definitive reference to Swift and assumes that the reader is familiar with ASP.NET MVC. Swift tries to be as consistent with ASP.NET MVC as possible so if you have any experience with ASP.NET MVC using Swift should not pose a problem.

Unlike ASP.NET MVC, Swift doesn't use the routing feature of ASP.NET to map URLs to a controller actions. Instead, you invoke Swift explicitly (see below), which allows you to use the framework on a case-by-case basis.

## Invoking Swift

Assuming you have an ascx control that is part of your WebForms application, you can invoke Swift by doing something like this:

`<%= SwiftHelper.Render<TestController>("Index") %>`

This line will instantiate TestController and invoke the Index method. If the Index method accepts any arguments, Swift will set the values of those arguments with values from the current request. 

`public IRenderResult Index(string key, int value, int? otherValue)`

`{`

    `// key will be equal to HttpContext.Current.Request["key"]`

    `// value will be equal to Convert.ToInt32(HttpContext.Current.Request["value"]), if Request["value"] is not null, or 0 otherwise`

    `// otherValue will be equal to Convert.ToInt32(HttpContext.Current.Request["otherValue"]), if Request["otherValue"] is not null, and will be null otherwise`

 `...`

 `}`

You can also use objects of custom types as arguments of your action methods.

`class FooViewModel { public string Test { get; set; } }`
`public IRenderResult Index(FooViewModel model)`

`{`

    `// model.Test will be equal to HttpContext.Current.Request["test"]`

 `...`

 `}`

## Dependency injection for controllers

If your controller's constructor accepts any arguments, Swift will use the DependencyResolver to resolve any dependencies. To declare bindings, create a class and derive it from DependencyModule and in the Load function bind your implementations to interfaces. Internally Swift uses Ninject for this purpose, but it wraps it with its own API so that you don't have to worry about the specific DI framework.

## Action methods

An action method, like the Index method in the previous example, can return a view (e.g., `return View()`), or any object, in which case Swift automatically serialize the object into a JSON response and change the content type of the response accordingly. It could be used for AJAX responses.