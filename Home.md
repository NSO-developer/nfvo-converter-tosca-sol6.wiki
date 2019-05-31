## Introduction

This document outlines how to use the SolCon tool to convert TOSCA YAML SOL001 files to JSON
SOL006 files to be able to load merge into NCS in Rel3 with the SOL6 VNFD model.

It is important to note that the expectation for this tool is that it will do 80-90% of the work, and the last
10% be manually completed, as there are some things the converter cannot handle. See the [Limitations](#limitations)
section for more detail

## Installing the SolCon Converter

You can install the converter in any of the following ways:

1.  Install the compiled binary on your system and run the converter
2.  Install and run the converter from the source code

The following sections provide detailed descriptions. This documentation uses solcon-OSX-0.6 download to provide examples. Be sure to replace -OSX-0.6 in the commands listed in this documentation with your appropriate operating system and version for the converter tool.

## Installing Compiled Binary

1.  Download the most recent version of SolCon for your supported operating system from [here](https://github.com/NSO-developer/nfvo-converter-tosca-sol6/releases).  
    If you are not running OSX, Ubuntu, or CentOS see [Installing and Running from Source](#installing-and-running-from-source).

2.  Make sure you are able to run the executable file to confirm installation.
    ```sh
    chmod +x solcon-OSX-0.6
    ```
3.  Ensure the input and configuration files are present on your machine.  
    Input files are TOSCA specified YAML files, such as [altiostar_vCU.yaml](examples/esc/altiostar_vCU.yaml)

    *   Configuration files are in TOML format
        *   TOSCA configuration for ESC VNFDs: [config-esc.toml](config/config-esc.toml)
        *   SOL6 output configuration: [config-sol6.toml](config/config-sol6.toml)

    Note: `config-esc.toml` determines how the YAML VNFD is read, and `config-sol6.toml` specifies how the JSON SOL6 VNFD is output.

    These are default files and do not need to be modified.

4.  Run the compiled program from the terminal:
    ```sh
    ./solcon-OSX-0.6 -f altiostar_vCU.yaml -o output_altiostar.json -c config-esc.toml -s config-sol6.toml
    ```
    The argument `-o output_altiostar.json` determines the location and name of the JSON file.  
    If the program fails to run, download and run the package from the source code. See [Installing and Running from Source](#installing-and-running-from-source) for more information.

5.  Load merge the JSON file into NCS.  
    Instead of entering NCS, run the following terminal command
    ```sh
    ncs_load -lm -F o altiostar_vCU.json
    ```
    *   -lm stands for load merge
    *   -F is the format
    *   o is the flag for JSON format

    If the file to be load merged is not properly formatted, or is missing some required fields, the ncs_load 
    program will display an error. 
    See (Troubleshooting and Diagnostics)[#troubleshooting-and-diagnostics] for more information.

## Installing and Running from Source

You can install and run SolCon from the source code if you are unable to install and run from the compiled binary, or if you wish to make changes on your own.

1.  Download the source code from the repository. See [Source](#sources).
2.  Download and install Python3 based on your OS.  
3. Once python3 is installed, run the following command to install the PyYAML and toml packages
   ```sh
   sh tools/setup-script.sh
   ```
4. Run the following command to set up the PYTHONPATH variable
   ```sh
   PYTHONPATH=python/nfvo_solcon_tosca
   ```

Running the command without a bash script requires that with every unique terminal instance, you must run the command from inside the repository directory. However, you can automate this command to set up the variable and run the program simultaneously. 
See [Automating PYTHONPATH](#automating-pythonpath) for more information.
    
5.  Run the SolCon program
   ```sh
   python3 solcon.py -f altiostar_vCU.yaml -o output_altiostar.json -c config-esc.toml -s config-sol6.toml
   ```
6. Load merge the JSON file into NCS.  
   Instead of entering NCS, run the following terminal command
   ```sh
   ncs_load -lm -F o altiostar_vCU.json
   ```
   *   -lm stands for load merge
   *   -F is the format
   *   o is the flag for JSON format

   If the file to be load merged is not properly formatted, or is missing some required fields, the ncs_load program will display an error. 
   See (Troubleshooting and Diagnostics)[#troubleshooting-and-diagnostics] for more information.
    
## Troubleshooting and Diagnostics

### `WARNING`s and `ERROR`s
SolCon makes liberal use of WARNING log messages, for example:
```
NFO - Starting Cisco TOSCA -> SOL6 converter.
WARNING - parameters not found in topology_template;node_templates;vnf;interfaces;Vnflcm;insta
WARNING - type not found in topology_template;node_templates;vBBU1_vol;properties;virtual_bloc
```

These kinds of warnings are semi-expected, and they do not preclude the converter from generating an
output file. Specifically they occur when a field is expected in the TOSCA file, but is not found. Unless it
is an extremly important field, the program just prints the warning message and continues converting what
it can.

The converter will output an ERROR message when something critical has gone wrong. An output file will
not be generated when an error occurs.


### Log-level `DEBUG`
Run the SolCon converter program with the log-level set to debug.

```sh
./solcon-OSX-0.6 (...) --log-level DEBUG
```

This helps to capture more log information than running the program in the info mode. Use the log  
information stored in the logs/ folder to troubleshoot and diagnose any problems that you may encounter  
with the tool

### Ensure types match
Ensure the types in `config-esc.toml` match the types in the TOSCA VNFD.  
For example, given the following definitions in a TOSCA file:
```yaml
c1:
  type: cisco.nodes.nfv.Vdu.Compute
vnfd1-deployment-control-function-1-cf-boot:
  type: cisco.nodes.nfv.Vdu.VirtualBlockStorage
c1_nic0:
  type: cisco.nodes.nfv.VduCp
```

The config-esc.toml configuration file must look like this:
```toml
[provider_identifiers.cisco]
  vdu = ["type", "cisco.nodes.nfv.Vdu.Compute"]
  int_cpd = ["type", "cisco.nodes.nfv.VduCp"]
  int_cpd_mgmt = ["type", "cisco.nodes.nfv.VduCp"]
  virtual_storage = ["type", "cisco.nodes.nfv.Vdu.VirtualBlockStorage"]
```
There are more type definitions in the default files. If any of the types are not set correctly in the
configuration, they will not be found by the converter and thus will be skipped.

## Limitations
* Any data not present in the TOSCA file will not be able to be generated for the SOL6 model.
* Internal connection points and external connection points must have unique names.

## Automating PYTHONPATH
Create a bash script as follows to set the PYTHONPATH and run the program simultaneously.
```sh
#!/usr/bin/env bash
export PYTHONPATH=python/nfvo_solcon_tosca
python3 solcon.py -f altiostar_vCU.yaml -o output_altiostar.json
-c config-esc.toml -s config-sol6.toml
```
This sets the PYTHONPATH and runs the program at the same time.

## Sources

[Here](https://github.com/NSO-developer/nfvo-converter-tosca-sol6) is the link to the source code for the converter.  
If you are installing from the source code, this is where you need to download it. You are free to make  
modifications to the source code (check the license for specifics.)

## Verification

**0.5 VNFD Diffs**   
Note: Clicking 'Advanced -> trim whitespace' makes the diff much more compact and readable.

*   altiostar_vCU: [https://www.diffchecker.com/FTi3HNFC](https://www.diffchecker.com/FTi3HNFC)
*   altiostar_vDU: [https://www.diffchecker.com/LIOya9a3](https://www.diffchecker.com/LIOya9a3)
*   VEPC-SI: [https://www.diffchecker.com/TxNiv6KD](https://www.diffchecker.com/TxNiv6KD)