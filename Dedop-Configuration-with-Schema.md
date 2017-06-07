It has been agreed that the current configuration mechanism needs to be improved to be able to accommodate more information such as datatype or choice as well as parameter dependencies (https://github.com/DeDop/dedop-studio/issues/1).

# JSON Schema

To address this, an improved configuration mechanism with a descriptor (schema) file from [JSON Schema](http://json-schema.org/) is proposed. In principle, this schema file should contain all the information about the configuration, such as property names, property types, value options, relationship between one property to the others, etc. The configuration data, on the other hand, should be in a separate JSON file, which, according to the JSON Schema specification, is called instance. This instance file is to be validated against the schema. 

# Sample schema file

Here is a sample schema for Dedop CNF file with real property names but probably incorrect dependency relationship (explained later):
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "CNF Schema",
  "description": "DeDop Configuration File",
  "type": "object",
  "properties": {
    "__metainf__": {
      "type": "object",
      "properties": {
        "version": {
          "description": "The version number of Configuration file",
          "type": "integer"
        },
        "changelog": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "version": {
                "type": "integer"
              },
              "parameters": {
                "type": "array",
                "items": {
                  "type": "array",
                  "items": {
                    "type": "string"
                  }
                }
              },
              "comment": {
                "type": "string"
              }
            }
          }
        }
      }
    },
    "flag_azimuth_windowing_method_cnf": {
      "type": "object",
      "properties": {
        "description": {
          "type": "string",
          "default": "Flag the sets the azimuth windowing method: Disabled ('none'); Boxcar ('boxcar'); Hamming ('hamming'); Hanning ('hanning')"
        },
        "value": {
          "type": "string",
          "enum": [
            "none",
            "boxcar",
            "hamming",
            "hanning"
          ],
          "default": "none"
        },
        "units": {
          "type": "string",
          "default": "flag"
        }
      }
    },
    "flag_avoid_zeros_in_multilooking_cnf": {
      "type": "object",
      "properties": {
        "description": {
          "type": "string",
          "default": "Flag that indicates if the samples set to zero in the beams will be avoided when averaging in multi-looking: No (false); Yes (true)"
        },
        "value": {
          "type": "boolean",
          "default": true
        },
        "units": {
          "type": "string",
          "default": "flag"
        }
      }
    },
    "azimuth_window_width_cnf": {
      "type": "object",
      "properties": {
        "description": {
          "type": "string",
          "default": "Width of Azimuth window (minimum value: 32, maximum value: 64)"
        },
        "value": {
          "type": "integer",
          "default": 64,
          "maximum": 64,
          "minimum": 32
        },
        "units": {
          "type": "string",
          "default": "count"
        }
      }
    },
    "flag_doppler_range_correction_cnf": {
      "type": "object",
      "properties": {
        "description": {
          "type": "string",
          "default": "Flag that activates the Doppler range correction in the geometry corrections: Deactivated (false); Activated (true)"
        },
        "value": {
          "type": "boolean",
          "default": false
        },
        "units": {
          "type": "string",
          "default": "flag"
        },
        "elevation_reference_value_cnf": {
          "type": "object",
          "properties": {
            "description": {
              "type": "string",
              "default": "NOT YET IMPLEMENTED"
            },
            "value": {
              "type": "string",
              "default": null
            },
            "units": {
              "type": "string",
              "default": null
            }
          }
        }
      },
      "dependencies": {
        "elevation_reference_value_cnf": {
          "properties": {
            "value": {
              "enum": [
                true
              ]
            }
          }
        }
      }
    }
  },
  "required": [
    "__metainf__"
  ]
}
```

# Sample instance file

```json
{
  "__metainf__": {
    "version": 1,
    "changelog": [
      {
        "version": 0,
        "parameters": [],
        "comment": "initial version"
      },
      {
        "version": 1,
        "parameters": [
          [
            "flag_azimuth_processing_method_cnf",
            "*",
            "integer codes changed to text enum"
          ]
        ],
        "comment": "Update to azimuth processing method flag"
      }
    ]
  },
  "flag_azimuth_windowing_method_cnf": {
    "value": "hanning"
  },
  "flag_avoid_zeros_in_multilooking_cnf": {
    "value": true
  },
  "azimuth_window_width_cnf": {
    "value": 48
  },
  "flag_doppler_range_correction_cnf": {
    "value": true,
    "elevation_reference_value_cnf": {
      "value": "null"
    }
  }
}
```

# Dependency handling

A relationship between one property to another can be managed by the schema. 
```json
"flag_doppler_range_correction_cnf": {
      "type": "object",
      "properties": {
        "description": {
          "type": "string",
          "default": "Flag that activates the Doppler range correction in the geometry corrections: Deactivated (false); Activated (true)"
        },
        "value": {
          "type": "boolean",
          "default": false
        },
        "units": {
          "type": "string",
          "default": "flag"
        },
        "elevation_reference_value_cnf": {
          "type": "object",
          "properties": {
            "description": {
              "type": "string",
              "default": "NOT YET IMPLEMENTED"
            },
            "value": {
              "type": "string",
              "default": null
            },
            "units": {
              "type": "string",
              "default": null
            }
          }
        }
      },
      "dependencies": {
        "elevation_reference_value_cnf": {
          "properties": {
            "value": {
              "enum": [
                true
              ]
            }
          }
        }
      }
    }
  }
```
For example, the snippet above shows that **elevation_reference_value_cnf** can exist only if **flag_doppler_range_correction_cnf** has a value of **true**. 

# Enumeration handling

Here is how the enumeration is handled in the schema:
```json
"flag_azimuth_windowing_method_cnf": {
      "type": "object",
      "properties": {
        "description": {
          "type": "string",
          "default": "Flag the sets the azimuth windowing method: Disabled ('none'); Boxcar ('boxcar'); Hamming ('hamming'); Hanning ('hanning')"
        },
        "value": {
          "type": "string",
          "enum": [
            "none",
            "boxcar",
            "hamming",
            "hanning"
          ],
          "default": "none"
        },
        "units": {
          "type": "string",
          "default": "flag"
        }
      }
    }
```
In this case, the possible values for property **flag_azimuth_windowing_method_cnf** are _none_, _boxcar_, _hamming_, _hanning_.

# Implementation in dedop-studio

Now that the data model is separated from the data itself, dedop-studio can always rely on the schema to construct the input elements and use the right elements based on the specified type. The default value will be used as the placeholder (in textbox elements) or the selected option (in dropdown list). The values from the instance files (if any) will then overwrite the default values.

# Migration from old configuration

Can be done the same way as before. The instance file (or old configuration file) is validated against the new schema file. When there is a new property, this new property will be copied with the default value from the schema will be used as the value, or null if the default values is not present.  

# Helpful links

* [JSON Schema](http://json-schema.org/)
* [Online validator](https://json-schema-validator.herokuapp.com/)
* [Various examples](https://spacetelescope.github.io/understanding-json-schema/index.html)
