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
| --od | string | Output Directory | - | - |
| --of | string | Output File name | ResultFile | - | - |
| --ot | string | File output type | Json | Xml, Json, Txt, Csv, Html, Markdown, Dot, None |
| --t | string list | Tests to run | - | - |
| --tt | integer | Threads to run tests across | 1 | - |
| --turl | string | URL to send test results | - | - |
| --tid | string | Test run ID, this is used to help group multiple runs of the smae version together | - | - |
| --tname | string | Unique test run name to better identify test runs for certain commits | TestRunId | - |
| --tproj | string | Test run project type, such as website, service, etc. | - | - |
| --tenv | string | Name of the environment the test run is occurring | Machine's Name | - |
| --rft | boolean | Rerun failed tests | false | - |
| --rt | integer | Rerun failure threshold | 100 | 0-100 |
| --s | string | Suite of tests to run | - | - |
| --sln | string | Solution file to extract assemblies | - | - |
| --sconfig | string | Solution build configuration | Debug | - |
| --slack | string | Slack token to send test results | - | - |
| --ef | string | Edisonfile name/path | ./Edisonfile | - |