The configuration file use the Json format.

# Sections
## MIMKeeper  
MIMKeeper is the root section of the json configuration. It can contains anly one sub-section Objects

## Objects
Objects is a sub-section that can contains a multitude of Object section

## Object
Object is composed with three attributes:
* Type: String: MIM ObjectType
* XPath: String: MIM XPath dialect to query resources
* ReferencedObjects: a sub-section, see below

## ReferencedObjects
ReferencedObjects is a sub-section that can contains a multitude of ReferencedObject section

## ReferencedObject
ReferencedObject is composed with five attributes:
* Type: String: MIM ObjectType
* XPath: String: MIM XPath dialect to query resources (optional)
* AttributeReference: String, Attribute name of the reference on the Object.
* Mode: String. Normal, Reversed or AttributeEquality
* Mappings: a sub-section, see below

## Mappings
Mappings is a sub-section that can contains a multitude of Mapping section

## Mapping
Mapping is composed with three attributes:
* From: String: Attribute name from the ReferencedObject (from where the value is copied)
* To: String: Attribute name to the Object. (to where the value is copied)
* UpdateIfNull: Boolean, indicate if we need to perform the update even if the source (from) is null.

# Syntax
```
{"MIMKeeper":
    {"Objects":[
        {"Object":{"Type":"<string>" ,"XPath":"<string>",
            "ReferencedObjects":[
                {"ReferencedObject":{"Type":"<string>", "XPath":"<string>", "AttributeReference":"<string>", "Mode":"<Normal|Reversed|AttributeEquality>",
                    "Mappings":[
                        {"Mapping":{"From":"<string>", "To":"<string>","UpdateIfNull":"<true|false>"}},      
                        {"Mapping":{"From":"<string>", "To":"<string>","UpdateIfNull":"<true|false>"}}   
                    ]}
                }
            ]}
        }
    ]}
}
```

# Example
See the [MIMKeeperExample.json](~/../../blob/main/MIMKeeperExample.json)