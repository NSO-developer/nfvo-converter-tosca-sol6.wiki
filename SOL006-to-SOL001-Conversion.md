*Note: This is in progress, not merged to main yet*

## How to use
Execution for conversion of SOL006 to SOL001 is the same as for SOL001 to SOL006, except for if the input file is a .YAML extension, it attempts to run the conversion from SOL006 to SOL001.

## Progress

### Done
* Metadata
  * vnf_provider
  * vnf_product_name
  * vnf_product_name
  * vnf_desc_ver
  * vnf_product_info_name
  * desc
  * vnf_vnfm_info
  * vnf_conf_autoheal
  * vnf_conf_autoscale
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
* Connection points
  * Trunk mode
  * Order
  * Management
* Groups
  * Placement groups
  * Security groups
  * Affinity/antiaffinity rules
* Instantiation levels
* VDU initial/scaling delta
* Scaling levels
* Virtual links
  * Layer protocol
  * Bitrate
* Type inheritance definintions
  * VDU
  * Connection point
  * VNF
