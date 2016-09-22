Welcome to the Edison wiki!

Edison is designed to be a more performant unit/integration testing framework for .NET projects.
Many features, such as Attributes, are similar to other test frameworks for a more fluid transition.


## Features

* Framework with Attributes and Assert class for writing unit/integration tests.
* Can run tests in parallel.
* Output can be in XML, JSON, CSV, HTML, Markdown or just plain text
* Ability to send test results, in real-time, to a URL for later analysis.
* Console application from which to run your tests.
* GUI for a more visual look on running tests.
* Ability to re-run tests that have failed, for ones that may pass if run seconds later.
* Run test cases and repeats in parallel.
* Supply a solution file for extracting test assemblies.
* Ability to store versioned console parameters in an Edisonfile.

## Installing Edison

You can now install Edison using [Chocolatey](https://chocolatey.org/packages/edison "Chocolatey") using the following:

```bash
choco install edison
```

Also, you can now get the [framework](https://www.nuget.org/packages/Edison.Framework "framework") and [console](https://www.nuget.org/packages/Edison.Console "console") on NuGet as well:

```bash
Install-Package Edison.Framework
Install-Package Edison.Console
```

## Bugs and Feature Requests

For any bugs you may find or features you wish to request, please create an [issue](https://github.com/Badgerati/Edison/issues "Issues") in GitHub.


## License

Edison is completely open sourced and free under the MIT [License](https://github.com/Badgerati/Edison/blob/master/LICENSE.txt "License").