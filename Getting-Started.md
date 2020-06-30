# Contributing Guidelines

First, please see our [Contributing Guidelines](https://github.com/jezzsantos/queryany/blob/master/CONTRIBUTING.md).

# Development Environment Setup

You will need the following development tools to build, run and test QueryAny:

* An IDE like: Visual Studio 2019 or Jetbrains Rider, or any other IDE with which you can load .Net Core projects and edit text files.
* An IDE like: Visual Studio 2019 or Jetbrains Rider, or any other IDE with which you can run MSTest tests
* Install the Azure Cosmos DB Emulator. [Download](https://aka.ms/cosmosdb-emulator)

# Build the code

* Clone this repository from github.com
* Use your IDE or (`MSBuild.exe` on the command line) to build `src/QueryAny.sln`.

# Run the Tests

All unit and integration tests are MSTest tests.

Use your IDE or favorite test runner or (`vstest.console.exe` on the command line) to run all the tests in all the test projects of the solution `src\QueryAny.sln`.

Tests use the test categories `Unit` or `Integration`.

# CI Server

The solution is built the tests are run and the nuget is deployed to [NuGet.org](https://nuget.org) by [Appveyor](http://appveyor.com).

[![Build status](https://ci.appveyor.com/api/projects/status/qwg1wen94kfe52jp/branch/master?svg=true)](https://ci.appveyor.com/project/JezzSantos/queryany/branch/master) [![NuGet](https://img.shields.io/nuget/v/QueryAny.svg?label=QueryAny)](https://www.nuget.org/packages/QueryAny)