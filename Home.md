CsLua Converter is a tool that allows you to convert code from C# to Lua, aimed at AddOns for World of Warcraft.

### Reasons to use CsLua:
* Type safety when compiling.
* Intellisense
* Unit tests and mockability.
* Classes, inheritance and interfaces, including generics
* Debugable
* Can add new classes without reloading the game.
* Easy serializability.
* Unit test environment for integration test, including ui simulation that handles the frameXml.

###Supported features
The CsLua converter have been developed and expanded as needed, so it does not support everything in C#. The following are things that are confirmed to work and not work with CsLua:
* Classes, including inheritance
* Interfaces
* Enums
* All native classes (int, string, double, array etc.)
* The following system classes:
** System.Func
** System.Action
** System.Enums.Parse
** System.Exception
** System.Collections.Generic.List and inherited interfaces
** System.Collections.Generic.Dictionary and inherited interfaces
* Lambda expressions.

Confirmed not supported:
* Structs
* Attributes
* System.Linq (Currently in progress. Where and Count is working)
* Partial classes and interfaces
* String interpolation expressions