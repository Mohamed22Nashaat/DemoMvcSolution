# DemoMvcSolution

A training solution for ASP.NET Core MVC (C#) laid out in three layers.

## Structure

- `Demo.Presentation`: the MVC web app. It has the default `HomeController` with Index, Privacy and Error pages, Razor views and the standard routing (`{controller=Home}/{action=Index}/{id?}`).
- `Demo.BLL`: the business logic layer. Currently an empty project.
- `Demo.DAL`: the data access layer. Currently an empty project.

## Status

The layers are set up but no features have been built on them yet. It shows the project layout, not a finished application.

## Run it

Needs the .NET SDK.

```bash
cd Demo.Presentation
dotnet run
```
