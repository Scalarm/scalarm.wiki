# Testing adapters

To test adapters locally:
* create some directory, e.g. "test"
* create "test" subdirs: "simulation" and "working"
* all adapters and content of extracted binaries.zip put in "simulation" directory
* in the "working" dir, create a file: "input.json", whichi will contain input parameters for single simulation run, e.g.: {"a": "1", "b": "2"}
  * it's better to assume that input data is in string format
* in the "simulation" dir launch:
```
../simulation/input_writer
../simulation/executor
../simulation/output_reader
```
