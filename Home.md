Welcome to the ricaun.RevitTest wiki!

## Sample

Start testing with the [RevitTest.Sample](https://github.com/ricaun-io/RevitTest) project.

## WorkFlow

The [ricaun.RevitTest](https://github.com/ricaun-io/ricaun.RevitTest) Framework is composed by 3 projects:

```mermaid
---
title: ricaun.RevitTest
---
flowchart LR
    dll(dll)
    TestAdapter[TestAdapter]
    Console[Console]
    Application[Application]
    dll--dotnet test-->TestAdapter
    TestAdapter--Start-->Console
    Console--Run Tests-->Application
    Console-.Open/Close.-Revit
    subgraph Revit [Revit]
        Application
    end
```

* **TestAdapter**: The NUnit TestAdapter is responsible for executing the `Console` and waits for the tests results.
* **Console**: The Console application responsible for communicating with Revit, installing the `Application`, and opening/closing Revit.
* **Application**: The Revit Plugin application is responsible for executing the tests sent by `Console`.

## RevitTest

### Application
* [ricaun.Revit.UI](https://github.com/ricaun-io/ricaun.Revit.UI)
* [ricaun.Revit.UI.Tasks](https://github.com/ricaun-io/ricaun.Revit.UI.Tasks)
* [ricaun.Revit.UI.Busy](https://github.com/ricaun-io/ricaun.Revit.UI.Busy)
* [ricaun.RevitTest.Shared](../blob/develop/ricaun.RevitTest.Shared)
### Command
* [ricaun.NUnit](https://github.com/ricaun-io/ricaun.NUnit)
### Console
* [ricaun.Revit.Installation](https://github.com/ricaun-io/ricaun.Revit.Installation)
* [ricaun.RevitTest.Command](../blob/develop/ricaun.RevitTest.Command)
* [ricaun.RevitTest.Shared](../blob/develop/ricaun.RevitTest.Shared)
* [ricaun.RevitTest.Application.bundle.zip](../blob/develop/ricaun.RevitTest.Application)
### Shared
* [ricaun.NUnit](https://github.com/ricaun-io/ricaun.NUnit)
* [ricaun.NamedPipeWrapper.Json](https://github.com/ricaun-io/named-pipe-wrapper-json)
### TestAdapter
* [ricaun.RevitTest.Console.exe](../blob/develop/ricaun.RevitTest.Console)
* [ricaun.RevitTest.Command](../blob/develop/ricaun.RevitTest.Command)
* [ricaun.Security.WinTrust](https://github.com/ricaun-io/ricaun.Security.WinTrust)
