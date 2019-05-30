<ac:structured-macro ac:macro-id="3ad91fb7-5777-45ce-81e3-203699c61f49" ac:name="toc" ac:schema-version="1"></ac:structured-macro>

## Introduction

This document outlines how to use the SolCon tool to convert TOSCA YAML SOL001 files to JSON files to be able to load merge into NCS in Rel3 with the SOL6 VNFD model.

Downloads: [https://stash.tail-f.com/users/aasteele/repos/nfvo-converter-tosca-sol6/browse/builds](https://stash.tail-f.com/users/aasteele/repos/nfvo-converter-tosca-sol6/browse/builds)

## Installation the SolCon Converter

You can install the converter in any of the following ways:

1.  Install the compiled binary on your system and run the converter
2.  Install and run the converter from the source code

The following sections provide detailed descriptions. This documentation uses solcon-OSX-0.6 download to provide examples. Be sure to replace -OSX-0.6 in the commands listed in this documentation with your appropriate operating system and version for the converter tool.

## Installing Compiled Binary

1.  Download the most recent version of SolCon for your supported operating system from  <ac:link ac:anchor="sources"><ac:plain-text-link-body></ac:plain-text-link-body></ac:link>.  
    If you are not running OSX, Ubuntu, or CentOS see <ac:link ac:anchor="ins"><ac:plain-text-link-body></ac:plain-text-link-body></ac:link>.

2.  Make sure you are able to run the executable file to confirm installation.

    <ac:structured-macro ac:macro-id="f969ef26-0243-47d0-bc58-b7da144e3e50" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>
3.  Ensure the input and configuration files are present on your machine.  
    Input files are TOSCA specified YAML files, such as [altiostar_vCU.yaml](https://stash.tail-f.com/users/aasteele/repos/nfvo-converter-tosca-sol6/browse/examples/esc/altiostar_vCU.yaml)

    *   Configuration files are in TOML format
        *   TOSCA configuration for ESC VNFDs: [config-esc.toml](https://stash.tail-f.com/users/aasteele/repos/nfvo-converter-tosca-sol6/browse/config/config-esc.toml)
        *   SOL6 output configuration: [config-sol6.toml](https://stash.tail-f.com/users/aasteele/repos/nfvo-converter-tosca-sol6/browse/config/config-sol6.toml)

    Note: config-esc.toml determines how the YAML VNFD is read, and config-sol6.toml specifies how the JSON SOL6 VNFD is output.

    These are default files and do not need to be modified.

4.  Run the compiled program from the terminal:

    <ac:structured-macro ac:macro-id="f6a13862-2917-4976-9806-e957d57b4a38" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>

    The argument -o output_altiostar.json determines the location and name of the JSON file.  
    If the program fails to run, download and run the package from the source code. <ac:link ac:anchor="install-run-source"><ac:link-body>See the section called  
    Installing and Running from Source</ac:link-body></ac:link>  for more information.

5.  Load merge the JSON file into NCS.  
    Instead of entering NCS, run the following terminal command

    <ac:structured-macro ac:macro-id="2906e1b5-b326-46d9-9eb3-74c65799771d" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>
    *   -lm stands for load merge
    *   -F is the format
    *   o is the flag for JSON format

    If the file to be load merged is not properly formatted, or is missing some required fields, the ncs_load program will display an error. <ac:link ac:anchor="troubleshooting-diagnostics"><ac:plain-text-link-body></ac:plain-text-link-body></ac:link>for more information.

## <ac:structured-macro ac:macro-id="64f40e31-b606-4c79-b69f-ba5762a28a95" ac:name="anchor" ac:schema-version="1"><ac:parameter ac:name="">install-run-source</ac:parameter></ac:structured-macro> Installing and Running from Source

You can install and run SolCon from the source code if you are unable to install and run from the compiled binary, or if you wish to make changes on your own.

1.  Download the source code from the repository <ac:link ac:anchor="sources"><ac:plain-text-link-body></ac:plain-text-link-body></ac:link>.
2.  Download and install Python3 based on your OS.  
    3 Once python3 is installed, run the following command to install the PyYAML and toml packages

    <ac:structured-macro ac:macro-id="350302ca-9ab7-4224-9306-996a6a3224d6" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>
3.  Run the following command to set up the PYTHONPATH variable

    <ac:structured-macro ac:macro-id="fd94f365-e1eb-43f6-8f5c-aa7e3c715910" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>

    Running the command without a bash script requires that with every unique terminal instance, you must run the command from inside the repository directory. However, you can automate this command to set up the variable and run the program simultaneously. <ac:link ac:anchor="automating-pythonpath"><ac:plain-text-link-body></ac:plain-text-link-body></ac:link>for more information.

4.  Run the SolCon program

    <ac:structured-macro ac:macro-id="07282bbe-3e0a-4e33-8138-f39ea2aab939" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>
5.  Load merge the JSON file into NCS.  
    Instead of entering NCS, run the following terminal command

    <ac:structured-macro ac:macro-id="f097594d-3ed9-43f9-98bf-37156c864212" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>
    *   -lm stands for load merge
    *   -F is the format
    *   o is the flag for JSON formatIf the file to be load merged is not properly formatted, or is missing some required fields, the ncs_load program will display an error. <ac:link ac:anchor="troubleshooting-diagnostics"><ac:plain-text-link-body></ac:plain-text-link-body></ac:link>for more information.

## <ac:structured-macro ac:macro-id="ce686c94-603e-4cca-9db2-cce10de562a8" ac:name="anchor" ac:schema-version="1"><ac:parameter ac:name="">troubleshooting-diagnostics</ac:parameter></ac:structured-macro> Troubleshooting and Diagnostics

Run the SolCon converter program with the log-level set to debug.

<ac:structured-macro ac:macro-id="89c7e39b-adb5-4806-9182-e9c07f06f3fb" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>

This helps to capture more log information than running the program in the info mode. Use the log  
information stored in the logs/ folder to troubleshoot and diagnose any problems that you may encounter  
with the tool

## <ac:structured-macro ac:macro-id="3af493f6-e1e2-4fe5-a032-812df552aee4" ac:name="anchor" ac:schema-version="1"><ac:parameter ac:name="">automating-pythonpath</ac:parameter></ac:structured-macro> Automating PYTHONPATH

Create a bash script as follows to set the PYTHONPATH and run the program simultaneously.

<ac:structured-macro ac:macro-id="e2b3a846-cefa-4f69-9d99-15ca8fd32aa1" ac:name="code" ac:schema-version="1"><ac:plain-text-body></ac:plain-text-body></ac:structured-macro>

This will set the PYTHONPATH and run the program at the same time.

## <ac:structured-macro ac:macro-id="6f1e4489-fa52-4f86-a42d-cbeb0ffa4d94" ac:name="anchor" ac:schema-version="1"><ac:parameter ac:name="">sources</ac:parameter></ac:structured-macro> Sources

[Here](https://stash.tail-f.com/users/aasteele/repos/nfvo-converter-tosca-sol6/browse) is the link to the source code for the converter.  
If you are installing from the source code, this is where you need to download it. You are free to make  
modifications to the source code (check the license for specifics.)

## Verification

**0.5 VNFD Diffs**   
Note: Clicking 'Advanced -> trim whitespace' makes the diff much more compact and readable.

*   altiostar_vCU: [https://www.diffchecker.com/FTi3HNFC](https://www.diffchecker.com/FTi3HNFC)
*   altiostar_vDU: [https://www.diffchecker.com/LIOya9a3](https://www.diffchecker.com/LIOya9a3)
*   VEPC-SI: [https://www.diffchecker.com/TxNiv6KD](https://www.diffchecker.com/TxNiv6KD)