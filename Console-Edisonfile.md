* [Example](#example)
* [keys](#basic-example)

## Example
The `Edisonfile` allows you to save, and version control, the arguments that you can supply to the console application. The file is of YAML format and should be saved at the root of your repository.
The following is an example of the format:

```yaml
assemblies:
  - "./path/to/test.dll"
  - "./path/to/other/test.dll"

disable_test_output: true
console_output_type: dot
fixture_threads: 2
```

To run the application, just run `Edison.Console.exe` at the root, with no arguments supplied. The application will locate the Edisonfile and populate the parameters accordingly.

For example, the above will be just like running:

```bash
Edison.Console.exe --a ./path/to/test.dll, ./path/to/other/test.dll --dto --cot dot --ft 2
```

## Keys
Each key-value pair you can specify in the Edisonfile directly corresponds to one of the console's arguments. The following are the keys mapped to their console equivalent:

| Key | Console Arguments | Type |
| --- | ----------------- | ---- |
| assemblies | --a | string list |
| console_output_type | --cot | string |
| disable_console_output | --dco | boolean |
| disable_file_ouptut | --dfo | boolean |
| disable_test_output | --dto | boolean |
| exclude | --e | string list |
| fixtures | --f | string list |
| fixture_threads | --ft | integer |
| include | --i | string list |
| test_run_id | --tid | string |
| output_directory | --od | string |
| output_file | --of | string |
| output_type | --ot | string |
| tests | --t | string list |
| test_threads | --tt | integer |
| url | --url | string |
| rerun | --rft | boolean |
| rerun_threshold | --rt | integer |
| suite | --s | string |
| solution | --sln | string |
| solution_config | --sconfig | string |
| slack_token | --slack | string |