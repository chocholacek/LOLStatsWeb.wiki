# Welcome to the LOLStatsWeb wiki!

In this project we are using using [REST API from Riot games](https://developer.riotgames.com) for displaying game statistics such as match history, info about players, ...

### Requirements
* .NET core 2.2

### How to run
* Download [.NET core 2.2 SDK](https://dotnet.microsoft.com/download)
* go to *App* folder
* execute `dotnet run` command
* either open browser and type `http://localhost:5000` or click on link that is generated in the window where `dotnet run` was executed.

MVC application we created is utilizing [XML database](https://github.com/chocholacek/LOLStatsWeb/wiki/Xml-database) for storing already searched requests. The 'view' part of MVC is handled by [Razor views](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-2.2). These views use hybrid markup syntax between HTML and native C# and are rendered into the HTML on the app build.