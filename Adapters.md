# Experiment input specification
Each experiment must have an input specification to let Scalarm know how to generate input parameters vector for each simulation. This specification is uploaded to Scalarm on registering Simulation scenario and is written in JSON. 

Input parameters can be grouped in 3 levels:
* Categories
* Entities
* Parameters

These groups are created for better tidyness in large experiments, which may consist of dozens of parameters.

Structure of input-specification JSON file is following:

* **Array of CATEGORY objects.** Each CATEGORY object consists of:
  * **id** – string without white spaces used as category identity
  * **label** – string which which may have white spaces – it will be presented to user in GUI
  * **entities** – array of ENTITY objects. Each ENTITY object consists of:
    * **id** – string without white spaces used as entity identity
    * **label** – string which which may have whites paces – it will be presented to user in GUI
    * **parameters** – array of PARAMETER objects. Each PARAMETER object consists of:
      * **id** – string without white spaces used as parameter identity
      * **label** – string which which may have whites paces – it will be presented to user in GUI
      * **type** – one of string values: "integer", "float" or "string". Indicates what type is parameter and affects way of parameter vectors generation
      * **min** – integer or float – minimal possible value of parameter
      * **max** – integer or float – maximal possible value of parameter
      * **allowed_values** - **optional** array of strings -  a list (JSON array) of possible string values

The simple example of input specification if presented below. It contains one category, one group and two parameters of type float.
```json
[
  {
    "id": "main_category",
    "label": "Main category",
    "entities": [
      {
        "id": "main_group",
        "label": "Main group",
        "parameters": [
          {
            "id": "parameter1",
            "label": "A",
            "type": "float",
            "min": 0, "max": 1000
          },
          {
            "id": "parameter2",
            "label": "B",
            "type": "float",
            "min": -100, "max": 100
          }
        ]
      }        
    ]
  }
]
```

# Simulation Manager workflow of running simulations

To enable Scalarm Simulation Manager to execute user's application with input data and get output data, user must implement __simulation manager adapters__. These are small scripts (or programs written in some programming language) that takes care of translation between Scalarm data description (input parameters and output results and data) and user's application. Each adapter is any-format executable file. As Scalarm's Simulation Manager is implemented in Ruby language, it is recommended to use Ruby scripts, because every resource which runs Simulation Manager must support Ruby. If user wants to write adapters in other language, he must ensure that these executables will run on selected computational resource.

Diagram of adapters interaction was presented on Fig. 1.
 
