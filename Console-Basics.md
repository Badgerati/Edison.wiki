* [Installing](#installing)
* [Basic Example](#basic-example)
* [Exit Codes](#exit-codes)
* [Threading and Parallelism](#threading-and-parallelism)
* [Console and File Output](#console-and-file-output)

## Installing
To run the tests via the console, you will need the `Edison.Console.exe` application. This can be obtained either by:

* Installing from NuGet: `Install-Package Edison.Console`
* Installing Edison via Chocolaty: `choco install edison`

## Basic Example
To run tests you need to pass in the test assembly to the Edison console application. To pass an assembly, you use the `--a` flag:

```bash
.\Edison.Console.exe --a path\to\some\tests.dll
```

This is the most basic of ways to run tests using Edison. Here, you'll run all tests in the assembly on 1 thread. Output will be placed onto the console in plain text format, and output will also be written to a file in the working directory. This file will be called `ResultFile.json`, and from the extension obviously in JSON format.

To run multiple assemblies, simple pass a list of comma-separated assemblies to `--a`:

```bash
.\Edison.Console.exe --a path\to\some\tests.dll, path\to\some\other_tests.dll
```

## Exit Codes
When running the Edison console application, on exit there are success/failure codes that are returned. Below is a list of all the codes, and what they mean:

| Code | Description |
| ---- | ----------- |
| 0 | Tests and console all ran successfully |
| 1 | Some of the tests failed/errored |
| 2 | Full validation of the arguments passed has failed |
| 3 | The raw arguments from the console are incorrect |
| -1 | An unknown error has occurred |

## Threading and Parallelism
One of the perks of Edison is that you are able to run fixtures and tests in parallel - even down to repeats and test cases (for tests only).

Threading is split up into threads for fixtures and tests, so you are able to run fixtures in parallel whilst leaving tests to run sequentially. The flags to use are `--ft` (Fixtures Threads) and `--tt` (Test Threads), and the values passed are the number of threads to run fixtures/tests on. The default value for each is 1 so they run sequentially by default.

For example, if you wish to run all fixtures in your test assembly in parallel on 3 threads you would use:

```bash
.\Edison.Console.exe --a path\to\some\tests.dll --ft 3
```

Or if you'd rather run you tests in parallel on 5 threads also, you can use:

```bash
.\Edison.Console.exe --a path\to\some\tests.dll --ft 3 --tt 5
```

## Console and File Output
Supported output types:

* Xml
* Json
* Csv
* Txt
* Html
* Markdown
* Dot
* None

By default all console output is in plain text, and all file output is in JSON format. However, Edison also supports XML and CSV formats for console and file output. Furthermore, Edison also supports the formats "Dot" and "None" for console output.

* Dot format output is a quick overview of test results to the console. Such as a "." for success, "F" for fail and "E" for error.
* None format just outputs nothing to the console, except for the last snippet of total tests run/failed etc.

To pass in the console/file output type, use the flags `--cot` (Console Output Type) and `--ot` (Output Type). For example, setting the console output to be Dot notation but the file output is XML you would use:

```bash
.\Edison.Console.exe --a path\to\some\tests.dll --cot Dot --ot Xml
```

Consequently, you can also disable console and file output from occurring. The flags `--dco` (Disable Console Output), `--dfo` (Disable File Output) and `--dto` (Disable Test Output). The last flag for `--dto` is a special one, as this suppresses all output to the console generated from tests, while only displaying console generated output from Edison.

So to disable test and file output you would use:

```bash
.\Edison.Console.exe --a path\to\some\tests.dll --dfo --dto
```