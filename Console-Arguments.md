The following is a list of all the arguments the console application can accept, along with description, type and examples.

If no arguments are passed, and an Edisonfile doesn't exist then the app will return an error.

## Arguments
| Console Arguments | Type | Summary | Default | Possible Value |
| ----------------- | ---- | ------- | ------- | -------------- |
| --a | string list | Assembly paths | - | - |
| --cot | string | Console output type | Txt | Xml, Json, Txt, Csv, Html, Markdown, Dot, None |
| --dco | boolean | Disable Console Output | false | - |
| --dfo | boolean | Disable File Output | false | - |
| --dto | boolean | Disable Test Output | false | - |
| --e | string list | Exclude categories | - | - |
| --f | string list | Fixtures to run | - | - |
| --ft | integer | Threads to run fixtures across | 1 | - |
| --i | string list | Include categories | - | - |
| --tid | string | Unique test run ID | - | - |
| --od | string | Output Directory | - | - |
| --of | string | Output File name | ResultFile | - | - |
| --ot | string | Output file Type | Json | Xml, Json, Txt, Csv, Html, Markdown, Dot, None |
| --t | string list | Tests to run | - | - |
| --tt | integer | Threads to run tests across | 1 | - |
| --url | string | URL to send test results | - | - |
| --rft | boolean | Rerun failed tests | false | - |
| --rt | integer | Rerun failure threshold | 100 | 0-100 |
| --s | string | Suite of tests to run | - | - |
| --sln | string | Solution file to extract assemblies | - | - |
| --sconfig | string | Solution build configuration | Debug | - |
| --slack | string | Slack token to send test results | - | - |
| --ef | string | Edisonfile name/path | ./Edisonfile | - |