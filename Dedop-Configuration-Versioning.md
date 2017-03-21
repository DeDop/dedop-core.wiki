# Overview

This mechanism is introduced in order to keep track on which configuration is compatible with a specific dedop version. Eventually, this should also make a newer dedop version backward compatible. 

# Basic concept

New metadata information is added to the existing three configurations files: CHD.json, CNF.json, and CST.json, with the following format:
```javascript
{
    "__metainf__": {
        "version": 1,
        "description": "<file description here>",
        "changelog": [
            {
                "version": 0, 
                 "parameters": [
                       ["param1", "*", "Is now of type Boolean"], 
                       ["param2", "+", "New parameter due to geo-location algorithm change"],
                       ["param3", "-", "Removed parameter due to geo-location algorithm change"]
                 ], 
                 "comment": "Introduced new geo-location algorithm"
            }
        ]
    },
    ...
}
```
The changelog entries are 3-element lists of the form `[version: int*, params: List[Param], comment: str]`, with `Param` being a 3-element list `[name: str, change: str, comment: str]` where `change` can be `+`, `-`, or `*`(= modified). We need the `Param` entries to update old configuration files to new ones.

If we detect an old configuration in version *v1* and the current version is *v2* then we create the set of  all parameter changes of all changelog entries for which it is true that `v1 < version <= v2` and apply the changes to the old configuration.

# Implementation - backend

When running `dedop config update`, here is what will happen:
1. Check if the default configuration has a higher version number. If so (or if the existing one has no __metainf__ field), proceed to the next step.
2. Create a new dictionary for new/modified changes.
3. Create a new list for the removed parameter names.
3. Iterate through each version in the changelog starting from the version after the existing one. For example: existing configuration is at version 6, so start iterating from version 7 onwards.
4. For each version, iterate through each parameter in parameter list. 
   * Where the change sign is '*' or '+', get this parameter from the default configuration file and add append the new/modified dictionary. Check if the parameter name exists in the removed parameter name list. If so, remove it.
   * Where the change sign is '-', add parameter name to the list. Check if the parameter name exists in the new/modified dictionary. If so, remove it. 
5. Append or replace the configuration entries based on the values in new/modified dictionary.
6. Remove the configuration entries based on the parameter name on the removed list.
7. Replace the __metainf__ field of the existing configuration with the new one. 

# Implementation and TODO - frontend

* On Configuration Names panel, the current version of configuration file will be displayed.
* When the version is out of date, an icon will be displayed indicating that this requires an update. When clicked, `dedop config upgrade` is triggered.
* \_\_metainf\_\_ field shall be excluded from being displayed on the configuration editor.