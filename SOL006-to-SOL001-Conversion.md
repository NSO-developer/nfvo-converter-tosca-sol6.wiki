## How to use
Execution for conversion of SOL006 to SOL001 is the same as for SOL001 to SOL006, except for if the input file is a .YAML extension, it attempts to run the conversion from SOL006 to SOL001.

## Progress
| Section | Subsection | Status | Priority | Difficulty | Automateability | Comments |
| ---     | ---        | ---    | ---      | ---        | ---             | ---      |
| VNF     | Provider   | Done   |          |            |                 |          |
| VNF     | Product name   | Done   |          |  |  |  |
| VNF     | Description version   | Done   |          |  |  |  |
| VNF     | Product info name   | Done   |          |  |  |  |
| VNF     | Description   | Done   |          |  |  |  |
| VNF     | VNFM info   | Done   |          |  |  |  |
| VNF     | Autoscale/heal enabled   | Done   |          |  |  |  |
| VNF     | LCM operations configuration   | Done   |          |  |  |  |
| VNF     | Flavour   | Done   |          |  |  |  |
| VNF     | Interfaces   | Done   |          |  |  |  |
| VNF     | Artifacts   | Not started   |          |  |  | Not implemented in SOL6 converter |
| VDU     | Name   | Done   |          |  |  |  |
| VDU     | Node type   | Done   |          |  |  |  |
| VDU     | Description   | Done   |          |  |  |  |
| VDU     | Boot order   | Done   |          |  |  |  |
| VDU     | Max/min # of instances   | Done   |          |  |  |  |
| VDU     | additional_vnfc_configurable_properties   | Done   |          |  |  |  |
| VDU     | Initial/scaling delta   | Not started   |          |  |  |  |
| VDU     | VDU profile   | Done   |          |  |  |  |
| VDU     | KPI data   | Not started   |          |  |  | Not implemented in SOL6 converter |
| VDU     | Admin rules   | Not started   |          |  |  | Not implemented in SOL6 converter |
| VDU     | Vendor section   | Done |          |  |  |  |
| VDU     | Virtual compute capability   | Done   |          |  |  |  |
| VDU     | Virtual storage requirement   | Done   |          |  |  |  |
| Substitution Mapping     | Node types   | Done   |          |  |  |  |
| Substitution Mapping     | Linking connection points   | Done   |          |  |  |  |
| Connection points     | Node type   | Done   |          |  |  |  |
| Connection points     | Layer protocols   | Done   |          |  |  |  |
| Connection points     | Virtual binding   | Done   |          |  |  |  |
| Connection points     | Virtual links   | Done   |          |  |  |  |
| Connection points     | Trunk mode   | Not supported   |          |  |  |  |
| Connection points     | Order   | Not supported   |          |  |  |  |
| Connection points     | Management   | Not supported |          |  |  |  |
| Groups     | Placement  | Not started   |          |  |  |  |
| Groups     | Security  | Not started   |          |  |  |  |
| Groups     | Affinity/Antiaffinity rules  | Not started   |          |  |  |  |
| Levels     | Instantiation  | Not started   |          |  |  |  |
| Levels     | Scaling  | Not started   |          |  |  |  |
| Virtual links     | Layer protocol  | Not started   |          |  |  |  |
| Virtual links     | Bitrate  | Not started   |          |  |  |  |
| Type inheritance definitions     | VDU | Not supported   |          |  |  | Not needed, just copy ESC type definitions |
| Type inheritance definitions     | Connection points | Not supported   |          |  |  | Not needed, just copy ESC type definitions |
| Type inheritance definitions     | VNF | Not supported   |          |  |  | Not needed, just copy ESC type definitions |

Not supported:
| Type | Comments |
| ---  | ---      |
| Connection point management | Simple to manually do this, just switch the management flag to true |