![Diagram of adapters interaction](https://github.com/Scalarm/scalarm/blob/master/docs/adapters/sim-adapters.png)

Figure 1. Simulation Manager's adapters mechanism of action

Files used to interact with Scalarm are:
* input.json
* output.json
* output.tar.gz
* intermediate_result.json

Adapters written by user are:
* input_writer
* executor
* output_reader
* progress_monitor

**Note** that adapters and decompressed application's binaries are placed in the same directory, but **this is not working directory of the scripts**. To execute application binaries, adapter script must locate it's placement directory. For example to do it in Ruby:
```ruby
File.dirname(__FILE__)
```

For convenience, only executor adapter is mandatory for working simulations, so all execution routine with loading input and producing output can be written in executor code.
Thanks to usage of adapters, user's application (drawn in center of the figure with white background) does not need modifications to work with Scalarm. Only adapters must be written to handle application's specific behavior.

All described adapters and simulation binaries can be found in attachments: [code_base.zip](https://github.com/Scalarm/scalarm/blob/master/docs/adapters/code_base.zip)

Sample working directory for one of simulation of described experiment execution can be found in package: [simulation_932.zip](https://github.com/Scalarm/scalarm/blob/master/docs/adapters/simulation_932.zip)

## input.json – the simulation's input parameters vector

For each invoked simulation Scalarm generates input.json file which has a vector of input parameters for specific application execution. It's content conforms to input specification which was described in previous section.

File is in JSON format and consists of one object (hash-map) which have parameter path as keys and these parameters values as values.

Each __parameter path__ is in format:
``
<group_id>___<entity_id>___<parameter_id>
``

Note the triple underscore ("___") separators between levels.
Continuing the input specification example from previous section, generated simulation input file looks like:
```json
{
  "main_category___main_group___parameter1":"100",
  "main_category___main_group___parameter2":"-5"
}
```
 
** input_writer – script translating Scalarm's input vector to application-specific input data

Input's writer purpose is to translate __input.json__ file to application-specific input data. It will be executed **with one parameter which is path to generated __input.json__ file**. User's should read this file and prepare files to be used in application. This adapter is not necessary to implement, because executor can read directly from input.json file. However, converting input.json to other format is often convenient.

In following example, two parameters are read from generated input file and written to input.txt in simple format (numbers separated with spaces):
```ruby
#!/usr/bin/env ruby
require 'json'
 
json_input = JSON.parse(File.read(ARGV[0]))
param1 = json_input['main_category___main_group___parameter1']
param2 = json_input['main_category___main_group___parameter2']
File.open('input.txt', 'wb+') { |f| f.write("#{param1} #{param2}") }
```

## executor – script executing user's application for single simulation

Purpose of executor is simply executing user's application with prepared input parameters vector. **Note** that adapters and decompressed application's binaries are placed in the same directory, but **this is not working directory of the scripts**. To execute application binaries, adapter script must locate it's placement directory (e.g. with File.dirname(__FILE__) in Ruby). Files generated by input_writer are in current working directory. In our example, we have application in one file: bin/app.py which is a Python's script multiplying numbers given on STDIN and writing product on STDOUT. We prepared file input.txt to contain 2 numbers separated by space, so all we should do is to pass file's input to STDIN of app.py and read STDOUT. To store output, we will use output.txt file.

```ruby
#!/usr/bin/env ruby
 
dir = File.dirname(__FILE__)
File.open('output.txt', 'wb+') do |f|
    output = `cat input.txt | python2 #{dir}/bin/app.py`
    f.write(output)
end
```
 
## output_reader – script reading application's specific output files to prepare them for Scalarm

In previous example, we wrote 2 numbers product to output.txt file. Now we should prepare this output for Scalarm. There is 2 types of results which Scalarm can take:
* mandatory text results, which are Measure of Effectiveness (MoE), and will be presented in Experiment Manager's GUI,
* optional binary results, which can be downloaded from Experiment Manager.
In our example, we have only one number as result – we will use it as a MoE. Furthermore, we generated output.txt file which can be stored as output "binary" data.
```ruby
#!/usr/bin/env ruby
require 'json'
 
result = File.read('output.txt').to_f
File.open('output.json', 'wb+') do |f|
    f.write({'status' => 'ok', 'results' => {'product' => result} }.to_json)
end
 
`tar -zcf output.tar.gz output.txt`
``` 

## output_reader script should generate output.json with MoE's and (optionally) output.tar.gz with binary data.
output.json – a file with MoE results

__output.json__ file is in JSON format, and consists of one JSON object with two key-value pairs:
status– "ok" or "error" to indicate if simulation was executed successfully
results– JSON object which stores hash-map of computed MoE ID's and their values
Example for one of simulations:

```json
{"status":"ok","results":{"product":21600.0}}
```

This file is uploaded automatically to Scalarm by Simulation Manager.

## output.tar.gz – a optional file with compressed binary output

It's simply some data produced by compressed in .tar.gz format. It's optional to create this file. Like output.json, this file is uploaded automatically to Scalarm by Simulation Manager.
progress_monitor – script periodically reporting simulation (application's execution) state, and 

## intermediate_result.json – a file with intermediate results data

This is a optional adapter. If single application run takes a long time, it's sometimes convenient to monitor it's progress. progress_monitor script is called periodically every 10 seconds. It should read some data which are helpful to determine application work's progress (e.g. created temporary files).

The script must write progress information to **intermediate_result.json** file, which should contain any progress data in valid JSON format. This file will be uploaded automatically to Scalarm by Simulation Manager.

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