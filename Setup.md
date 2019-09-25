This page will talk about how you can set up and get started with SQRL for .net standard.

# Getting the code
There are a few ways to get the code into your project depending on your workflow.

## NuGet manager
In VisualStudio you can right click on the solution or project and manage NuGet packages.
This opens a dialog or tab that you can then select a sub aria of Online.
In the online section you can the search for "SqrlForNet" which should bring up the package. The link for the NuGet site is [https://www.nuget.org/packages/SqrlForNet/](https://www.nuget.org/packages/SqrlForNet/)

Once you've found it you can click the install button which will place the library into your project/s references.

## package manager console
In the package manager console you can put
```
Install-Package SqrlForNet
```

## .Net CLI
In CLI you can run
```
dotnet add package SqrlForNet --version 0.1.0
```

## Now it's installed
Ok so you have it installed that's grate you will now want to take a look at the Anonymous users setup page