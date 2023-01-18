Welcome to the MIMKeeper wiki!

# Purpose
This script main purpose is to ensure that all attributes based on another referenced object, are maintained up to date. 

For example, you have objects Site that are referenced on the user via the attribute SiteRef, and the City and Country attribute of the Person object should be updated with the values that are filled on the referenced object Site:


/Person  
---[City]  
---[Country]  
---[SiteRef] => /Site  
-------------------[City]  
-------------------[Country]  


***


# Requirement
The script is based on the usage of the awesome PowerShell module LithnetRMA ([https://github.com/lithnet/resourcemanagement-powershell](https://github.com/lithnet/resourcemanagement-powershell)). You must have installed it on the server where you will launch the MIMKeeper.ps1 script.

# Usage
This script is pretty simple to use, as it is based on a json config file

## Syntax
`.\MIMKeeper.ps1 -ConfigFile <string> [-Verbose]`  
`.\MIMKeeper.ps1 -ConfigFile <string> [-WhatIf:<bool>]`  

## Parameters
### ConfigFile
String. 
Specify a relative or absolute path of the json configuration file.

### Verbose
Switch.  
Indicate to the script to display verbose log.

### WhatIf
Switch.  
Indicate to preview the change(s), but do NOT commit them to MIM Service

## Examples
### Simple mode:  
`.\MIMKeeper.ps1 -ConfigFile .\MIMKeeperExample.json`

### Verbose mode: 
`.\MIMKeeper.ps1 -ConfigFile .\MIMKeeperExample.json -Verbose`  
Log the change in the console.  

### WhatIf mode: 
`.\MIMKeeper.ps1 -ConfigFile .\MIMKeeperExample.json -WhatIf`  
Log the change in the console but do NOT perform any change on MIM Service.