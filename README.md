# Invo-Site-MVC

An ASP.NET MVC 5 web application on .NET Framework 4.6.1. The committed code is
the standard Visual Studio MVC template with a single `HomeController`; it does
not yet implement the Invo inventory features found in the sibling `invo` Web
Forms project.

## What it does

`HomeController` exposes three actions:

- `Index()` returns the default view.
- `About()` sets `ViewBag.Message` to "Your application description page."
- `Contact()` sets `ViewBag.Message` to "Your contact page."

`Views/Home/Index.cshtml` contains the stock ASP.NET jumbotron and three
"Getting started / Get more libraries / Web Hosting" columns. `_Layout.cshtml`
renders the usual Bootstrap 3 navbar, bundles, and footer. There are no models,
database access, authentication, or inventory views in the project.

## Layout

```
Invo Site MVC.sln                    solution (Visual Studio 15 format)
Invo Site MVC/                       MVC web project
    App_Start/                       BundleConfig, FilterConfig, RouteConfig
    Controllers/HomeController.cs
    Views/Home/                      Index, About, Contact
    Views/Shared/                    _Layout, Error
    Content/, Scripts/, fonts/       Bootstrap 3, jQuery 1.10.2, jQuery Validation
    Global.asax, Global.asax.cs
    Web.config                       targetFramework 4.6.1
    packages.config                  NuGet package list
Invo Site MVC.Tests/                 MSTest project for HomeController
```

## Requirements

- Windows with Visual Studio 2017 or later and the ASP.NET/MVC workload
  (solution header `# Visual Studio 15`, project `ToolsVersion="15.0"`)
- .NET Framework 4.6.1
- NuGet packages from `packages.config`: Microsoft.AspNet.Mvc 5.2.3, Razor
  3.2.3, WebPages 3.2.3, Web Optimization 1.1.3, Newtonsoft.Json 6.0.4,
  Application Insights 2.2.0, and MSTest 1.1.17 in the test project
- IIS Express (the project sets `UseIISExpress` to true)

## Build / Run

Restore packages and build the solution:

```
nuget restore "Invo Site MVC.sln"
msbuild "Invo Site MVC.sln" /p:Configuration=Debug
```

Run the web project from Visual Studio with IIS Express. The site needs no
database or external service as committed.

## Tests

`Invo Site MVC.Tests/Controllers/HomeControllerTest.cs` contains three MSTest
methods (`Index`, `About`, `Contact`) that call the controller directly and
assert on the returned `ViewResult` or `ViewBag.Message`. The test project also
lists Selenium WebDriver packages, but the committed test file does not use
them. Run the tests with the Visual Studio Test Explorer or `vstest.console.exe`
against the built test assembly.

## Status / Notes

- Template scaffold: the site is not wired to the Invo database or product
  pages.
- No app settings or SQL connection strings are configured beyond the template
  defaults.
- No LICENSE or COPYING file is included.
