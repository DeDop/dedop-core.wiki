It has been agreed that the current configuration mechanism needs to be improved to be able to accommodate more information such as datatype or choice as well as parameter dependencies (https://github.com/DeDop/dedop-studio/issues/1).

To address this, an improved configuration mechanism with a descriptor (schema) file from [JSON Schema](http://json-schema.org/) is proposed. 

Sample schema:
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
      }
    }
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
  },
  "required": [
    "__metainf__"
  ],
  "dependencies": {
    "flag_doppler_range_correction_cnf": [
      "elevation_reference_value_cnf"
    ]
  }
}
```