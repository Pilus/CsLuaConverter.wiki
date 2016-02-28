CsLua Converter is a tool that allows you to convert code from C# to Lua, aimed at AddOns for World of Warcraft.

## Reasons to use CsLua
* Type safety when compiling.
* Intellisense
* Unit tests and mockability.
* Classes, inheritance and interfaces, including generics
* Debugable
* Can add new classes without reloading the game.
* Easy serializability.
* Unit test environment for integration test, including ui simulation that handles the frameXml.

## Supported features
The CsLua converter have been developed and expanded as needed, so it does not support everything in C#. The following are things that are confirmed to work and not work with CsLua:
* Classes, including inheritance
* Interfaces
* Enums
* All native classes (int, string, double, array etc.)
* The following system classes:
  * System.Func
  * System.Action
  * System.Enums.Parse
  * System.Exception
  * System.Collections.Generic.List and inherited interfaces
  * System.Collections.Generic.Dictionary and inherited interfaces
* Lambda expressions.

Confirmed not supported:
* Structs
* Attributes
* System.Linq (Currently in progress. Where and Count is working)
* Partial classes and interfaces
* String interpolation expressions

## CsLua Example and Template
CsLua is a program that can be executed on a project containing normal library C# projects. Any project with a class inheriting from CsLuaFramework.ICsLuaAddOn becomes a seperate WoW addon in the output folder. Any other C# project the addon project references does also get converted. Non .cs files inside the project (e.g. xml and lua) gets copied to the output folder and referenced in the resulting toc file if needed.

A quick way to get started is to use the [MyAddOn template](https://raw.githubusercontent.com/Pilus/CsLuaConverter/cd60abbc9aa77f4e8f5e2cf530bd3aa0110a64fa/Packs/MyAddOn.zip). This is an empty AddOn solution that contains 3 projects:
* MyAddOn: The addon code it self
* BlizzardApi: Interfaces for the ingame UI, in order to reference them in the code. Note that the project does not include all api methods yet, but it can be expanded and changed as needed, allowing the AddOn author to be up to date with the UI changes of the target WoW version.
* MyAddOn.CsLuaTrigger: Handles running the CsLua converter when the build is done. This is done with the post build event `cmd /c ""$(SolutionDir)CsLuaConverter\CsLuaConverter.exe" "$(SolutionPath)" "$(SolutionDir)..\..\AddOns""`. Note that it is important that it references all other projects in the solution, as it ohterwise will not be executed as the last.

The solution also contains a folder, CsLuaConverter, which does not have a project in it. This contains the converter it self, as well as the dll for Lua and CsLuaFramework, which can be referenced from the projects.

The target AddOn folder is by default set to two levels over the solution dir. This can be adjusted by adjusting the post build event in the CsLuaTrigger.

An example of more advanced usage is the [Grind-O-Meter AddOn](https://github.com/Pilus/CsLuaConverter/blob/cd60abbc9aa77f4e8f5e2cf530bd3aa0110a64fa/Packs/GrindOMeter.zip?raw=true). This also includes unit test, integration test and a game simulator that can be used for simulating the WoW behavior in integration tests. The game simulator can also read the ui frame xml and construct the ui in memory, so the integration test can interact with it.

> Current status of GrindOMeter: Currently the GrindOMeter example does get compiled to Lua code successfully, but it does not work in-game atm due to multiple bugs that are currently being fixed. These includes:
> * Partial interfaces not working
> * Wrapper is not working. This also means that it is not possible to call Blizzard APIs
> * Classes including references to its own type inside methods in it.

## Requirements
CsLua requires MSBuild v.12 or higher. This is included in Visual Studio 2013 or newer. If you are using an earlier 
version then you can download the build tool from: https://www.microsoft.com/en-us/download/details.aspx?id=40760
.Net framework v. 4.5.1 is also required. It can be downloaded from: https://www.microsoft.com/da-dk/download/details.aspx?id=40779