*Note: This is in progress, not merged to main yet*

## How to use
Execution for conversion of SOL006 to SOL001 is the same as for SOL001 to SOL006, except for if the input file is a .YAML extension, it attempts to run the conversion from SOL006 to SOL001.

## Progress

### Done
* VNF
  * Provider
  * Product name
  * Description version
  * Product info name
  * Description
  * vnfm info
  * Autoscale/heal enabled
* Substitution mapping
  * Node type
* Connection points
  * Node type
  * Layer protocols
  * Virtual binding
* VDU
  * Name
  * Node type
  * Description
  * Boot order
  * VDU Profile
    * Max # of instances
    * Min # of instances


### In progress
* Substitution mapping
  * Linking connection points
* VDU
* Connection points
  * Virtual link

### Not started
* VNF
  * lcm_operations_configuration
  * Flavour
  * Heal
  * Interfaces
  * Artifacts
* Connection points
  * Trunk mode
  * Order
  * Management
* Groups
  * Placement groups
  * Security groups
  * Affinity/antiaffinity rules
* Instantiation levels
* VDU
  * additional_vnfc_configurable_properties 
  * Initial/scaling delta
  * VDU profile
  * kpi data
  * Admin rules
  * Vendor section
  * Capabilities
    * Virtual compute
  * Requirements
    * Virtual storage
* Scaling levels
* Virtual links
  * Layer protocol
  * Bitrate
* Type inheritance definitions
  * VDU
  * Connection point
  * VNF
